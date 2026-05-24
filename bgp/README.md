# Lab: BGP

BGP routing lab using Containerlab and FRR — 3 routers in separate autonomous systems, 2 end hosts, students configure BGP peering and route advertisement.

## Topology

3 routers (R1–R3) and 2 end hosts (H1–H2):

```
  H1---R1---R2---H2
        \  /
         R3
```

Each router belongs to a different AS: R1 (AS 100), R2 (AS 200), R3 (AS 300).

**Links:**

| Link | Endpoints | Subnet |
|---|---|---|
| R1–R2 | eth2–eth2 | 10.0.12.0/30 |
| R1–R3 | eth3–eth1 | 10.0.13.0/30 |
| R2–R3 | eth3–eth2 | 10.0.23.0/30 |

**Host connections:**

| Host | Connected to | IP address | Gateway |
|---|---|---|---|
| H1 | R1 (eth1) | 10.0.11.2/30 | 10.0.11.1 |
| H2 | R2 (eth1) | 10.0.22.2/30 | 10.0.22.1 |

**Loopbacks:**

| Router | Loopback | AS |
|---|---|---|
| R1 | 1.1.1.1/32 | 100 |
| R2 | 2.2.2.2/32 | 200 |
| R3 | 3.3.3.3/32 | 300 |

The initial configuration provides IP addressing and empty BGP router stubs — students configure peering, route advertisement, and policies.

## Files

| File | Description |
|---|---|
| `bgp.clab.yml` | Containerlab topology definition |
| `daemons` | FRR daemon config |
| `R1.conf` – `R3.conf` | Router configs (IP addressing + BGP stub) |

## Getting the Lab

**If you already have TESIN-labs:**

```bash
cd ~/TESIN-labs
git pull
git merge --no-edit origin/bgp
```

**Starting on a new VM:**

```bash
cd ~
git clone https://github.com/iplabs-it/TESIN-labs.git
cd TESIN-labs
git merge --no-edit origin/bgp
```

## Usage

```bash
cd ~/TESIN-labs/bgp
containerlab deploy --topo bgp.clab.yml
docker exec -it clab-bgp-R1 vtysh
```

When done:

```bash
containerlab destroy --topo bgp.clab.yml
```
