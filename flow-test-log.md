# Flow Test Evidence

1) Public EC2 → Internet: ✅ Public IP via IGW
2) Public EC2 → Private EC2 (ping): ✅ inbound blocked by SG (100% loss) — expected
3) Private EC2 → Internet: ✅ NAT path works
4) Private EC2 → S3: ✅ via Gateway Endpoint (no Internet egress)
