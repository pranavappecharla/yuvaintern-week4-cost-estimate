# Cloud Cost Estimate for a Small Online Store (YuvaIntern Week 4)

Week 4 of the YuvaIntern Cloud Computing winter internship: estimate the monthly cost of my [Week 3 cloud design](https://github.com/pranavappecharla/yuvaintern-week3-cloud-setup) with the AWS Pricing Calculator, find ways to lower the bill, and explain the cloud to a small business owner.

- `report/week4_cost_estimate_report.docx`: the full report

## Monthly estimate (US East, on-demand)

| Part | AWS service and settings | Monthly cost |
|---|---|---|
| Web servers | Amazon EC2: 2 x t3.small, 8 GB gp3 disk each | $31.65 |
| Load balancer | Application Load Balancer, light traffic | $18.00 |
| Database | Amazon RDS for MySQL: db.t3.micro, Single-AZ, 20 GB | $14.71 |
| File storage | Amazon S3 Standard: 50 GB | $1.50 |
| Backups | AWS Backup: database (20 GB) and files (50 GB) | $4.40 |
| Data transfer | About 90 GB out a month (first 100 GB free) | $0.00 |
| **Total** | | **About $70 a month** |

## Five ways to reduce the bill

1. **Choose the right size:** t4g.small (ARM) servers cost about 20% less.
2. **Turn off unused servers:** stop test servers and run fewer servers at quiet times.
3. **Use reserved pricing:** a 1-year Savings Plan saves about 30 to 40% on servers and the database.
4. **Move old files to cheaper storage:** S3 lifecycle rules move old invoices and backups to Glacier.
5. **Set a budget and clean up:** an AWS Budget email alert, and deleting old snapshots and unused disks.

With these changes the bill would fall from about $70 to about $50 a month.
