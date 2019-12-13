```
# Mount EFS
# Update .env
# Update config/puma.rb

sudo rm -rf /var/tmp/aws-mon/*
bundle exec rake assets:sync:download
sudo service nginx restart
sudo service puma restart

# Update a dashboard of CloudWatch
# Update .bashrc
```