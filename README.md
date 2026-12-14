# SOP: Highly Available Web Application on AWS (Project 1)

| | |
|---|---|
| **Owner** | Nathan |
| **Region** | us-east-1 (N. Virginia) |
| **Status** | Phases 1–3 complete; Phase 4 (RDS, S3, CloudWatch) planned |
| **Last updated** | 2026-12-13 |

## 1. Purpose

This SOP documents how to build, verify and tear down a highly available web application on AWS by hand in the console. The design keeps web servers in private subnets with no public IPs and no SSH access, exposes only an Application Load Balancer (ALB) to the internet, and uses Auto Scaling to replace failed instances automatically.

This build is the baseline for Project 2, where the same infrastructure will be written in Terraform.

## 2. Architecture

![Architecture](AWS_LAb_Archetecture.svg)

**Traffic paths**

- **Inbound (users):** User → IGW → ALB (public subnets) → web instances (private subnets)
- **Outbound (patches, packages):** Instance → `privroutes` → NAT Gateway (Pub1) → `myroutes` → IGW → internet
- **Admin access:** Session Manager. The SSM agent opens an outbound HTTPS connection, so no inbound ports, SSH keys or public IPs are needed.

## 3. Resource inventory

> Mark anything billed hourly so it is not forgotten during teardown. Screenshots in this SOP have the account ID, ARNs and owner IDs blurred.

| Resource | Name | Key settings | Billed? |
|---|---|---|---|
| VPC | `my-vpc` | `10.0.0.0/16` | No |
| Subnet | `Pub1` | us-east-1a, `10.0.0.0/20` | No |
| Subnet | `Pub2` | us-east-1b, `10.0.16.0/20` | No |
| Subnet | `Priv1` | us-east-1a, `10.0.128.0/20` | No |
| Subnet | `Priv2` | us-east-1b, `10.0.144.0/20` | No |
| Internet gateway | `my-igw` | Attached to `my-vpc` | No |
| Route table | `myroutes` | `0.0.0.0/0 → my-igw`; Pub1, Pub2 | No |
| Route table | `privroutes` | `0.0.0.0/0 → NAT`; Priv1, Priv2 | No |
| NAT gateway | `MyNAT` | Zonal, in Pub1, public, Elastic IP | **Yes** |
| Elastic IP | — | Attached to NAT gateway | **Yes** |
| IAM role | `EC2Role` | Trusts `ec2.amazonaws.com`; `AmazonSSMManagedInstanceCore` | No |
| Security group | `Alb-SG` | Inbound HTTP 80 from `0.0.0.0/0` | No |
| Security group | `Web-SG` | Inbound HTTP 80 from `Alb-SG` only | No |
| Launch template | `Web-Lt` | AL2023, t3.micro, `Web-SG`, IAM role, user data (v2 = default) | No |
| Target group | `Web-TG` | HTTP 80; health check `/`, 30 s interval, 5 s timeout, healthy 5 / unhealthy 2, success code 200 | No |
| Load balancer | `ALB` | Internet-facing, Pub1 + Pub2, `Alb-SG` only | **Yes** |
| Auto Scaling group | `ASG` | Priv1 + Priv2, min 2 / desired 2 / max 4, health checks EC2 + ELB (300 s grace), target tracking 50% CPU (300 s warmup) | Instances: **Yes** |

**Tagging standard:** every resource gets `Project = aws-lab`.

## 3a. Dependency map

![Dependency map](dependency-map.png)

**How to read it:** each arrow points to what a piece **needs**. Solid blue arrows mean AWS will not let you create (or configure) the piece without its dependency. Dashed orange arrows mean the piece can be created without it, but will not **work** without it.

| # | Piece | Needs (AWS requires it to create) | Needs (to actually work) | Used by |
|---|---|---|---|---|
| 1 | VPC `my-vpc` | — | — | Everything |
| 2 | Subnets Pub1, Pub2 | VPC | — | `myroutes`, NAT gateway, ALB |
| 3 | Subnets Priv1, Priv2 | VPC | — | `privroutes`, ASG |
| 4 | Internet gateway `my-igw` | VPC (attachment) | — | `myroutes`, internet-facing ALB |
| 5 | Route table `myroutes` | VPC, IGW (route target), Pub1/Pub2 (associations) | — | NAT gateway (its path out) |
| 6 | Elastic IP | — | — | NAT gateway |
| 7 | NAT gateway `MyNAT` | Pub1 (subnet), Elastic IP | `myroutes` → IGW, to reach the internet | `privroutes` |
| 8 | Route table `privroutes` | VPC, NAT gateway (route target), Priv1/Priv2 (associations) | — | Instances, Session Manager |
| 9 | Security group `Alb-SG` | VPC | — | ALB, `Web-SG` rule |
| 10 | Security group `Web-SG` | VPC, `Alb-SG` (rule source) | — | Launch template |
| 11 | IAM role `EC2Role` + instance profile | — (trust `ec2.amazonaws.com`, policy `AmazonSSMManagedInstanceCore`) | — | Launch template, Session Manager |
| 12 | AMI (Amazon Linux 2023) | — (provided by AWS) | — | Launch template |
| 13 | Launch template `Web-Lt` v2 | AMI, `Web-SG`, `EC2Role` instance profile, user data | — | ASG |
| 14 | Target group `Web-TG` | VPC | Registered, healthy targets | ALB listener, ASG |
| 15 | Load balancer `ALB` + listener HTTP:80 | Pub1 + Pub2 (2+ AZs), `Alb-SG`, `Web-TG` (listener action) | IGW, because it is internet-facing | Users |
| 16 | Auto Scaling group `ASG` | `Web-Lt`, Priv1 + Priv2, `Web-TG` (attachment) | — | EC2 instances, scaling policy |
| 17 | EC2 instances | Created by the ASG | `privroutes` → NAT, so user data can install Apache | `Web-TG` |
| 18 | Scaling policy + CloudWatch alarms | ASG | — | ASG (scale out/in) |
| 19 | Session Manager access | — | `EC2Role` on the instance, outbound 443 via `privroutes` → NAT | Admins |

**Why this matters**

- **Build order** follows the table top to bottom: a piece can only be created after everything in its "Needs to create" column exists.
- **Teardown order** is the reverse: delete the pieces that others depend on **last**. For example, AWS will not delete `Alb-SG` while `Web-SG` still references it, and will not delete the VPC while the ALB, NAT gateway or subnets exist.
- **Troubleshooting** follows the "Needs to work" column. When something is created but broken, check those dependencies first, such as a NAT gateway with no route to the IGW, or instances that can't download packages.
- **Terraform** builds this same graph automatically. When one resource references another (for example, the ALB referencing `Web-TG`), Terraform knows to create `Web-TG` first and destroy it last.

## 4. Prerequisites

- An IAM user with admin rights for the lab (do not use the root user day to day)
- IAM access to billing activated, with the `Billing` policy attached to the user
- A monthly cost budget ($10–20) with email alerts in AWS Budgets
- Console region set to **us-east-1**

## 5. Build procedure

### Phase 1: Network

1. **Create the VPC.** VPC → Create VPC → **VPC only** → `my-vpc`, `10.0.0.0/16`.
2. **Create four subnets** in `my-vpc`, one public and one private per AZ (see the inventory for CIDRs).
   - Subnet CIDRs cannot be changed after creation; delete and recreate if wrong.
3. **Create the Internet Gateway** `my-igw`, then **Actions → Attach to VPC**. Confirm the state is **Attached**.
4. **Create `myroutes`.** Add `0.0.0.0/0 → my-igw`. Associate **Pub1** and **Pub2**.
5. **Create `privroutes`.** Leave only the `local` route for now. Associate **Priv1** and **Priv2**.
6. **Enable auto-assign public IPv4** on Pub1 and Pub2 only.

**Verify:** In the VPC **Resource map**, Pub1/Pub2 connect to `myroutes` → `my-igw`, Priv1/Priv2 connect to `privroutes`, and **nothing** connects to the main route table.

#### Evidence: Phase 1

**VPC resource map: public subnets → myroutes → my-igw, private subnets → privroutes → MyNAT**

![VPC resource map: public subnets → myroutes → my-igw, private subnets → privroutes → MyNAT](screenshots/01-vpc-resource-map.png)

**Four subnets across two AZs with their CIDRs**

![Four subnets across two AZs with their CIDRs](screenshots/02-subnets.png)

### Phase 2: Private access and outbound internet

1. **IAM role.** IAM → Roles → Create role → **AWS service → EC2** → attach `AmazonSSMManagedInstanceCore`.
   - Confirm **Trust relationships** shows `ec2.amazonaws.com`.
2. **Security group `Web-SG`** in `my-vpc`. No inbound rules yet; default outbound.
3. **NAT Gateway.** VPC → NAT gateways → Create → **Zonal**, subnet **Pub1**, connectivity **Public**, **Allocate Elastic IP**. Wait for **Available**.
4. **Route.** Add `0.0.0.0/0 → nat-…` to `privroutes`.
5. **Test instance (optional).** Launch a t3.micro in Priv1 with no public IP, `Web-SG`, the IAM role and no key pair.

**Verify:** Connect with **Session Manager** and run:

```bash
curl -I https://aws.amazon.com          # expect HTTP/2 200
curl https://checkip.amazonaws.com      # expect the NAT gateway's Elastic IP
```

#### Evidence: Phase 2

**privroutes: default route to the NAT gateway, both routes Active**

![privroutes: default route to the NAT gateway, both routes Active](screenshots/03-privroutes-routes.png)

### Phase 3: Load balancer and Auto Scaling

1. **Launch template `Web-Lt`.** AL2023, t3.micro, no key pair, **security group `Web-SG`** (no subnet), IAM instance profile set, and this user data:

   ```bash
   #!/bin/bash
   dnf install -y httpd
   echo "Hello World from $(hostname -f)" > /var/www/html/index.html
   systemctl enable --now httpd
   ```

2. **Security group `Alb-SG`** in `my-vpc`: inbound **HTTP 80 from `0.0.0.0/0`**.
3. **Update `Web-SG`:** inbound **HTTP 80 from `Alb-SG`** (security group reference, not a CIDR).
4. **Target group `Web-TG`:** Instances, HTTP 80, `my-vpc`, health check path `/`. Do not register targets.
5. **Application Load Balancer:** Internet-facing, subnets **Pub1 + Pub2**, security group **`Alb-SG` only** (remove `default`), listener **HTTP:80 → `Web-TG`**.
6. **Auto Scaling group:** launch template `Web-Lt` (version **Default**), subnets **Priv1 + Priv2**, attach to `Web-TG`, turn on **ELB health checks**, desired 2 / min 2 / max 4, target tracking at **50% average CPU**.

**Verify:**

1. `Web-TG` → Targets shows two **healthy** targets.
2. From a terminal, confirm traffic reaches both AZs:

   ```bash
   for i in 1 2 3 4 5 6; do curl -s http://<ALB-DNS-NAME>; done
   ```

   Expect two different hostnames, one in `10.0.128.0/20` (us-east-1a) and one in `10.0.144.0/20` (us-east-1b).

3. **Failover test:** terminate one instance and rerun the loop immediately. All responses should come from the surviving instance with no errors. Within a few minutes, Auto Scaling launches a replacement and both hostnames return.

#### Evidence: Phase 3 build

**Alb-SG: HTTP 80 from 0.0.0.0/0**

![Alb-SG: HTTP 80 from 0.0.0.0/0](screenshots/04-alb-sg.png)

**Web-SG: HTTP 80 from Alb-SG only (security group reference)**

![Web-SG: HTTP 80 from Alb-SG only (security group reference)](screenshots/05-web-sg.png)

**Launch template Web-Lt v2: t3.micro, Web-SG attached**

![Launch template Web-Lt v2: t3.micro, Web-SG attached](screenshots/06-launch-template-v2.png)

**ALB: internet-facing, in Pub1 (10.0.0.0/20) and Pub2 (10.0.16.0/20)**

![ALB: internet-facing, in Pub1 (10.0.0.0/20) and Pub2 (10.0.16.0/20)](screenshots/08-alb-network-mapping.png)

**ALB listener HTTP:80 forwarding to Web-TG**

![ALB listener HTTP:80 forwarding to Web-TG](screenshots/09-alb-listeners.png)

**ALB resource map: listener → rule → Web-TG → two healthy targets**

![ALB resource map: listener → rule → Web-TG → two healthy targets](screenshots/10-alb-resource-map.png)

**Web-TG health check settings**

![Web-TG health check settings](screenshots/11-target-group-health-checks.png)

**ASG details: Web-Lt (Default), private subnets, health checks EC2 + ELB, 300 s grace**

![ASG details: Web-Lt (Default), private subnets, health checks EC2 + ELB, 300 s grace](screenshots/13-asg-details.png)

**ASG attached to Web-TG**

![ASG attached to Web-TG](screenshots/14-asg-integrations.png)

**Target tracking policy: 50% average CPU, 300 s warmup**

![Target tracking policy: 50% average CPU, 300 s warmup](screenshots/16-scaling-policy.png)

**CloudWatch alarms created by the scaling policy (scale out fast, scale in slowly)**

![CloudWatch alarms created by the scaling policy (scale out fast, scale in slowly)](screenshots/17-cloudwatch-alarms.png)

#### Evidence: Phase 3 verification

**Two healthy targets, one in each AZ**

![Two healthy targets, one in each AZ](screenshots/12-target-group-targets.png)

**ASG instances in us-east-1a and us-east-1b, both on launch template version 2**

![ASG instances in us-east-1a and us-east-1b, both on launch template version 2](screenshots/15-asg-instances.png)

**curl loop: requests answered by instances in both AZs**

![curl loop: requests answered by instances in both AZs](screenshots/18-curl-load-balancing.png)

**ASG activity history: failed and terminated instances replaced automatically**

![ASG activity history: failed and terminated instances replaced automatically](screenshots/19-asg-activity-history.png)

## 6. Teardown procedure

Run at the end of every session. Order matters.

1. **Auto Scaling group** → Edit → desired **0**, min **0**, max **0**.
   - Do **not** terminate instances by hand; Auto Scaling will replace them.
2. **Delete the load balancer.**
3. **Delete the NAT gateway** and wait for **Deleted**.
4. **Release the Elastic IP** (EC2 → Elastic IPs). It keeps billing after the NAT is gone.
5. **Terminate** any standalone test instances.

**Verify:** EC2 → Instances, Volumes and Elastic IPs are empty (terminated instances are fine). Check **EC2 Global View** for other regions.

**Safe to keep (free):** VPC, subnets, route tables, IGW, security groups, launch template, target group, IAM role.

## 7. Cost reference (us-east-1, approximate)

| Resource | Per hour |
|---|---|
| NAT gateway | ~$0.045 + data processed |
| ALB | ~$0.0225 + capacity units |
| Public IPv4 (each) | ~$0.005 |
| t3.micro (each) | ~$0.0104 |
| **Full stack running** | **~$0.11/hour (~$80/month if forgotten)** |

Use **Cost Explorer → Group by: Usage type** with **Daily** granularity to confirm charges stop after teardown.

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Route error: "destination is equal to or more specific than this VPC's CIDR" | Used the VPC or subnet CIDR as the destination | Destination is `0.0.0.0/0` |
| Private subnet has no internet after adding NAT | Private subnets still associated with the main route table | Associate Priv1/Priv2 with `privroutes` explicitly |
| Instance never appears in Session Manager | IAM role trusts the wrong service, or no outbound path | Trust policy must be `ec2.amazonaws.com`; confirm NAT route |
| NAT gateway shows no subnet | Regional availability mode selected | Recreate as **Zonal** in Pub1 (cheaper for a lab) |
| `Web-TG` shows 0 targets | ASG not attached to target group, or page not refreshed | ASG → **Integrations** → Load balancing → add `Web-TG`; refresh |
| Browser spins / times out | Browser forced HTTPS; listener is HTTP only | Use `http://` explicitly |
| **504 Gateway Timeout** | ALB can reach the target's port but gets no response, often a security group mismatch | Check the instance's security group and `Web-SG` rules |
| Instances launch with `default` security group | Launch template has no security group | New template version with `Web-SG`, set as default, replace instances |
| Instances keep coming back during teardown | Terminated by hand while ASG min/desired > 0 | Set ASG desired/min/max to 0 |

## 9. Lessons learned

**Launch template missing a security group (Phase 3).**

- **Situation:** Both targets passed health checks, but the site returned 504 errors after the ALB's `default` security group was removed.
- **Cause:** The launch template had no security group, so instances received the VPC `default` group. The ALB could only reach them while it also held `default`, because that group allows traffic from its own members.
- **Fix:** Created launch template version 2 with `Web-SG`, set it as default, and replaced the instances. Timing mattered: a replacement launched before the new default was set still used version 1.
- **Takeaway:** Health checks passing does not prove the intended path works. Verify the security groups on the instances themselves, and remember that template versions are immutable, which gives a change history (CM-3).

**Evidence:** the launch template history shows version 1 (no security group) and the fixed version 2.

![Launch template versions](screenshots/07-launch-template-versions.png)

## 10. Security and compliance notes

| Control | How this build supports it |
|---|---|
| **AC-6** Least privilege | `Web-SG` accepts HTTP only from `Alb-SG`; IAM role scoped to SSM |
| **SC-7** Boundary protection | Only the ALB is internet-facing; web tier in private subnets with no inbound internet route |
| **AC-17** Remote access | Session Manager instead of SSH; no open admin ports or keys |
| **AU-2 / AU-12** Audit events | Session Manager sessions can be logged to CloudWatch/S3; CloudTrail records API activity |
| **CM-2 / CM-3** Baseline and change control | Launch template versions define a repeatable instance baseline |
| **SC-8** Transmission confidentiality | **Gap:** HTTP only. Add an ACM certificate and an HTTPS listener with HTTP→HTTPS redirect. |

## 11. Next steps

- **Phase 4:** RDS (Multi-AZ) in private subnets, S3 for static content, CloudWatch dashboard and alarms
- **Project 2:** Rebuild this stack in Terraform (`main.tf`, `variables.tf`, `outputs.tf`)
- **Project 3:** CI/CD with CodePipeline, CodeBuild and CodeDeploy
