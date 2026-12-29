# Cloud Cost Estimate for a Small Online Store (YuvaIntern Week 4)

Week 4 of the YuvaIntern Cloud Computing winter internship: estimate the monthly cost of my [Week 3 cloud design](https://github.com/pranavappecharla/yuvaintern-week3-cloud-setup) with the AWS Pricing Calculator, find ways to lower the bill, and explain the cloud to a small business owner.

- `report/week4_cost_estimate_report.docx`: the full report

## Monthly estimate (AWS Pricing Calculator, US East, on-demand)

**Calculator link:** https://calculator.aws/#/estimate?id=30ba96a456e1bf3a13ae2b3437ee969bd81c8c58

![AWS Pricing Calculator estimate](calculator_estimate.png)

| Part | AWS service | Monthly cost |
|---|---|---|
| Web servers | Amazon EC2: 2 x t3.small, 8 GB gp3 disk each | $31.65 |
| Load balancer | Elastic Load Balancing: 1 Application Load Balancer | $17.89 |
| Database | Amazon RDS for MySQL, 20 GB storage | $54.86 |
| File storage | Amazon S3 Standard: 50 GB | $1.15 |
| Backups | AWS Backup | $2.50 |
| **Total** | Upfront cost $0.00 | **$108.05 a month ($1,296.60 a year)** |

## Five ways to reduce the bill

1. **Choose the right size:** the database is the biggest cost; a db.t3.micro is enough for this store and costs about $15.
2. **Turn off unused servers:** stop test servers and run fewer servers at quiet times.
3. **Use reserved pricing:** 1-year reserved pricing saves about 30 to 40% on the database and servers.
4. **Move old files to cheaper storage:** S3 lifecycle rules move old invoices and backups to Glacier.
5. **Set a budget and clean up:** an AWS Budget email alert, and deleting old snapshots and unused disks.

With a smaller database and reserved pricing, the bill would fall from $108.05 to about $55 a month.
