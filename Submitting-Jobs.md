You can submit yourself a job to check behaviors and check logs

```
aws batch \
  submit-job \
  --job-name sanity-check-test \
  --job-queue SanityCheckQueue \
  --job-definition SanityCheckJob \
  --container-overrides 'environment=[{name=service.mail.to,value=YOUR_EMAIL@worldcubeassociation.org}]'
```

* --job-name: it can be anything, really
* --job-queue: [defined](https://github.com/thewca/db-sanity-check/blob/40f38ebc67d39671939cb1af9f92c7eff6526921/aws/cloudformation.yaml#L30) in the IAC
* --job-definition: Also [defined](https://github.com/thewca/db-sanity-check/blob/40f38ebc67d39671939cb1af9f92c7eff6526921/aws/cloudformation.yaml#L66) in the IAC