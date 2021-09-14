Welcome to the captain-hook wiki!

As a developer, 
I want to be able my Twitter timeline
To be consumed in real-time by a webhook
That has passed hourly CRC security check
To be available from an SQS

Base webhook code on
https://medium.com/@nragusa/getting-started-with-the-twitter-account-activity-api-beta-395e9498af81
https://github.com/twitterdev/account-activity-dashboard

Possible to use python in AWS Lambda for webhook

If lambda is used, need to ping from cloudwatch to keep warm for CRC

To make work you need an Amazon API Gateway such as https://eu-west-1.console.aws.amazon.com/apigateway/home?region=eu-west-1#/apis/v37ycnbe61/resources/4per8xany3

First, do the code (python) for the infrastructure:

As a developer, I would like to deploy 
A lambda, an API Gateway, EventBridge, SQS and SNS
For Int, Test and Live environment
So need source controlled json cloudformation
And python to generate
And a script to deploy to AWS account



This can trigger a Lambda such as https://eu-west-1.console.aws.amazon.com/lambda/home?region=eu-west-1#/functions/twitterAccountActivity?tab=configure

Can keep Lambda warm by triggering using cloudwatch https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#rules:name=twitterActivity


