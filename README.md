# AWS VPC Peering Project — Private Inter-VPC Communication

A hands-on AWS networking project demonstrating private IPv4 communication between two non-overlapping VPCs (**VPC A** and **VPC B**) using **AWS VPC Peering**, custom route tables, least-privilege security groups, and a public **Bastion Jump Host** for secure administration without assigning public IPv4 addresses to application servers.

---

## Architecture Overview

![AWS VPC Peering Architecture](architecture/aws-vpc-architecture.png)

### Design Highlights

- **Non-Overlapping CIDRs:** `ewb-vpc-a` (`10.10.0.0/16`) and `ewb-vpc-b` (`10.20.0.0/16`) use distinct address ranges so peering routes resolve cleanly without IP conflicts.
- **Strict Private Isolation:** Both application servers (`ewb-app-a` at `10.10.2.10` and `ewb-app-b` at `10.20.1.10`) reside in private subnets with **no public IPv4 addresses** and **no Internet Gateway or NAT Gateway** routes.
- **Single Administrative Entry Point:** Only `ewb-bastion` (`10.10.1.10` / public `<BASTION_PUBLIC_IP>`) sits in `ewb-a-public` behind `ewb-igw-a`, accepting SSH (TCP 22) exclusively from the administrator's `/32` IP.
- **Symmetric Peering Routing:** Both private route tables **and** the bastion's public route table include explicit routes targeting `pcx-0d7fb470086617bdc` so `App-A <-> App-B` traffic and `Bastion -> App-B` SSH sessions succeed bidirectionally.
- **Non-Transitive Peering:** VPC B does **not** inherit internet access through VPC A's Internet Gateway.

---

## Repository Structure

```text
aws-vpc-peering-project/
├── README.md
├── architecture/
│   └── aws-vpc-architecture.png
├── screenshots/
│   ├── vpc-configuration.png          # Composite: VPCs, subnets & Internet Gateway
│   ├── vpc-peering-active.png         # Active peering connection (ewb-a-b-peer)
│   ├── route-tables.png               # Composite: all 3 custom route tables
│   ├── security-groups.png            # Composite: least-privilege inbound SG rules
│   ├── ec2-instances.png              # Composite: Bastion, App-A & App-B instances
│   ├── app-a-to-app-b-success.png     # Forward ping & SSH verification (10.10.2.10 -> 10.20.1.10)
│   ├── app-b-to-app-a-success.png     # Reverse ping & Bastion->App-B SSH (10.20.1.10 -> 10.10.2.10)
│   ├── icmp-failure.png               # Controlled ICMP rule removal (100% packet loss)
│   ├── icmp-recovery.png              # ICMP rule restoration (0% packet loss recovery)
│   └── originals/                     # Individual raw AWS Console & terminal screenshots
└── documentation/
    └── project-details.pdf            # EWB Cloud Labs Student Project Workbook
```

---

## AWS Resource Inventory

- **Region / Availability Zone:** Sydney (`ap-southeast-2` / `ap-southeast-2a`)
- **EC2 Key Pair:** `ewb-lab` (`key-051c03eece4bb0e9e`, RSA)

| Resource Type | Name Tag | Resource ID | CIDR / IP Address | Notes |
| --- | --- | --- | --- | --- |
| VPC (Requester) | `ewb-vpc-a` | `vpc-0557e9ec34076ec65` | `10.10.0.0/16` | Hosts public bastion & private App-A |
| VPC (Accepter) | `ewb-vpc-b` | `vpc-0f416fbabc5fd579d` | `10.20.0.0/16` | Fully private; no IGW attached |
| Public Subnet (VPC A) | `ewb-a-public` | `subnet-077f294db38ea9914` | `10.10.1.0/24` | Associated to `ewb-rt-a-public` |
| Private Subnet (VPC A) | `ewb-a-private` | `subnet-003e667495eecd4fa` | `10.10.2.0/24` | Associated to `ewb-rt-a-private` |
| Private Subnet (VPC B) | `ewb-b-private` | `subnet-093129147bf14ca56` | `10.20.1.0/24` | Associated to `ewb-rt-b-private` |
| Internet Gateway | `ewb-igw-a` | `igw-0b909da22a4da1004` | — | Attached to `ewb-vpc-a` |
| VPC Peering | `ewb-a-b-peer` | `pcx-0d7fb470086617bdc` | `10.10.0.0/16 <-> 10.20.0.0/16` | Status: **Active** |
| EC2 Bastion (`t3.micro`) | `ewb-bastion` | `i-0ad27888c419f47d5` | Private: `10.10.1.10` / Public: `<BASTION_PUBLIC_IP>` | Amazon Linux 2023 |
| EC2 App-A (`t3.micro`) | `ewb-app-a` | `i-0f9e7d31aa5642911` | Private: `10.10.2.10` / No Public IP | Amazon Linux 2023 |
| EC2 App-B (`t3.micro`) | `ewb-app-b` | `i-08493cdbc192944d7` | Private: `10.20.1.10` / No Public IP | Amazon Linux 2023 |

---

## Routing & Security Configuration

### Route Tables

| Route Table | ID | Associated Subnet | Destination | Target | Purpose |
| --- | --- | --- | --- | --- | --- |
| `ewb-rt-a-public` | `rtb-086c586265e7a0fd4` | `ewb-a-public` | `10.10.0.0/16` | `local` | Bastion to App-A |
| `ewb-rt-a-public` | `rtb-086c586265e7a0fd4` | `ewb-a-public` | `0.0.0.0/0` | `igw-0b909da22a4da1004` | Admin SSH ingress to Bastion |
| `ewb-rt-a-public` | `rtb-086c586265e7a0fd4` | `ewb-a-public` | `10.20.0.0/16` | `pcx-0d7fb470086617bdc` | Bastion SSH to App-B |
| `ewb-rt-a-private` | `rtb-07c57a38595214908` | `ewb-a-private` | `10.10.0.0/16` | `local` | Intra-VPC A traffic |
| `ewb-rt-a-private` | `rtb-07c57a38595214908` | `ewb-a-private` | `10.20.0.0/16` | `pcx-0d7fb470086617bdc` | App-A to VPC B |
| `ewb-rt-b-private` | `rtb-0f4dc9cc50adeafa5` | `ewb-b-private` | `10.20.0.0/16` | `local` | Intra-VPC B traffic |
| `ewb-rt-b-private` | `rtb-0f4dc9cc50adeafa5` | `ewb-b-private` | `10.10.0.0/16` | `pcx-0d7fb470086617bdc` | Return path to VPC A |

### Security Groups (Inbound Rules)

| Security Group | ID | VPC | Type / Protocol | Port | Source |
| --- | --- | --- | --- | --- | --- |
| `ewb-sg-bastion` | `sg-0e3e2bce90c95e621` | `ewb-vpc-a` | SSH / TCP | `22` | Admin Public IP `/32` |
| `ewb-sg-app-a` | `sg-02b36967779a6e667` | `ewb-vpc-a` | SSH / TCP | `22` | `10.10.1.10/32` (`ewb-bastion`) |
| `ewb-sg-app-a` | `sg-02b36967779a6e667` | `ewb-vpc-a` | Custom ICMP - IPv4 | Echo Request | `10.20.1.10/32` (`ewb-app-b`) |
| `ewb-sg-app-b` | `sg-01196204051d80343` | `ewb-vpc-b` | SSH / TCP | `22` | `10.10.1.10/32` (`ewb-bastion`) |
| `ewb-sg-app-b` | `sg-01196204051d80343` | `ewb-vpc-b` | Custom ICMP - IPv4 | Echo Request | `10.10.2.10/32` (`ewb-app-a`) |

> Security groups are stateful, so outbound return traffic for permitted SSH and ICMP sessions is automatically allowed. Default allow-all outbound rules and default VPC Network ACLs were retained.

---

## Implementation & Verification Evidence

### 1. VPCs, Subnets & Internet Gateway

![VPC Configuration](screenshots/vpc-configuration.png)

### 2. Active VPC Peering Connection (`ewb-a-b-peer`)

![VPC Peering Active](screenshots/vpc-peering-active.png)

### 3. Custom Route Tables & Explicit Subnet Associations

![Route Tables](screenshots/route-tables.png)

### 4. Least-Privilege Security Groups

![Security Groups](screenshots/security-groups.png)

### 5. EC2 Instances (Public Bastion & Private App Hosts)

![EC2 Instances](screenshots/ec2-instances.png)

### 6. Private Connectivity & Controlled Failure Testing

Using local OpenSSH (`ssh-agent` forwarding via `-A` / `ProxyJump` through `ewb-bastion` without storing private keys on EC2 instances):

1. **Forward Path (`App-A -> App-B`):** `ping -c 4 10.20.1.10` from `10.10.2.10` succeeded with **4 packets transmitted, 4 received, 0% packet loss** (`rtt min/avg/max = 0.191/0.276/0.383 ms`).

![App-A to App-B Success](screenshots/app-a-to-app-b-success.png)

2. **Reverse Path & Private SSH (`App-B -> App-A`):** Connected to `10.20.1.10` via `ewb-bastion` (`10.10.1.10`) over VPC peering; `ping -c 4 10.10.2.10` succeeded with **4 packets transmitted, 4 received, 0% packet loss** (`rtt min/avg/max = 0.306/0.321/0.342 ms`).

![App-B to App-A Success](screenshots/app-b-to-app-a-success.png)

3. **Controlled ICMP Failure:** Temporarily revoked the `Custom ICMP - IPv4 Echo Request` rule (`10.10.2.10/32`) on `ewb-sg-app-b` while keeping SSH intact. Repeating `ping -c 4 10.20.1.10` from `App-A` resulted in **4 packets transmitted, 0 received, 100% packet loss**, proving reachability is governed by the security group rule.

![ICMP Failure](screenshots/icmp-failure.png)

4. **ICMP Recovery:** Restored the exact `10.10.2.10/32` ICMP Echo Request rule on `ewb-sg-app-b` and re-ran `ping -c 4 10.20.1.10` from `App-A`, immediately recovering to **4 packets transmitted, 4 received, 0% packet loss**.

![ICMP Recovery](screenshots/icmp-recovery.png)

---

## SSH Access Pattern (No Keys Stored on EC2)

Private keys never leave the local workstation. Using Windows OpenSSH `ssh-agent` forwarding (`ssh -A`) or `ProxyJump` (`~/.ssh/config`):

```sshconfig
Host ewb-bastion
  HostName <BASTION_PUBLIC_IP>
  User ec2-user
  IdentityFile ~/.ssh/ewb-lab.pem
  IdentitiesOnly yes

Host ewb-app-a
  HostName 10.10.2.10
  User ec2-user
  IdentityFile ~/.ssh/ewb-lab.pem
  IdentitiesOnly yes
  ProxyJump ewb-bastion

Host ewb-app-b
  HostName 10.20.1.10
  User ec2-user
  IdentityFile ~/.ssh/ewb-lab.pem
  IdentitiesOnly yes
  ProxyJump ewb-bastion
```

---

## Key Takeaways & Architecture Q&A

1. **Why is the return route needed?**
   VPC peering routes are not symmetric automatically. Without `10.10.0.0/16 -> pcx-0d7fb470086617bdc` in `ewb-rt-b-private`, echo requests or TCP SYNs would arrive at `App-B`, but `App-B` would have no route back to `10.10.0.0/16`.
2. **Why is the `App-B` SSH source the bastion private IP (`10.10.1.10/32`)?**
   When connecting via `ewb-bastion` (`ProxyJump` or `ssh -A`), the bastion initiates the second TCP connection to `10.20.1.10` over the peering link using its own private ENI IP (`10.10.1.10`), not the administrator's laptop public IP.
3. **Why does an `Active` peering connection not guarantee a successful ping?**
   `Active` only establishes the VPC-to-VPC link. Packets still require explicit route table entries in both source and destination subnets **and** matching inbound Security Group (and NACL) rules on the destination instance.
4. **Can VPC B use VPC A's Internet Gateway over peering?**
   No. AWS VPC Peering does not support transitive internet access (Edge-to-Edge routing through an IGW, NAT Gateway, or VPN); `ewb-vpc-b` remains completely isolated from the public internet.

---

## Resource Cleanup Checklist

To avoid ongoing EC2/public IPv4 charges after lab verification:

1. Terminate EC2 instances (`ewb-bastion`, `ewb-app-a`, `ewb-app-b`) and verify root EBS volumes are deleted.
2. Delete peer routes (`10.20.0.0/16` and `10.10.0.0/16` pointing to `pcx-0d7fb470086617bdc`) and delete peering connection `ewb-a-b-peer`.
3. Delete custom security groups (`ewb-sg-bastion`, `ewb-sg-app-a`, `ewb-sg-app-b`), disassociate and delete custom route tables, and delete subnets.
4. Detach and delete `ewb-igw-a`, then delete `ewb-vpc-a`, `ewb-vpc-b`, and the unused `ewb-lab` key pair.

See [documentation/project-details.pdf](documentation/project-details.pdf) for the complete EWB Cloud Labs workbook, submission rubric, and step-by-step guide.
