All add-ons include a feature to execute your own script when it is starting.

You just need to create a folder named /config/addons_autoscripts/${slug}.sh, slug corresponding to the "slug" value from the addon config.json in my repository. You don't have to search for it manually, as the exact path is described in the addon log when starting.

This will execute only once at startup (for example you can use it to install graphic drivers). If you need repeated runs, you need to use this script to install cron and set a job.

The script will add execution permissions, and convert CRLF to CR by itself so you don't need to.

# Examples

## Example 1 : create cron job to say "hello" every hours on a Ubuntu-based addon
```bash
#!/usr/bin/env bashio
echo "Starting script"
# Installing cron
apt-get update
apt-get install cron -yqq
# Setting cron
echo "echo \"hello\"" > /etc/cron.hourly/hello
chmod 777 /etc/cron.hourly/hello
# Starting cron
service cron start & true
```