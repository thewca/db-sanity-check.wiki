Sanity Check should email WRT with the analysis. Unless you are developing something related to email sending, there's no need for you to worry about that. Anyways, you can emulate that by sending an email to you.

### Create an App Password

You can create an App Password by following [these instructions](https://support.google.com/accounts/answer/185833). You can choose *Mail* as the app and *Other* as device. You'll need to set `service.mail.send=true` in the [application-local.properties](https://github.com/thewca/db-sanity-check/blob/main/src/main/resources/application-local.properties). _Do not put your credentials in the code_, pass it via command line instead.

* Build the project with `mvn clean package`
* Run it with: `java -jar -Dspring.profiles.active=local -Dspring.mail.password="YOUR_PASSWORD" -Dspring.mail.username="YOUR_EMAIL" -Dservice.mail.from="YOUR_EMAIL" -Dservice.mail.to="YOUR_EMAIL" target/db-sanity-check.jar`