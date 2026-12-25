# `.env` changes (docker_open5gs)

| Host | Variable | Value | Why |
|---|---|---|---|
| core | `DOCKER_HOST_IP` | `10.0.143.157` | private IP of the core instance |
| core | `UPF_ADVERTISE_IP` | `10.0.143.157` | address the UPF announces to the gNB for N3 |
| ran | `AMF_IP` | `10.0.143.157` | remote AMF reached over N2 |
| ran | `NR_GNB_IP` | `10.0.4.73` | private IP of the RAN instance |

NAS ciphering (core, `amf/amf.yaml`): `ciphering_order : [ NEA2, NEA1, NEA0 ]` (default was `[ NEA0, NEA1, NEA2 ]`).
