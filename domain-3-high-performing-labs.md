# Domain 3 Hands-On Labs: High-Performing Architectures

[← Back to labs index](./00-prerequisites-and-setup.md)

---

## Lab 3.1 — CloudFront caching a static S3 site, and proving the cache works

**Maps to:** Domain 3, Question 1
**Free Tier:** Yes (CloudFront has a generous free tier; S3 storage for a tiny site is negligible)
**Time:** 25 min (includes ~10–15 min CloudFront deployment time)

**Steps:**
1. Create an S3 bucket, enable static website hosting, upload a basic `index.html` with a timestamp or random number hardcoded in the text (so you can tell if you're seeing a cached vs. fresh copy).
2. Create a CloudFront distribution with the S3 bucket as the origin (use Origin Access Control, not a public bucket).
3. Wait for the distribution status to show "Deployed," then load the CloudFront domain name in a browser. Note the `X-Cache` response header (browser dev tools → Network tab) — first load should show `Miss from cloudfront`.
4. Reload the page — `X-Cache` should now show `Hit from cloudfront`.
5. Update `index.html` in S3 with a new value and reload the CloudFront URL — notice it **still shows the old cached version** (because of the cache TTL).
6. Go to CloudFront → **Invalidations** → create an invalidation for `/*`. Reload — now you see the updated content.

**Validate:** You directly observed cache hit/miss behavior and the need to invalidate the cache after an origin update — a very common real-world gotcha.

**Clean up:** Delete the CloudFront distribution (disable first, then delete once disabled — this takes a few minutes), empty and delete the S3 bucket.

---

## Lab 3.2 — ElastiCache cache-aside pattern in front of a database

**Maps to:** Domain 3, Question 2
**Free Tier:** Limited — small cost for `cache.t3.micro` if run beyond any free tier window
**Time:** 30 min

**Steps:**
1. Launch a small RDS MySQL instance and an ElastiCache Redis node in the same VPC, plus an EC2 instance to act as your "application."
2. Load one row of test data into a MySQL table (e.g., `product_id, name, price`).
3. From the EC2 instance, write (or use a short Python/Node script with `boto3`/`mysql2` and `redis` clients) a simple "cache-aside" read: check Redis for the key first; if missing ("cache miss"), query MySQL, then store the result in Redis with a TTL before returning it.
4. Run the read function twice and time each call (even `time` on a CLI script is fine). The first call should be visibly slower (hits MySQL); the second should be near-instant (hits Redis).
5. Manually update the row directly in MySQL, then immediately re-run the read function — notice it still returns the **stale cached value** until the TTL expires or you explicitly invalidate the cache key.

**Validate:** You measured a real latency difference between a cache hit and a cache miss, and personally hit the classic cache-invalidation problem this pattern introduces.

**Clean up:** Delete the ElastiCache cluster, delete the RDS instance, terminate the EC2 instance.

---

## Lab 3.3 — DynamoDB partition key design and the hot-partition problem

**Maps to:** Domain 3, Question 16
**Free Tier:** Yes (DynamoDB on-demand free tier covers light lab usage)
**Time:** 20 min

**Steps:**
1. Create a DynamoDB table named `lab-events`, partition key `event_type` (String), on-demand capacity.
2. Using the console's "Explore table items" or a short script, write 50 items where **every single item** uses the same `event_type` value (e.g., `"click"`), with a unique sort key or attribute for each.
3. Note the table's **Monitor** tab → look at `ConsumedReadCapacityUnits`/`ConsumedWriteCapacityUnits` and (if you push hard enough, e.g., via a loop with many rapid writes) you may see `ThrottledRequests` increase — all that load is being forced onto one partition's worth of key space.
4. Now create a second table `lab-events-v2`, partition key `event_type_shard` (String), and write items where you compute the key as `event_type#<random 0-9>` (e.g., `click#3`, `click#7`) — same conceptual data, but spread across 10 partition key values instead of 1.
5. Compare: with `lab-events-v2`, the same write volume is distributed across far more distinct partition key values.

**Validate:** You can explain, from a real (if small-scale) example, why a low-cardinality partition key concentrates load and how sharding the key with a random/calculated suffix distributes it.

**Clean up:** Delete both DynamoDB tables.

---

## Lab 3.4 — Auto Scaling target tracking reacting to real load

**Maps to:** Domain 3, Question 17; Domain 2, Question 3
**Free Tier:** Yes if kept under t3.micro Free Tier hours
**Time:** 25 min

**Steps:**
1. Reuse the Auto Scaling group setup from Domain 2 Lab 2.2 (launch template + ALB + ASG), but this time set **Min = 1, Desired = 1, Max = 4**, and add a **target tracking scaling policy** based on `ASGAverageCPUUtilization`, target value 30%.
2. SSH into the running instance and install stress-testing tooling: `sudo amazon-linux-extras install epel -y && sudo yum install -y stress` (or use `stress-ng` depending on AMI), then run `stress --cpu 2 --timeout 300` to spike CPU.
3. Watch the ASG **Activity** tab and the CloudWatch CPU metric over the next several minutes.

**Validate:** You should see the ASG launch additional instances as average CPU rises above the 30% target, and later scale back in once the `stress` command finishes and CPU drops.

**Clean up:** Delete the Auto Scaling group, ALB, target group, and launch template.

---

## Lab 3.5 — API Gateway response caching

**Maps to:** Domain 3, Question 13
**Free Tier:** No — API Gateway caching has an hourly cost starting around $0.02/hour for the smallest cache size; a 30-minute lab costs well under $0.05
**Time:** 20 min

**Steps:**
1. Create a simple Lambda function that returns the current timestamp in its response body (so you can visually tell a fresh response from a cached one).
2. Create a REST API in API Gateway with a `GET /time` resource integrated with that Lambda.
3. Deploy the API to a stage, call the endpoint twice a few seconds apart — confirm the timestamp changes each call (no caching yet).
4. On the stage, enable **caching**, smallest cache size, default TTL (e.g., 300 seconds). Redeploy/wait for the cache to activate.
5. Call the endpoint repeatedly over the next minute or two.

**Validate:** The timestamp in the response should now stay frozen across repeated calls within the TTL window, proving requests are being served from the API Gateway cache without invoking Lambda at all (check Lambda's CloudWatch invocation count — it should stop increasing).

**Clean up:** Disable/delete the stage cache, delete the API, delete the Lambda function.

---

## Lab 3.6 — Lambda cold start vs. Provisioned Concurrency

**Maps to:** Domain 3, Question 21
**Free Tier:** Provisioned Concurrency is **not** free — costs a small amount per GB-hour while configured; keep this lab under 15 minutes to keep cost negligible (a few cents)
**Time:** 15 min

**Steps:**
1. Create a Lambda function (Python or Node) with an artificially heavier init — e.g., import a few extra libraries or add a 1–2 second `sleep` in the module-level (not handler-level) code to make cold starts more visible.
2. Invoke it via the console or CLI (`aws lambda invoke`) after it's been idle a few minutes, and note the duration in the response/logs (check **Init Duration** in CloudWatch Logs).
3. Invoke it again immediately — note the much lower duration (warm start, no init).
4. Enable **Provisioned Concurrency** on the function (set to 1), wait for it to report "Ready."
5. Wait a few minutes without invoking, then invoke again and check the duration/logs.

**Validate:** With Provisioned Concurrency active, even an invocation after idle time shows no `Init Duration` cold-start penalty, compared to step 2.

**Clean up:** Disable/remove Provisioned Concurrency immediately after the test (this is the part of the lab most likely to cost money if forgotten), then delete the function.

---

[← Back to labs index](./00-prerequisites-and-setup.md)
