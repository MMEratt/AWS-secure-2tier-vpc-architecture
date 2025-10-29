# Cost Breakdown (eu-central-1 approximation)

- VPC/Subnets/Route Tables/IGW/Endpoint: **$0**
- NAT Gateway: **~$0.045/hour** + data (removed after tests)
- EC2 t2.micro: **Free tier eligible** (limits apply)
- SSM Session Manager: **$0** (standard)
- ALB/RDS: **Not deployed** (avoid idle cost)

**Best Practices**
- Create NAT only during outbound testing.
- Prefer Gateway Endpoint for S3/DynamoDB to avoid NAT egress.
- Stop/terminate EC2 when idle.
