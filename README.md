# Private 5G Standalone Network (Open5GS + UERANSIM)

A complete 5G Standalone (SA) network running end to end on a single machine: a simulated phone registers on my own 5G core, opens a data session and reaches the internet through the 5G user plane.

**Status:** v2 (Dec 2026): local deployment, protocol analysis and throughput tests done. Next: network slicing and AWS deployment.

## Results

| Test | Result |
| --- | --- |
| Registration + PDU session | UE registered, PDU session established (`uesimtun0`) |
| Connectivity | `ping 8.8.8.8` through the 5G tunnel: **0% loss, ~18-23 ms avg** |
| NGAP (N2) capture | Full registration flow captured: 13 NGAP messages, from InitialUEMessage to PDUSessionResourceSetupResponse |
| GTP-U (N3) capture | ICMP from UE (192.168.100.x) encapsulated in GTP-U (UDP 2152) between gNB and UPF |
| Uplink throughput (iperf3, TCP, 5 Mbit/s cap) | **5.02 Mbit/s**, 4 retransmissions |
| Downlink throughput (iperf3, TCP, 5 Mbit/s cap) | **5.03 Mbit/s**, 6 retransmissions |

## Architecture

```
 UE (UERANSIM) --- radio (simulated) --- gNB (UERANSIM)
                                           |  N2 (NGAP / SCTP)      N3 (GTP-U)
                                           v                           v
               5G Core (Open5GS):  AMF  <-->  SMF  <-->  UPF  ----->  Internet
                                   NRF, SCP, AUSF, UDM, UDR, PCF, NSSF, BSF
                                   MongoDB (subscribers) + WebUI
```

| Component | Role |
| --- | --- |
| VirtualBox + Ubuntu Server 22.04 | Host VM (`5g-lab`) |
| Docker / Docker Compose | Runs every network function as a container |
| Open5GS | 5G core network functions |
| UERANSIM | Simulated gNB (base station) and UE (phone) |
| [docker_open5gs](https://github.com/herlesupreeth/docker_open5gs) | Open-source Docker setup used as the base |

## How to reproduce

```bash
# 1. Install Docker
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2 git
sudo usermod -aG docker $USER        # then log out / log in

# 2. Get the project and the prebuilt images
git clone https://github.com/herlesupreeth/docker_open5gs && cd docker_open5gs
docker pull ghcr.io/herlesupreeth/docker_open5gs:master
docker tag  ghcr.io/herlesupreeth/docker_open5gs:master docker_open5gs
docker pull ghcr.io/herlesupreeth/docker_ueransim:master
docker tag  ghcr.io/herlesupreeth/docker_ueransim:master docker_ueransim

# 3. Set the host IP and start the 5G core
sed -i 's/^DOCKER_HOST_IP=.*/DOCKER_HOST_IP=10.0.2.15/' .env
docker compose -f sa-deploy.yaml up -d

# 4. Register the subscriber in the WebUI (http://localhost:9999, admin / 1423)
grep UE1 .env    # IMSI, K and OP to enter (USIM type: OP)

# 5. Start the gNB and the UE
docker compose -f nr-gnb.yaml up -d && docker logs nr_gnb --tail 10
docker compose -f nr-ue.yaml  up -d && docker logs nr_ue  --tail 15

# 6. Test internet through the 5G tunnel
docker exec nr_ue ping -I uesimtun0 -c 4 8.8.8.8
```

## Protocol analysis (Wireshark)

```bash
# Capture N2 signalling (SCTP/NGAP) and N3 user plane (GTP-U, UDP 2152) on the VM
sudo tcpdump -i any -w ~/capture_5g.pcap 'sctp or udp port 2152'
# In another terminal: generate traffic (UE re-registration + ping), then Ctrl+C the capture
docker restart nr_ue && sleep 15 && docker exec nr_ue ping -I uesimtun0 -c 10 8.8.8.8
# Copy the capture to the host and open it in Wireshark (filters: ngap, gtp)
scp -P 2222 wessal@127.0.0.1:~/capture_5g.pcap .
```

Observed NGAP sequence: InitialUEMessage (Registration request) → Authentication request/response → Security mode command → InitialContextSetup → PDUSessionResourceSetup. With `gtp`, each packet shows two IP layers: the outer gNB → UPF tunnel (172.22.0.23 → 172.22.0.8, UDP 2152) and the inner UE → 8.8.8.8 ICMP.

## Throughput tests (iperf3)

```bash
sudo apt install -y iperf3
iperf3 -s -D                                   # server on the VM (172.22.0.1 on the Docker network)
UE_IP=$(docker exec nr_ue ip -4 -o addr show uesimtun0 | awk '{print $4}' | cut -d/ -f1)
PID=$(docker inspect -f '{{.State.Pid}}' nr_ue)
# Run the VM's iperf3 inside the UE network namespace, bound to the 5G tunnel address
sudo nsenter -t $PID -n iperf3 -c 172.22.0.1 -B $UE_IP -t 10 -b 5M      # uplink
sudo nsenter -t $PID -n iperf3 -c 172.22.0.1 -B $UE_IP -t 10 -b 5M -R   # downlink
```

## Troubleshooting

**MongoDB exited with code 100, WebUI not responding.** The logs showed `No space left on device`: the Ubuntu installer had only allocated 12 GB of the 23 GB virtual disk to the root volume. Fix:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
docker compose -f sa-deploy.yaml down && docker compose -f sa-deploy.yaml up -d
```

**VM freezing during an unlimited iperf3 test.** UERANSIM simulates the gNB and UE entirely in user space. An uncapped TCP test saturated the 2 vCPUs of the VM, froze SSH and stalled the user plane (ping 100% loss). Fix: cap the rate with `-b 5M`, then restart the user plane (`docker restart upf`, then `nr_gnb`, then `nr_ue`).

**Unstable VM after "Save state".** Resuming the VM from a saved state left the user plane down and the VM sluggish. A clean reboot fixed it; the VM is now shut down normally instead.

## Screenshots

| Step | Screenshot |
| --- | --- |
| 5G core containers started | ![core](screenshots/05-5g-core-started.png) |
| Subscriber provisioned | ![webui](screenshots/06-webui-subscriber.png) |
| gNB: NG Setup successful | ![gnb](screenshots/07-gnb-ng-setup.png) |
| UE: PDU session established (`uesimtun0`, 192.168.100.2) | ![ue](screenshots/08-ue-pdu-session.png) |
| Ping through the 5G user plane | ![ping](screenshots/09-ping-through-5g.png) |
| Wireshark: NGAP registration flow | ![ngap](screenshots/10-wireshark-ngap.png) |
| Wireshark: GTP-U encapsulation | ![gtpu](screenshots/11-wireshark-gtpu.png) |
| iperf3 uplink | ![up](screenshots/12-iperf3-uplink.png) |
| iperf3 downlink | ![down](screenshots/13-iperf3-downlink.png) |

All setup screenshots are in [`screenshots/`](screenshots). A step-by-step command log (in French) is in [`docs/Journal_5G_FR.pdf`](docs/Journal_5G_FR.pdf).

## Roadmap

- [x] Local 5G SA deployment (core + gNB + UE), end-to-end connectivity
- [x] Wireshark capture and analysis of NGAP (N2) and GTP-U (N3)
- [x] Throughput measurements with iperf3 (uplink and downlink)
- [ ] Find the maximum throughput of the simulated RAN (increase the cap step by step)
- [ ] Network slicing (eMBB / URLLC)
- [ ] Deployment on AWS (VPC, subnets, security groups)

## Author

Wessal Loubat, engineering student in Telecommunications & Networks at ENSEEIHT (Toulouse INP).
