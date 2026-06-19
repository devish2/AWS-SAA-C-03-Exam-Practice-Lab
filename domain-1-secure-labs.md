# Domain 1 Hands-On Labs: Secure Architectures

[← Back to labs index](./00-prerequisites-and-setup.md)

---

## Lab 1.1 — Stop using access keys: IAM roles for EC2

**Maps to:** Domain 1, Questions 2–3
**Free Tier:** Yes (t2.micro/t3.micro instance, stay under 750 hrs/month)
**Time:** 15 min

**Steps:**
1. Create an S3 bucket (any unique name), upload one small text file to it.
2. IAM → Roles → Create role → trusted entity **AWS service → EC2** → attach `AmazonS3ReadOnlyAccess` → name it `lab-ec2-s3-role`.
3. Launch a `t3.micro` EC2 instance (Amazon Linux 2023). Under **Advanced details → IAM instance profile**, attach `lab-ec2-s3-role`. Allow SSH from your IP only in the security group.
4. SSH into the instance. Run `aws s3 ls` and `aws s3 cp s3://your-bucket-name/yourfile.txt .` — it should work with **zero credentials configured**.
5. Run `cat ~/.aws/credentials` — confirm the file doesn't exist. The instance never had static keys.

**Validate:** You successfully called S3 from the instance with no `aws configure` ever run on it. Run `curl http://169.254.169.254/latest/meta-data/iam/security-credentials/lab-ec2-s3-role` to see the temporary, auto-rotated credentials AWS is injecting.

**Clean up:** Terminate the EC2 instance. Delete the IAM role if you don't plan to reuse it. Empty and delete the S3 bucket.

---

## Lab 1.2 — Security groups vs. NACLs (stateful vs. stateless)

**Maps to:** Domain 1, Question 10; Domain 2 networking concepts
**Free Tier:** Yes
**Time:** 20 min

**Steps:**
1. Launch a `t3.micro` instance in a public subnet with a security group allowing inbound HTTP (80) and SSH (22) from your IP. Install a simple web server (`sudo dnf install -y httpd && sudo systemctl start httpd && echo "lab test" | sudo tee /var/www/html/index.html`).
2. Confirm you can load the page in a browser via the instance's public IP.
3. Go to the subnet's **Network ACL** → add an inbound **DENY** rule for port 80 from `0.0.0.0/0` with a low rule number (e.g., 90), keeping the default ALLOW rules below it.
4. Reload the page — it should now fail, even though the security group still allows it.
5. Now also add an **outbound DENY** rule for ephemeral ports (1024–65535) in the NACL and try again — notice how NACLs require explicit outbound rules for return traffic because they're stateless, unlike security groups.
6. Remove the deny rules and confirm access is restored.

**Validate:** You can explain, from direct observation, why a security group "allow" wasn't enough to override a NACL "deny," and why NACLs need explicit rules for return traffic.

**Clean up:** Terminate the instance. Revert the NACL to default rules (or delete it if custom).

---

## Lab 1.3 — Encrypt an S3 bucket with a customer-managed KMS key

**Maps to:** Domain 1, Question 1
**Free Tier:** KMS has a small free tier (20,000 requests/month); CMK itself is ~$1/month if not deleted
**Time:** 15 min

**Steps:**
1. KMS → Create key → Symmetric → name it `lab-s3-cmk`. Note the key ARN.
2. Create a new S3 bucket. Under **Default encryption**, choose **SSE-KMS** and select `lab-s3-cmk`.
3. Upload a file via console. Check its **Properties** tab → confirm encryption shows your CMK, not `aws/s3`.
4. Go to **CloudTrail** → Event history → filter for `Decrypt` or `GenerateDataKey` events tied to your key — you should see an entry from the upload.
5. In KMS, **disable** the key, then try uploading another file or downloading the existing one — it should fail.
6. Re-enable the key to restore access.

**Validate:** You directly observed that disabling the CMK breaks access to objects encrypted with it — proving customer control over the key, unlike SSE-S3.

**Clean up:** Empty and delete the bucket. Schedule the KMS key for deletion (KMS enforces a 7–30 day waiting period — set 7 days to minimize lingering cost).

---

## Lab 1.4 — Secrets Manager with automatic rotation

**Maps to:** Domain 1, Question 6
**Free Tier:** No — Secrets Manager is ~$0.40/secret/month plus a small per-API-call cost; this lab costs well under $1 if cleaned up same day
**Time:** 20 min

**Steps:**
1. Launch a free-tier-eligible RDS MySQL instance (`db.t3.micro`, no Multi-AZ, 20GB storage) with a master username/password you set manually.
2. Secrets Manager → Store a new secret → **Credentials for RDS database** → enter the same username/password → select the RDS instance.
3. After creation, open the secret → **Rotation configuration** → enable automatic rotation → 30 days (you won't wait 30 days, just confirm it's configured) → Secrets Manager will create a Lambda rotation function automatically.
4. Click **Rotate secret immediately** to manually trigger one rotation cycle and watch it complete.
5. Retrieve the secret value via CLI: `aws secretsmanager get-secret-value --secret-id <your-secret-name>` and confirm the password changed from what you originally set.

**Validate:** The password stored in the secret is now different from the one you typed in at RDS creation — rotation actually ran and updated both the secret and the database.

**Clean up:** Delete the RDS instance (skip final snapshot for a pure lab). Delete the secret (Secrets Manager enforces a recovery window — set it to 7 days, the minimum). Delete the auto-created rotation Lambda function.

---

## Lab 1.5 — Block public access and prove it works

**Maps to:** Domain 1, Question 8
**Free Tier:** Yes
**Time:** 10 min

**Steps:**
1. Create an S3 bucket. **Uncheck** "Block all public access" at creation (acknowledge the warning).
2. Add a bucket policy granting `s3:GetObject` to `Principal: "*"`. Upload a file and confirm you can open it via its public URL in an incognito browser window.
3. Go back to **Permissions → Block public access** and turn **all four settings back on**.
4. Reload the same public URL.

**Validate:** Even though the bucket policy still technically grants public access, Block Public Access now overrides it and the object is inaccessible — confirming it's a hard override, not just a default.

**Clean up:** Empty and delete the bucket.

---

## Lab 1.6 — Cross-account access with an IAM role (no shared credentials)

**Maps to:** Domain 1, Question 12
**Free Tier:** Yes (requires a second AWS account — you can use the AWS Organizations free secondary account, or skip this lab if you only have one account)
**Time:** 20 min

**Steps:**
1. In **Account B**, create an S3 bucket and upload a file. Create an IAM role named `cross-account-read-role` with a **trust policy** specifying Account A's account ID as the trusted principal, and a permissions policy scoped to `s3:GetObject` on that one bucket only.
2. In **Account A**, attach a policy to your IAM user/role allowing `sts:AssumeRole` on that specific role ARN.
3. From Account A's CLI: `aws sts assume-role --role-arn arn:aws:iam::ACCOUNT_B_ID:role/cross-account-read-role --role-session-name lab-session`.
4. Export the returned temporary `AccessKeyId`, `SecretAccessKey`, and `SessionToken` as environment variables, then run `aws s3 cp s3://account-b-bucket/file.txt .` — it should succeed using only temporary credentials.
5. Try `aws s3 ls` on a *different* bucket in Account B — it should fail, proving the permissions are scoped to exactly what was granted.

**Validate:** You accessed another account's S3 object without ever creating an IAM user or sharing a password/access key in Account B.

**Clean up:** Delete the role in Account B, empty and delete the bucket.

---

[← Back to labs index](./00-prerequisites-and-setup.md)
