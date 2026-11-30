# Private 5G Standalone Network (Open5GS + UERANSIM)

A complete 5G Standalone (SA) network running end to end on a single machine: a simulated phone registers on my own 5G core, opens a data session and reaches the internet through the 5G user plane.

**Status:** v1, local deployment working (Nov 2026). Next: protocol analysis, throughput tests, AWS deployment.

**Result:** UE registered, PDU session established, `ping 8.8.8.8` through the 5G tunnel with **0% packet loss (~18 ms avg)**.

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

## Troubleshooting

**MongoDB exited with code 100, WebUI not responding.** The logs showed `No space left on device`: the Ubuntu installer had only allocated 12 GB of the 23 GB virtual disk to the root volume. Fix:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
docker compose -f sa-deploy.yaml down && docker compose -f sa-deploy.yaml up -d
```

## Screenshots

| Step | Screenshot |
| --- | --- |
| 5G core containers started | ![core](screenshots/05-5g-core-started.png) |
| Subscriber provisioned | ![webui](screenshots/06-webui-subscriber.png) |
| gNB: NG Setup successful | ![gnb](screenshots/07-gnb-ng-setup.png) |
| UE: PDU session established (`uesimtun0`, 192.168.100.2) | ![ue](screenshots/08-ue-pdu-session.png) |
| Ping through the 5G user plane | ![ping](screenshots/09-ping-through-5g.png) |

All setup screenshots are in [`screenshots/`](screenshots). A step-by-step command log (in French) is in [`docs/Journal_5G_FR.pdf`](docs/Journal_5G_FR.pdf).

## Roadmap

- [x] Local 5G SA deployment (core + gNB + UE), end-to-end connectivity
- [ ] Wireshark capture and analysis of NGAP (N2) and GTP-U (N3)
- [ ] Throughput and latency measurements with iperf3
- [ ] Network slicing (eMBB / URLLC)
- [ ] Deployment on AWS (VPC, subnets, security groups)

## Author

Wessal Loubat, engineering student in Telecommunications & Networks at ENSEEIHT (Toulouse INP).
