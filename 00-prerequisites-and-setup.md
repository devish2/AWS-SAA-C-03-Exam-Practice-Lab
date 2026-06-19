# Hands-On Labs: Setup & Prerequisites

These labs let you practice the concepts behind every question in this repo directly inside your own AWS account, instead of relying on a third-party lab platform. Each lab is self-contained, original, and cross-references the practice questions it reinforces.

## Before you start

1. **Use a dedicated, non-production AWS account if possible.** A fresh account also gives you the full 12-month Free Tier. Never run these labs in a production account.
2. **Set a budget alarm first.** Before touching anything else:
   - Go to **AWS Budgets** → Create budget → Zero spend budget (or a $5–10 monthly budget) → set an email alert. This is Lab 0 in Domain 4 below, but do it now regardless.
3. **Install the AWS CLI** and run `aws configure` with an IAM user (not root) that has appropriate permissions. Create that IAM user first:
   - IAM → Users → Create user → attach `AdministratorAccess` (fine for a personal learning account only) → create an access key for CLI use.
   - **Never use root account access keys.**
4. **Enable MFA on your root user** before doing anything else. This isn't a lab — it's just good hygiene for any AWS account.
5. **Pick one Region and stick with it** for these labs (e.g., `us-east-1` or whichever is closest to you) unless a lab specifically asks you to use two Regions.

## How each lab is structured

- **Maps to:** which practice-question file/numbers this lab reinforces — go test yourself with those questions right after.
- **Free Tier:** whether this lab stays within Free Tier limits if you clean up promptly.
- **Time:** rough time to complete.
- **Steps:** numbered, console-first (CLI alternatives noted where useful).
- **Validate:** how to confirm you actually did it right, not just clicked buttons.
- **Clean up:** **do this every time.** AWS resources left running are the #1 way people get surprise bills during exam prep.

## Lab index

| Domain | File | # Labs |
|---|---|---|
| Secure Architectures | [`domain-1-secure-labs.md`](./domain-1-secure-labs.md) | 6 |
| Resilient Architectures | [`domain-2-resilient-labs.md`](./domain-2-resilient-labs.md) | 6 |
| High-Performing Architectures | [`domain-3-high-performing-labs.md`](./domain-3-high-performing-labs.md) | 6 |
| Cost-Optimized Architectures | [`domain-4-cost-optimized-labs.md`](./domain-4-cost-optimized-labs.md) | 6 |

## A note on cost

Most labs below either stay entirely in Free Tier or cost a few cents to a couple of dollars if you clean up within an hour or two. A few (Multi-AZ RDS, NAT Gateways, cross-region replication) cost real money if left running for days — each of those labs is flagged with an explicit **⚠️ Cost warning** and a cleanup step. When in doubt, check the **Billing → Cost Explorer** dashboard the day after a lab.

[← Back to main README](../README.md)
