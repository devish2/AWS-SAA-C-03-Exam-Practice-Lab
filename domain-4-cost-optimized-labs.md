# Domain 4 Hands-On Labs: Cost-Optimized Architectures

[← Back to labs index](./00-prerequisites-and-setup.md)

---

## Lab 4.0 — Set up a zero-spend budget alarm (do this first, before any other lab)

**Maps to:** Domain 4, Question 13
**Free Tier:** Yes — AWS Budgets is free for the first 2 budgets
**Time:** 5 min

**Steps:**
1. Billing and Cost Management → Budgets → Create budget.
2. Choose **Zero spend budget** (alerts the moment any cost is incurred) or a custom **Cost budget** of $5–10/month.
3. Add your email as a notification recipient at 80% and 100% of budget (or for the zero-spend option, on any spend).
4. Save.

**Validate:** Check **Budgets** the next day — you should see it tracking actual spend against your threshold.

**Clean up:** Nothing to clean up — leave this running permanently while you work through the rest of this repo.

---

## Lab 4.1 — S3 Lifecycle policy moving objects through storage classes automatically

**Maps to:** Domain 4, Questions 4, 5, 19
**Free Tier:** Yes
**Time:** 15 min (the transitions themselves take up to 24–48 hours to actually execute, but the policy creation and validation of the rule is the point of this lab)

**Steps:**
1. Create an S3 bucket and upload a handful of test objects under a prefix like `logs/`.
2. Go to **Management → Lifecycle rules → Create lifecycle rule**.
3. Configure: transition current versions to **Standard-IA** after 30 days, transition to **Glacier Deep Archive** after 90 days, and expire (delete) objects after 365 days. Apply to the `logs/` prefix.
4. Save the rule and open it again to review the JSON/rule summary — confirm each transition step and day count.
5. Optional: to see a transition happen without waiting 30 days, create a *second* test rule with a 1-day transition to Standard-IA on a separate test prefix, and check back tomorrow to confirm the storage class actually changed (S3 → object → Properties → Storage class).

**Validate:** You configured a rule that mirrors the answer in Domain 4 Question 19, and (if you do the optional step) directly observed a storage class transition execute.

**Clean up:** Empty and delete the bucket once you're done validating (don't leave Deep Archive test objects sitting around indefinitely — retrieval has both cost and multi-hour delay if you forget about them).

---

## Lab 4.2 — Find and fix waste with Trusted Advisor and Compute Optimizer

**Maps to:** Domain 4, Questions 7, 8
**Free Tier:** Yes — core Trusted Advisor checks and Compute Optimizer are free
**Time:** 15 min

**Steps:**
1. Launch a `t3.micro` EC2 instance and immediately stop using it (just let it idle — don't run any workload on it) for at least 15–20 minutes.
2. Create and then detach an EBS volume from any instance so it becomes "unattached" (or just create a standalone volume and never attach it).
3. After some time has passed, go to **Trusted Advisor → Cost Optimization** category and look for "Low Utilization Amazon EC2 Instances" and "Underutilized Amazon EBS Volumes" checks (note: some checks need 14 days of data and a Business/Enterprise support plan to fully populate — on a Basic support plan you'll still see the core checks, just with limited history).
4. Separately, open **AWS Compute Optimizer**, opt it in if not already enabled, and after it's had time to collect metrics, review its EC2 instance recommendations.

**Validate:** You can identify, in your own account, at least one flagged resource (the unattached EBS volume should show up quickly) and explain what action the tool recommends and why.

**Clean up:** Delete the unattached EBS volume and terminate the EC2 instance.

---

## Lab 4.3 — Avoid NAT Gateway charges with a Gateway VPC Endpoint

**Maps to:** Domain 4, Question 10; Domain 1, Question 28
**⚠️ Cost warning:** NAT Gateways cost roughly $0.045/hour plus per-GB data processing — keep this lab under an hour and delete the NAT Gateway promptly (Gateway VPC Endpoints themselves are free)
**Time:** 25 min

**Steps:**
1. In a VPC with a private subnet, set up a NAT Gateway in a public subnet, with the private subnet's route table pointing `0.0.0.0/0` to it (standard private subnet egress setup).
2. Launch a `t3.micro` instance in the private subnet (no public IP), with an IAM role granting S3 read access (reuse the role from Domain 1 Lab 1.1).
3. From that instance (you'll need a bastion or Session Manager to reach it, since it has no public IP — Session Manager is the cleaner option and avoids needing a bastion at all), run `aws s3 ls` against a bucket — this traffic currently flows out through the NAT Gateway.
4. Create a **Gateway VPC Endpoint** for S3 in the same VPC, associated with the private subnet's route table.
5. Run the same `aws s3 ls` command again. Functionally identical result, but now check **VPC → Endpoints** — the route table now has an entry for the S3 prefix list pointing to the endpoint instead of routing that traffic through the NAT Gateway.

**Validate:** You can see in the route table that S3-bound traffic now has a more specific route via the Gateway Endpoint rather than falling through to the NAT Gateway's default route — this is the mechanism that avoids NAT processing charges for S3/DynamoDB traffic specifically.

**Clean up:** Delete the Gateway VPC Endpoint, delete the NAT Gateway (this is the one most likely to cost you money if forgotten — don't skip this), release any associated Elastic IP, terminate the EC2 instance.

---

## Lab 4.4 — Request a Spot Instance and observe the discount and interruption notice

**Maps to:** Domain 4, Question 2; Domain 2, Question 25
**Free Tier:** No, but Spot pricing is typically 60–90% cheaper than On-Demand — expect a few cents for a short lab
**Time:** 15 min

**Steps:**
1. EC2 → Launch instance → under **Advanced details → Purchasing option**, select **Spot Instances**, leave max price at the default (On-Demand cap).
2. Launch a `t3.micro` (or similar) Spot Instance and note the price shown compared to that instance type's On-Demand price (visible on the EC2 pricing page or in the launch wizard itself).
3. Once running, check **EC2 → Spot Requests** to see your request's fulfilled price vs. the On-Demand rate.
4. While connected to the instance, run `curl -s http://169.254.169.254/latest/meta-data/spot/instance-action` — under normal conditions this returns nothing/404 (no interruption pending), which is expected; the point is to know this endpoint exists and is what production code should poll to detect an upcoming 2-minute interruption warning.

**Validate:** You can state the actual discount percentage you observed for your instance type/Region at that moment, and you know the exact metadata endpoint an application should check for interruption warnings.

**Clean up:** Terminate the Spot Instance (cancel the Spot request too, if it's still listed as open).

---

## Lab 4.5 — Right-size storage cost: gp3 vs. gp2 for the same workload

**Maps to:** Domain 4, Question 15
**Free Tier:** Yes (within the 30GB EBS Free Tier allotment)
**Time:** 10 min

**Steps:**
1. Create two 20GB EBS volumes in the same AZ: one `gp2`, one `gp3`.
2. Open each volume's details and compare: gp2's IOPS is fixed based on size (3 IOPS/GB, so 20GB = baseline 100 IOPS, up to burst); gp3 defaults to 3,000 IOPS and 125 MB/s **regardless of size**, and both IOPS and throughput can be increased independently of size for an additional cost.
3. On the gp3 volume, try modifying it (**Actions → Modify volume**) to set IOPS to 6,000 without changing the 20GB size — note this is possible.
4. Try the same on the gp2 volume — note that gp2 has no independent IOPS field at all; the only way to get more baseline IOPS is to increase the volume size.

**Validate:** You can explain concretely, from the console UI itself, why gp3 lets you pay only for the performance you need rather than over-provisioning capacity just to get more IOPS.

**Clean up:** Delete both volumes (they're not attached to anything, so no detach step needed first).

---

[← Back to labs index](./00-prerequisites-and-setup.md)
