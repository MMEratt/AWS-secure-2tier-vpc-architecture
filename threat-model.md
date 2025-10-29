# Threat Model — STRIDE (Condensed)

| STRIDE | Threat | Control |
|---|---|---|
| Spoofing | Identity/IP spoofing | IAM roles; SG source scoping (MyIP); no public IPs on private tier |
| Tampering | Data modification | TLS to ALB; AWS backbone to S3 via Gateway Endpoint; SG/NACL |
| Repudiation | Lack of audit | SSM session logs; CloudTrail; optional VPC Flow Logs |
| Information Disclosure | Public exposure | Private subnets; least-privilege IAM; WAF/OAC (future) |
| DoS | Traffic floods | ALB; consider AWS Shield (Advanced) |
| Elevation of Privilege | Excess permissions | Minimal IAM; separate roles; KMS for at-rest (future) |
