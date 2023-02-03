## TODO

- Add "cd /var/egotter"
- Remove ruby-2.6.4
- sudo stop amazon-ssm-agent && sudo yum erase amazon-ssm-agent -y

## Script

```
sudo yum update -y
sudo yum clean all

# Install apps

sudo cp /dev/null /var/log/cloud-init-output.log
sudo cp /dev/null /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
sudo rm -rf /var/log/amazon/ssm/*
sudo rm -rf /var/lib/cloud/instances/*
sudo rm -rf /var/tmp/aws-mon/instance-id # Cache of mon-put-instance-data.pl

sudo rm -rf /var/log/nginx/access.log-*
sudo rm -rf /var/log/nginx/error.log-*

sudo service nginx stop
sudo cp /dev/null /var/log/nginx/access.log
sudo cp /dev/null /var/log/nginx/error.log

sudo stop datadog-agent
sudo cp /dev/null /var/log/datadog/agent.log
sudo cp /dev/null /var/log/datadog/errors.log
sudo cp /dev/null /var/log/datadog/process-agent.log
sudo cp /dev/null /var/log/datadog/process-errors.log
sudo cp /dev/null /var/log/datadog/security-errors.log
sudo cp /dev/null /var/log/datadog/trace-agent.log
sudo cp /dev/null /var/log/datadog/trace-errors.log

rm -f log/*
rm -rf tmp/cache
sudo rm -f tmp/pids/*

git pull origin master
# bundle config set path .bundle
# bundle config set without 'test development'
bundle install
bundle clean

rm -rf node_modules
RAILS_ENV=production bundle exec rake assets:precompile assets:upload assets:download

# Update neologd if needed
# Update crontab if needed
# Updata bashrc if needed
# Not needed: -> Cleanup /etc/fstab
```