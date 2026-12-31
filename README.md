# AWS Centralized Logging Architecture

A reference design for collecting logs from several AWS accounts in one Log Archive account.

> **Status: design only.** This repository contains an architecture diagram, not deployable code.

## Architecture

![Centralized logging architecture](aws-centralized-logging-architecture.png)

1. Amazon RDS, Amazon EKS and AWS Lambda send logs to Amazon CloudWatch in each application account.
2. CloudWatch subscription filters forward the logs to the Log Archive account.
3. Amazon Data Firehose delivers them to Amazon S3.
4. S3 sends a message to Amazon SQS, so other tools can pick up new logs.
5. AWS KMS encrypts the stored logs.

The icon labelled "Amazon KMS" in the application account represents Amazon EKS.

## Design choices

- **Separate log account:** people working in application accounts can't change the archived logs.
- **S3 for storage:** lifecycle rules can move older logs to cheaper storage.
- **SQS for new-log messages:** monitoring or search tools can be added without changing the pipeline.

## Next steps

- Define the design in Terraform or CloudFormation
- Add cross-account roles and bucket policies
- Set retention periods and lifecycle rules

## Author

Mohammed Bakare, AWS Certified Solutions Architect – Associate  
LinkedIn: https://www.linkedin.com/in/mohammed-bakare-94a655288

If this has been useful, you can support my work through [GitHub Sponsors](https://github.com/sponsors/Deeplomatcode).
