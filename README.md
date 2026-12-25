# Private 5G Standalone Network on AWS (Open5GS + UERANSIM)

A complete 5G Standalone network, first deployed on a local VM, then on AWS in a segmented architecture:
the 5G core runs in a **private subnet with no public IP**, the simulated radio access network runs in a public subnet,
traffic is restricted to 5G protocols only, administration needs **no SSH port**, and NAS signalling is **ciphered with NEA2**.

> Status: in progress (Nov 2026 – present). Next steps: network slicing (eMBB / URLLC), Terraform, CloudWatch.

## Results

| Metric | Local VM | AWS, segmented architecture |
|---|---|---|
| UE registration and PDU session | ✅ | ✅ |
| Max uplink throughput (iperf3, TCP) | ≈ 5 Mbit/s (CPU saturation) | **343 Mbit/s** |
| Max downlink throughput | ≈ 5 Mbit/s | **303 Mbit/s** |
| Latency (ping 8.8.8.8 through the 5G tunnel) | 18–23 ms | **4.9 ms** |
| NAS signalling ciphering | NEA0 (none) | **NEA2** |

## Architecture

![Architecture](screenshots/00_architecture.png)

| Component | Role |
|---|---|
| **Open5GS** | 5G core: AMF, SMF, UPF, NRF, AUSF, UDM, UDR, PCF, NSSF, BSF, SCP, MongoDB, WebUI |
| **UERANSIM** | simulated gNB (base station) and UE (phone) |
| **Docker** | deployment, based on [herlesupreeth/docker_open5gs](https://github.com/herlesupreeth/docker_open5gs) |
| **AWS** | VPC, EC2, IAM, Systems Manager – region eu-north-1 |

## 1. Local deployment (VirtualBox, Ubuntu 22.04)

```bash
git clone https://github.com/herlesupreeth/docker_open5gs && cd docker_open5gs
docker pull ghcr.io/herlesupreeth/docker_open5gs:master && docker tag ghcr.io/herlesupreeth/docker_open5gs:master docker_open5gs
docker pull ghcr.io/herlesupreeth/docker_ueransim:master && docker tag ghcr.io/herlesupreeth/docker_ueransim:master docker_ueransim
docker compose -f sa-deploy.yaml up -d      # 5G core
# subscriber added in the WebUI (IMSI 001011234567895)
docker compose -f nr-gnb.yaml up -d         # gNB
docker compose -f nr-ue.yaml up -d          # UE
docker exec nr_ue ping -I uesimtun0 -c 4 8.8.8.8
```

![UE registration](screenshots/01_local_ue_registration.png)

## 2. Protocol analysis with Wireshark

The 13 NGAP/NAS messages of a registration (Registration request → 5G-AKA authentication → Security mode → InitialContextSetup → PDU session):

![NGAP](screenshots/02_wireshark_ngap.png)

GTP-U encapsulation on N3: outer IP header gNB → UPF (UDP 2152), inner IP header UE → 8.8.8.8:

![GTP-U](screenshots/03_wireshark_gtpu.png)

## 3. Segmented AWS architecture

**Network.** VPC `10.0.0.0/16` with a public subnet (Internet Gateway) and a private subnet (default route to a NAT Gateway).

![VPC](screenshots/04_aws_vpc.png)

**Security groups** (rules reference each other; no administration port open):

| Group | Inbound rule | Purpose |
|---|---|---|
| `5g-core-sg` | SCTP (IP protocol 132) from `5g-ran-sg` | NGAP (N2), gNB → AMF |
| `5g-core-sg` | UDP 2152 from `5g-ran-sg` | GTP-U (N3), gNB → UPF |
| `5g-ran-sg` | UDP 2152 from `5g-core-sg` | GTP-U (N3), UPF → gNB |

**Access without SSH.** IAM role with `AmazonSSMManagedInstanceCore` on both instances; shell access through AWS Systems Manager Session Manager (outbound HTTPS only).

**Instances.** The core is relaunched from an AMI into the private subnet.

| Instance | Type | Private IP | Public IP |
|---|---|---|---|
| `5g-core-private` | m7i-flex.large | 10.0.143.157 | none |
| `5g-ran` | t3.small | 10.0.4.73 | yes |

![Instances](screenshots/05_aws_instances.png)

**Multi-host configuration.** Files in [`config/`](config/):
- [`sa-multihost.yaml`](config/sa-multihost.yaml) – publishes NGAP (38412/sctp) and GTP-U (2152/udp) on the core host;
- [`ran-multihost.yaml`](config/ran-multihost.yaml) – gNB and UE on the host network of the RAN instance;
- [`env-changes.md`](config/env-changes.md) – `.env` and `amf.yaml` changes.

```bash
# core host
docker compose -f sa-deploy.yaml -f sa-multihost.yaml up -d --force-recreate \
  --no-deps mongo nrf scp ausf udr udm pcf bsf nssf amf smf upf webui
# RAN host
docker compose -f ran-multihost.yaml up -d nr_gnb
docker compose -f ran-multihost.yaml up -d nr_ue
```

![NG Setup](screenshots/06_aws_ng_setup.png)
![UE on AWS](screenshots/07_aws_ue_ping.png)

## 4. Signalling security: NEA0 vs NEA2

By default the AMF prefers NEA0 (null ciphering). Captures on N2 before and after setting `ciphering_order : [ NEA2, NEA1, NEA0 ]`:

```bash
sudo tshark -r capture.pcap -o nas-5gs.null_decipher:TRUE -Y ngap -V \
  | grep -iE "ciphering algorithm|PDU address information|DNN:"
```

| | NEA0 | NEA2 |
|---|---|---|
| UE IP address | visible (192.168.100.3) | ciphered |
| DNN | visible (internet) | ciphered |
| NAS integrity | NIA2 | NIA2 |
| Service | 0 % loss | 0 % loss, 4.9 ms |

![NEA0](screenshots/08_nea0_cleartext.png)
![NEA2](screenshots/09_nea2_ciphered.png)

NEA2 protects the NAS signalling carried in NGAP; user-plane GTP-U traffic on N3 is not covered.

## 5. Performance on AWS

iperf3 server on the core, client on the RAN host bound to the UE tunnel address (`-B $UE_IP`), so traffic crosses the 5G user plane.

| Target | Received | Retransmissions |
|---|---|---|
| 5 Mbit/s | 5.03 Mbit/s | 0 |
| 20 Mbit/s | 20.1 Mbit/s | 8 |
| 50 Mbit/s | 50.1 Mbit/s | 10 |
| 100 Mbit/s | 100 Mbit/s | 17 |
| 200 Mbit/s | 198 Mbit/s | 37 |
| unlimited (uplink) | **343 Mbit/s** | 313 |
| unlimited (downlink) | **303 Mbit/s** | 195 |

![iperf3 uplink](screenshots/10_aws_iperf3_uplink.png)
![iperf3 downlink](screenshots/11_aws_iperf3_downlink.png)

The jump in retransmissions above 200 Mbit/s shows the processing limit of UERANSIM, which simulates the gNB and the UE in software.

## Troubleshooting

| Problem | Fix |
|---|---|
| MongoDB exits (code 100), WebUI down: `No space left on device` | `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` |
| VM freezes during uncapped iperf3 (2 vCPU saturated by UERANSIM) | cap the rate (`-b 5M`), restart UPF → gNB → UE |
| `metrics` image build fails on EC2 | start only the core functions with `--no-deps` |
| Security group rejects protocol "SCTP" | use IP protocol number `132` |
| SSH (port 22) blocked by the access network | AWS Systems Manager Session Manager |

## Limitations

- UERANSIM does not simulate the radio layer or scheduling: throughput reflects the user plane and CPU capacity, not a real air interface.
- Single Availability Zone; default NACLs; no CloudWatch or VPC Flow Logs yet.

## Documentation

Full technical log (French): [`docs/Journal_5G_FR.pdf`](docs/Journal_5G_FR.pdf) – LaTeX source in `docs/Journal_5G_FR.tex`.

## Author

Wessal Loubat – ENSEEIHT (Toulouse INP), Telecommunications & Networks
