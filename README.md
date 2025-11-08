This project demonstrates a serverless event-driven architecture built on AWS that automates message processing, notification delivery, and monitoring — all deployed using AWS CloudFormation.

When a message is sent to an Amazon SQS queue, it automatically triggers an AWS Lambda function.
The Lambda function processes the input data (in JSON format) and publishes the extracted information to an Amazon SNS topic, which sends an email notification to the subscribed recipient.
Finally, Amazon CloudWatch monitors the workflow, capturing logs, execution metrics, and alerting if errors exceed the threshold.
