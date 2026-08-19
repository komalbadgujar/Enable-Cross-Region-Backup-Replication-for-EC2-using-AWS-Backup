# Enable Cross-Region Backup Replication for EC2 using AWS Backup

## 📌 Objective
Configure an AWS Backup Plan to automatically back up an EC2 instance and replicate the backups to another AWS region, ensuring data durability and disaster recovery readiness across geographical locations.

---

## 🏗️ Architecture Summary

| Component | Detail |
|---|---|
| EC2 Instance | `demo-server` (i-08a65581fb6d7d050) |
| Instance Type | t2.medium |
| Primary Region | Asia Pacific (Mumbai) — `ap-south-1` |
| Source Backup Vault | `primary-vault` |
| Destination Region | Asia Pacific (Singapore) — `ap-southeast-1` |
| Destination Backup Vault | `CR-vault` |
| Backup Plan | `ec2-daily-backup-plan` |
| Backup Rule | `daily-rule` |

---

## 🚀 Steps Performed

### Step 1: EC2 Instance Setup
- Launched an EC2 instance named **demo-server** (`i-08a65581fb6d7d050`) of type **t2.medium** in the **Asia Pacific (Mumbai)** region.
- Verified the instance was in a **Running** state with status checks passed (2/2).
- Instance details recorded for reference:
  - Public IPv4: `15.252.99.240`
  - Private IPv4: `172.31.9.104`
  - VPC ID: `vpc-0fad95f0785304815`
  - Subnet ID: `subnet-031239d2f2c727b12`

![EC2 Instance - demo-server](01-ec2-instance-demo-server.png)

---

### Step 2: Create a Backup Vault (Primary Region)
- Navigated to the **AWS Backup** console in the Mumbai region.
- Created a backup vault named **`primary-vault`**.
- Vault was encrypted using a KMS key (`6a501ad5-178f-4315-a918-696e999aed3e`).
- Vault ARN: `arn:aws:backup:ap-south-1:533003975261:backup-vault:primary-vault`

![Primary Vault - Mumbai](02-primary-vault-mumbai.png)

---

### Step 3: Create a Backup Vault (Destination Region)
- Switched region to **Asia Pacific (Singapore)**.
- Created a second backup vault named **`CR-vault`** to act as the cross-region replication destination.
- Vault ARN: `arn:aws:backup:ap-southeast-1:533003975261:backup-vault:CR-vault`

![CR Vault - Singapore](03-cr-vault-singapore.png)

---

### Step 4: Create a Backup Plan with Cross-Region Copy
- Created a backup plan named **`ec2-daily-backup-plan`**.
- Added a backup rule called **`daily-rule`** with the following configuration:
  - **Frequency:** Hourly (runs at 30 minutes past the hour)
  - **Start within:** 1 hour
  - **Complete within:** 7 days
  - **Total retention period:** 1 week (7 days)
  - **Backup vault (source):** `primary-vault`
- Enabled **Copy to another region** (Backup Copy) within the same rule:
  - **Destination region:** Asia Pacific (Singapore)
  - **Destination backup vault:** `CR-vault`
  - **Retention (destination):** Expire after 1 week
  - **Transition to cold storage:** Not enabled

![Backup Plan - daily-rule with Copy Configuration](04-backup-plan-daily-rule.png)

---

### Step 5: Assign Resources to the Backup Plan
- Assigned the **demo-server** EC2 instance (`instance/i-08a65581fb6d7d050`) to the backup plan as a protected resource.
- Confirmed the resource appeared under **Protected Resources** with the correct **Last backup** timestamp.

![Protected Resources - demo-server](05-protected-resources.png)

---

### Step 6: Trigger and Validate the Backup
- Triggered a backup job for the EC2 instance and monitored it under **Jobs**.
- **Source region validation (Mumbai — primary-vault):**
  - Recovery point `image/ami-02095c95ae283b2f1` created for `demo-server`.
  - Status: **Completed**
  - Resource type: EC2 (Image)
- **Destination region validation (Singapore — CR-vault):**
  - Recovery point `image/ami-0f5f4a4391bb84757` created for `demo-server`.
  - Status: **Completed**
  - Resource type: EC2 (Image)

![CR-vault Recovery Point](06-cr-vault-recovery-point.png)

---


## 📄 Summary Report

### Steps to Configure Cross-Region Backup
1. Launched an EC2 instance (`demo-server`) in the Mumbai region to act as the source resource.
2. Created a source backup vault (`primary-vault`) in Mumbai to store local recovery points.
3. Created a destination backup vault (`CR-vault`) in Singapore to receive replicated backups.
4. Built a backup plan (`ec2-daily-backup-plan`) with a backup rule (`daily-rule`) defining the backup frequency, retention, and lifecycle.
5. Enabled a **copy configuration** within the same rule to automatically replicate every recovery point from `primary-vault` to `CR-vault` in the destination region.
6. Assigned the EC2 instance as a protected resource under the backup plan.
7. Triggered a backup job and validated that recovery points were created successfully in **both** the source and destination vaults.

### Reasons and Benefits of Cross-Region Backup Replication
- **Disaster Recovery Readiness:** Protects against regional outages, natural disasters, or region-wide service disruptions by keeping a copy of data in a geographically separate AWS region.
- **Data Durability:** Reduces the risk of data loss since backups exist independently in two regions.
- **Compliance & Business Continuity:** Many organizations are required (by internal policy or regulation) to maintain backups outside the primary operating region.
- **Faster Recovery:** In the event of a primary region failure, resources can be restored directly from the destination region's vault, minimizing downtime.
- **Automation:** Once configured, the copy process runs automatically as part of the backup plan — no manual intervention needed for ongoing protection.

