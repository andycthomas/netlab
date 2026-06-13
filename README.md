# Network Lab - Leaf-Spine Data Center Fabric

A containerized network lab simulating a modern leaf-spine data center architecture using Containerlab and Arista cEOS switches, automated with Ansible.

## Architecture

This lab implements a **leaf-spine fabric** with the following topology:

```
        [Spine1]────────[Spine2]
          /  \            /  \
         /    \          /    \
    [Leaf1]  [Leaf2]  [Leaf1] [Leaf2]
       |        |
    [Host1]  [Host2]
```

### Components

- **2 Spine switches** - Aggregation layer running BGP AS 65000
- **2 Leaf switches** - Top-of-Rack switches with individual BGP AS (65001, 65002)
- **2 Host containers** - Alpine Linux containers simulating servers

## Features

- **Layer 3 BGP fabric** with eBGP peering
- **ECMP** (Equal-Cost Multi-Path) routing across both spines
- **VLANs** for host isolation (VLAN 10 and VLAN 20)
- **SVI** (Switch Virtual Interface) gateways on leaf switches
- **Automated configuration** using Ansible and Jinja2 templates
- **/31 point-to-point links** for efficient IP utilization

## Prerequisites

### Required Software

1. **Docker** - Container runtime
2. **Containerlab** - Network topology orchestration
   ```bash
   bash -c "$(curl -sL https://get.containerlab.dev)"
   ```
3. **Ansible** - Automation framework
   ```bash
   pip install ansible
   ansible-galaxy collection install arista.eos
   ```
4. **Arista cEOS image** - Download from [Arista Software Download](https://www.arista.com/en/support/software-download)
   - Required version: cEOS-lab 4.36.0.1F or compatible
   - Place the tar file in this directory as `cEOS-lab-4.36.0.1F.tar`
   - Import the image:
     ```bash
     docker import cEOS-lab-4.36.0.1F.tar ceos:4.36
     ```

## Quick Start

### 1. Deploy the Lab

```bash
sudo containerlab deploy -t leafspine.clab.yml
```

This creates:
- 4 Arista cEOS containers (spine1, spine2, leaf1, leaf2)
- 2 Alpine Linux host containers
- Virtual network links connecting them

### 2. Configure the Fabric

```bash
cd ansible
ansible-playbook -i inventory.yml fabric.yml
```

This configures:
- VLANs on leaf switches
- Layer 2 access ports for hosts
- Layer 3 routed interfaces between switches
- BGP peering relationships
- IP addressing and routing

### 3. Verify Connectivity

```bash
# Access switch CLI
docker exec -it clab-leafspine-leaf1 Cli

# Test host-to-host connectivity
docker exec clab-leafspine-host1 ping 172.16.20.10
```

### 4. Destroy the Lab

```bash
sudo containerlab destroy -t leafspine.clab.yml
```

## Network Details

### IP Addressing

**Spine-Leaf Interconnects:**
- leaf1 ↔ spine1: 10.0.1.1/31 ↔ 10.0.1.0/31
- leaf1 ↔ spine2: 10.0.2.1/31 ↔ 10.0.2.0/31
- leaf2 ↔ spine1: 10.0.1.3/31 ↔ 10.0.1.2/31
- leaf2 ↔ spine2: 10.0.2.3/31 ↔ 10.0.2.2/31

**Loopbacks (Router IDs):**
- spine1: 10.255.0.1/32
- spine2: 10.255.0.2/32
- leaf1: 10.255.0.11/32
- leaf2: 10.255.0.12/32

**Host Networks:**
- host1: 172.16.10.10/24 (VLAN 10, gateway 172.16.10.1 on leaf1)
- host2: 172.16.20.10/24 (VLAN 20, gateway 172.16.20.1 on leaf2)

### BGP Configuration

- **Spines:** AS 65000 (shared)
- **Leaf1:** AS 65001
- **Leaf2:** AS 65002
- **Protocol:** eBGP with maximum-paths 2 for ECMP

## File Structure

```
.
├── leafspine.clab.yml           # Containerlab topology definition
├── ansible/
│   ├── ansible.cfg              # Ansible configuration
│   ├── inventory.yml            # Device inventory and variables
│   ├── fabric.yml               # Main playbook
│   └── templates/
│       ├── leaf_l2.j2           # Layer 2 configuration template
│       ├── leaf_l3.j2           # Leaf layer 3 configuration
│       └── spine_l3.j2          # Spine layer 3 configuration
└── README.md                    # This file
```

## Useful Commands

### Access Device CLI
```bash
# Arista switches
docker exec -it clab-leafspine-spine1 Cli
docker exec -it clab-leafspine-leaf1 Cli

# Linux hosts
docker exec -it clab-leafspine-host1 sh
```

### Verify BGP
```bash
docker exec clab-leafspine-leaf1 Cli -c "show ip bgp summary"
docker exec clab-leafspine-leaf1 Cli -c "show ip route"
```

### Test Connectivity
```bash
# From host1 to host2
docker exec clab-leafspine-host1 ping 172.16.20.10

# Traceroute to see the path
docker exec clab-leafspine-host1 traceroute 172.16.20.10
```

### View Containerlab Topology
```bash
sudo containerlab inspect -t leafspine.clab.yml
```

## Learning Resources

This lab demonstrates:
- **Modern data center architecture** - Leaf-spine design
- **BGP in the data center** - RFC 7938
- **Network automation** - Infrastructure as Code with Ansible
- **Container networking** - Virtual network topologies
- **ECMP routing** - Load balancing across multiple paths

## Troubleshooting

**Issue:** Containers fail to start
**Solution:** Ensure cEOS image is imported: `docker images | grep ceos`

**Issue:** Ansible connection fails
**Solution:** Verify containers are running: `docker ps | grep leafspine`

**Issue:** BGP neighbors not forming
**Solution:** Check interface status: `show ip interface brief`

## License

This is a learning lab for educational purposes.

## Author

Created for network automation and data center architecture learning.
