# Secure 2‑Tier VPC Architecture (AWS)

![Project](https://img.shields.io/badge/Project-Secure%202--Tier%20VPC-darkgreen)
![Tech](https://img.shields.io/badge/Tech-AWS%20VPC%20%7C%20NAT%20%7C%20Endpoint%20%7C%20SSM-blue)
![Pillars](https://img.shields.io/badge/Well--Architected-Security%20%26%20Cost%20Optimization-orange)

## 1. Executive Summary
Enterprise‑style secure, cost‑efficient 2‑tier VPC design. Internet‑facing ingress is handled by an ALB pattern; the application tier runs in private subnets with no public IP exposure. Outbound Internet is enabled via ephemeral NAT Gateway, while data access to Amazon S3 uses the S3 Gateway Endpoint path to avoid Internet egress and reduce costs. Administration is performed via AWS Systems Manager Session Manager for bastionless access and auditability.

## 2. Architecture Overview
- VPC: 10.0.0.0/16 (two AZs)
- Public Subnets: 10.0.1.0/24, 10.0.2.0/24 (Auto‑assign Public IPs)
- Private Subnets: 10.0.3.0/24, 10.0.4.0/24 (No public IPs)
- IGW: Internet ingress/egress for public tier (ALB/bastion)
- NAT Gateway: Outbound‑only for private workloads (created only for tests, then removed)
- S3 Gateway Endpoint: Private S3 access over AWS backbone (no Internet)
- SSM Session Manager: Bastionless administration with logs
- Security Groups: Stateful enforcement; least privilege

See /diagrams/architecture-smart-dark.png and /troubleshooting/network-debug-flow-dark.png.

## 3. Security Posture & Controls
- Segmentation: Private tier has no public IPs; only ALB/bastion exposed.
- Least Privilege IAM: EC2 role limited to SSM + S3 read (test scope).
- Private Data Plane: S3 via Gateway Endpoint.
- Defense‑in‑Depth: SG (stateful), NACL (stateless), IAM, endpoints, routing.
- Bastionless Ops: Prefer SSM over public SSH.

## 4. Cost Optimization Strategy
- Replace NAT egress to S3 with Gateway Endpoint.
- Keep NAT ephemeral (create → validate → delete).
- Avoid idle ALB/RDS in labs; use free‑tier instances where possible.
- See /cost/cost-breakdown.md for details.

## 5. Network Access Flow
- Public inbound: Client → IGW → ALB (HTTPS).
- Private outbound Internet: Private EC2 → NAT → IGW.
- Private S3 access: Private EC2 → S3 Gateway Endpoint → S3 (no Internet).
- Admin: SSM Session Manager (MFA/audit recommended).

## 6. Test Evidence
All flow validations are in /evidence/flow-test-log.md (commands + outcomes).

## 7. Threat Model (STRIDE)
See /security/threat-model.md for a condensed matrix and mitigations.

## 8. Operations & Monitoring
Recommended: CloudWatch Alarms, ALB Logs (if used), VPC Flow Logs, CloudTrail.

## 9. Future Enhancements (IaC)
- Re‑implement using Terraform (modular VPC + endpoints + IAM).
- CI/CD validations and cost guardrails.
- Optional: WAF + CloudFront OAC fronting the ALB.

---

### Author
**M. Mustafa Erat** — **Junior Cloud Engineer (AWS)**  
LinkedIn: https://www.linkedin.com/in/mustafa-erat-a997721b7  
GitHub: https://github.com/MMEratt

---

## Ek: Türkçe Özet
Bu proje, güvenli ve maliyet‑odaklı 2 katmanlı VPC mimarisini uygular. Private katmandaki sunucular internete doğrudan açılmaz; yalnızca NAT üzerinden dışa yönlü erişim yapar. S3 erişimi Gateway Endpoint ile internete çıkmadan sağlanır. Test kanıtları ve diyagramlar repodadır. Maliyet en aza indirilmiş, güvenlik AWS Well‑Architected prensiplerine uygundur.
