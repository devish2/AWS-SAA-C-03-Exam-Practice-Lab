# Domain 2 Hands-On Labs: Resilient Architectures

[← Back to labs index](./00-prerequisites-and-setup.md)

---

## Lab 2.1 — Force an RDS Multi-AZ failover and watch DNS update

**Maps to:** Domain 2, Questions 1, 21
**⚠️ Cost warning:** Multi-AZ `db.t3.micro` is **not** Free Tier (Free Tier only covers Single-AZ). This lab costs roughly $0.05–$0.15/hour. Complete it in under an hour and delete immediately.
**Time:** 30 min

**Steps:**
1. Create an RDS MySQL instance, `db.t3.micro`, and enable **Multi-AZ deployment**.
2. Once available, note the instance's endpoint (a DNS name, not an IP).
3. From a connected client (e.g., EC2 in the same VPC, or your laptop if publicly accessible with proper security group rules), run `nslookup <your-endpoint>` and note the IP it currently resolves to.
4. In the RDS console, select the instance → **Actions → Reboot** → check **"Reboot with failover"**.
5. While it's failing over, repeatedly run `nslookup <your-endpoint>` every 10–15 seconds.

**Validate:** You'll see the IP address the endpoint resolves to change once failover completes — proving Multi-AZ failover works via DNS repointing to the standby, not application reconfiguration.

**Clean up:** Delete the RDS instance immediately (skip final snapshot for a pure lab, or take one if you want practice restoring from it).

---

## Lab 2.2 — Auto Scaling group survives an AZ-style failure

**Maps to:** Domain 2, Questions 3, 15, 20
**Free Tier:** Yes if you stay under the t3.micro Free Tier hour allotment
**Time:** 25 min

**Steps:**
1. Create a Launch Template using a `t3.micro` Amazon Linux instance with user data that installs and starts a basic web server (same as Lab 1.2).
2. Create an Application Load Balancer spanning at least 2 AZs, with a target group using a health check path of `/`.
3. Create an Auto Scaling group using the launch template, attached to the ALB's target group, with **Desired = 2, Min = 2, Max = 4**, spread across 2 AZs.
4. Confirm both instances pass the ALB health check (Target group → Targets tab → "healthy").
5. Manually terminate **one** of the two instances directly from EC2 (simulating an unexpected failure).

**Validate:** Watch the ASG **Activity** tab — within a couple of minutes it should automatically launch a replacement instance to restore desired capacity, and the ALB should continue serving traffic from the surviving instance the whole time with zero manual intervention.

**Clean up:** Delete the Auto Scaling group (this terminates its instances), delete the ALB and target group, delete the launch template.

---

## Lab 2.3 — S3 Versioning protects against accidental overwrite/delete

**Maps to:** Domain 2, Question 7
**Free Tier:** Yes
**Time:** 10 min

**Steps:**
1. Create an S3 bucket with **Versioning enabled**.
2. Upload a file `notes.txt` containing "version 1".
3. Overwrite it by uploading a new `notes.txt` containing "version 2".
4. Delete `notes.txt` entirely via the console.
5. Go to the bucket, toggle **"Show versions"** — you'll see the object with a delete marker plus both prior versions still present.
6. Select and delete the delete marker itself.

**Validate:** Once the delete marker is removed, the object reappears with its latest real version intact — demonstrating that "deleting" a versioned object is reversible.

**Clean up:** Empty the bucket (you must delete all versions and delete markers, not just "current" objects — console has a "Delete all versions" option) and delete the bucket.

---

## Lab 2.4 — Decouple two components with SQS and a Dead-Letter Queue

**Maps to:** Domain 2, Questions 9, 10
**Free Tier:** Yes (1M requests/month free)
**Time:** 20 min

**Steps:**
1. Create two SQS standard queues: `lab-main-queue` and `lab-dlq`.
2. On `lab-main-queue`, configure a **redrive policy**: maxReceiveCount = 1, dead-letter queue = `lab-dlq` (set this low on purpose so you can see it trigger quickly).
3. Send a test message to `lab-main-queue` via the console ("Send and receive messages").
4. Receive the message via the console **but don't delete it** — just close the tab/let the visibility timeout expire (default 30s, so wait ~35 seconds).
5. Receive it again from `lab-main-queue` (this is now the 2nd receive) without deleting it again, and wait for visibility timeout to expire once more.
6. Check `lab-dlq` — the message should now have moved there since it exceeded maxReceiveCount.

**Validate:** The message that repeatedly failed to be processed (deleted) automatically landed in the DLQ instead of being lost or endlessly retried in the main queue forever.

**Clean up:** Delete both queues.

---

## Lab 2.5 — Route 53 health-check failover between two endpoints

**Maps to:** Domain 2, Question 6
**Free Tier:** No — Route 53 hosted zones are ~$0.50/month and health checks ~$0.50/month each; cost is negligible (under $0.10) if you delete same-day, but you do need a registered domain or can use a subdomain of one you already control
**Time:** 25 min

**Steps:**
1. Stand up two simple endpoints — e.g., two EC2 instances in different Regions (or simplest: an S3 static website endpoint plus an EC2 instance) each serving a distinct test page so you can tell them apart.
2. Route 53 → Health checks → create one health check per endpoint, monitoring HTTP on `/`.
3. Create a hosted zone (or use an existing one) and two records of type A with the same name: one set as **Primary** with failover routing policy pointing to endpoint 1's health check, one set as **Secondary** pointing to endpoint 2.
4. Confirm DNS queries to your record resolve to the primary endpoint.
5. Stop the primary endpoint (e.g., stop the EC2 instance) so its health check goes unhealthy.
6. Re-query DNS after the health check fails (may take a couple of minutes).

**Validate:** Once the primary is marked unhealthy, Route 53 starts returning the secondary endpoint's address — automatic DNS-level failover with no application changes.

**Clean up:** Delete the health checks, delete the failover records, terminate both endpoints.

---

## Lab 2.6 — Externalize session state so instance termination doesn't log users out

**Maps to:** Domain 2, Question 8
**Free Tier:** ElastiCache `cache.t3.micro` has limited free tier on some account types — check current Free Tier terms; otherwise a few cents/hour
**Time:** 25 min

**Steps:**
1. Launch a small ElastiCache Redis cluster (`cache.t3.micro`, single node, in the same VPC as a test EC2 instance).
2. On an EC2 instance in that VPC, install `redis-cli` (`sudo dnf install -y redis6` or similar) and connect to the cluster's endpoint.
3. Simulate "session writes" by setting a few keys: `redis-cli -h <endpoint> set session:user123 "logged_in"`.
4. Confirm you can read it back: `redis-cli -h <endpoint> get session:user123`.
5. Terminate the EC2 instance entirely, then launch a brand-new one in the same VPC and repeat the `get` command from the new instance.

**Validate:** The session data is still there after the "instance" that wrote it is gone — proving the data wasn't tied to any single compute instance's lifecycle, the core idea behind stateless application tiers.

**Clean up:** Delete the ElastiCache cluster and terminate the EC2 instance(s).

---

[← Back to labs index](./00-prerequisites-and-setup.md)
