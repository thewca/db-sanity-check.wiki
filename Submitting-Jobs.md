You can submit yourself a job to check behaviors and check logs

```
aws batch \
  submit-job \
  --job-name sanity-check-manual \
  --job-queue sanity-check-cron-job-queue-prod \
  --job-definition sanity-check-job-definition-prod \
  --container-overrides 'environment=[{name=service.mail.to,value=YOUR_EMAIL@worldcubeassociation.org}]'
```

* --job-name: it can be anything, really
* --job-queue: [defined](https://us-west-2.console.aws.amazon.com/batch/home?region=us-west-2#queues) in the IAC
* --job-definition: Also [defined](https://us-west-2.console.aws.amazon.com/batch/home?region=us-west-2#job-definition) in the IAC

The WRT leader also received instructions to submit this jobs, although they differ a bit.

```
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY aws batch \
  submit-job \
  --job-name sanity-check-manual \
  --job-queue arn:aws:batch:us-west-2:{{ACCOUNT_ID}}:job-queue/sanity-check-cron-job-queue-prod \
  --job-definition arn:aws:batch:us-west-2:{{ACCOUNT_ID}}:job-definition/sanity-check-job-definition-prod \
  --region us-west-2
```

The previous security keys is probably useless, as they were taken from [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html).

You can generate a new credentials for the WRT leader by doing it in the IAM console in AWS. Look for WRT.