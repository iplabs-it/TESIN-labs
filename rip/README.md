# Lab: RIP

RIP routing lab using Containerlab and FRR — 5 routers, 3 end hosts, students configure RIP from scratch.

## Topology

5 routers (R1–R5) and 3 end hosts (PC1–PC3):

```
  PC1---R1---R2---R4---PC3
         \  / \  /
          R3---R5---PC2
```

**Links:**

| Link | Endpoints |
|---|---|
| R1–R2 | eth1–eth1 |
| R1–R3 | eth2–eth4 |
| R2–R3 | eth3–eth1 |
| R2–R4 | eth2–eth1 |
| R3–R4 | eth2–eth2 |
| R3–R5 | eth3–eth2 |
| R4–R5 | eth3–eth1 |

**Host connections:**

| Host | Connected to | IP address | Gateway |
|---|---|---|---|
| PC1 | R1 (eth3) | 192.168.1.2/24 | 192.168.1.1 |
| PC2 | R5 (eth3) | 192.168.2.2/24 | 192.168.2.1 |
| PC3 | R4 (eth4) | 192.168.3.2/24 | 192.168.3.1 |

The initial configuration provides only hostnames — students assign IP addresses and configure RIP on all routers.

## Files

| File | Description |
|---|---|
| `rip.clab.yml` | Containerlab topology definition |
| `daemons` | FRR daemon config |
| `R1.conf` – `R5.conf` | Router configs (hostname only) |

## Getting the Lab

**If you already have TESIN-labs:**

```bash
cd ~/TESIN-labs
git pull
git merge --no-edit origin/rip
```

**Starting on a new VM:**

```bash
cd ~
git clone https://github.com/iplabs-it/TESIN-labs.git
cd TESIN-labs
git merge --no-edit origin/rip
```

## Usage

```bash
cd ~/TESIN-labs/rip
containerlab deploy --topo rip.clab.yml
docker exec -it clab-rip-R1 vtysh
```

When done:

```bash
containerlab destroy --topo rip.clab.yml
```
