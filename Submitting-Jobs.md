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
