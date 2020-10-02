<em>This is a temporary page until we are all set with Ansible.</em>


1. In the new server, clone the project

`https://github.com/thewca/db-sanity-check.git`

Actually, everything we need is the `queries.txt` file. You can `git sparse-checkout` it, but it won't hurt to have the full project there.

2. Create a file called `script.sh` in the root with content

```
echo "Get latest version (fetch queries)"
cd db-sanity-check
git pull

java -jar -Dspring.profiles.active=prod\
 -Dservice.mail.send="true"\
 -Dspring.datasource.url="${REPLICA_URL}"\
 -Dspring.datasource.username="${USERNAME}"\
 -Dspring.datasource.password="${PASSWORD}"\
 -DSpring.mail.host="${MAIL_HOST}"\
 -DSpring.mail.authentication="login"\
 -Dspring.mail.username="${MAIL_USERNAME}"\
 -DSpring.mail.password="${MAIL_PASSORD}"\
 -Dservice.mail.to="wrt@worldcubeassociation.org,OTHER_RECEIVERS"\
 -Dservice.mail.from="${NOTIFICATIONS}"\
 db-sanity-check.jar

```
Connection details can be found in our secrets, [you can use knife](https://github.com/thewca/worldcubeassociation.org/wiki/Useful-commands-to-know#secrets) to retrieve notifications@ credentials in prod.

3. Download the latest version

`wget https://github.com/thewca/db-sanity-check/releases/download/v0.2.0/db-sanity-check-${VERSION}.jar`

4. Open cron with `crontab -e`

Append to the end

```
# Sanity check
0 4 1 * * /home/ubuntu/script.sh
``

This will schedule sanity check to run every month, in the first day, at 4am UTC.