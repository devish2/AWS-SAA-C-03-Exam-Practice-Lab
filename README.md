# AWS Certified Solutions Architect – Associate (SAA-C03) — Hands-On Labs

24 original, self-contained hands-on labs (6 per exam domain) that you run directly in your own AWS account. Each lab is cross-referenced to a specific question in the companion practice-question repo, so you can drill the concept and then go test yourself on it.

**Companion repo (100 practice questions):** [devish2/AWS-SAA-C-03-Exam-Practice](https://github.com/devish2/AWS-SAA-C-03-Exam-Practice)

## Start here

👉 [`00-prerequisites-and-setup.md`](./00-prerequisites-and-setup.md) — set up your account, a non-root IAM user, and (importantly) a budget alarm before doing anything else.

## Lab files

| File | Domain | Labs |
|---|---|---|
| [`domain-1-secure-labs.md`](./domain-1-secure-labs.md) | Design Secure Architectures | IAM roles, security groups vs. NACLs, KMS, Secrets Manager rotation, S3 Block Public Access, cross-account roles |
| [`domain-2-resilient-labs.md`](./domain-2-resilient-labs.md) | Design Resilient Architectures | RDS Multi-AZ failover, Auto Scaling self-healing, S3 versioning, SQS + DLQ, Route 53 failover, externalized session state |
| [`domain-3-high-performing-labs.md`](./domain-3-high-performing-labs.md) | Design High-Performing Architectures | CloudFront caching, ElastiCache cache-aside, DynamoDB hot partitions, target tracking scaling, API Gateway caching, Lambda Provisioned Concurrency |
| [`domain-4-cost-optimized-labs.md`](./domain-4-cost-optimized-labs.md) | Design Cost-Optimized Architectures | Budget alarms, S3 lifecycle policies, Trusted Advisor/Compute Optimizer, NAT Gateway vs. VPC endpoint cost, Spot Instances, gp2 vs. gp3 |

## How to use this alongside the practice questions

1. Open the matching domain file in the [practice questions repo](https://github.com/devish2/AWS-SAA-C-03-Exam-Practice).
2. Do the lab here first — actually click the buttons in your own AWS account.
3. Go back and answer that domain's questions from memory of what you just did, not just theory.
4. Run **Clean up** at the end of every lab. A few labs (RDS Multi-AZ, NAT Gateway, Lambda Provisioned Concurrency) cost real money if left running — each is flagged with a ⚠️ cost warning.

## Why this exists as a separate repo

Keeping practice questions and hands-on labs in separate repos lets each stand on its own — someone can star/fork just the question bank, or just the labs, without pulling in the other. They're designed to be used together but don't depend on each other technically; all the labs run against your own AWS account, not against anything in the question repo.

## Important considerations

- AWS services and console UI change over time. If a step here looks outdated, please open an issue or PR.
- These are original, from-scratch exercises — not copied from AWS workshops, Qwiklabs, or any other lab platform.
- This is a study supplement, not a guarantee of passing the exam.

## License

MIT — use freely, just don't misrepresent it as official AWS material.
