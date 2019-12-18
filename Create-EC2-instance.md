```
# Mount EFS
# Update .env
# Update config/puma.rb

sudo rm -rf /var/tmp/aws-mon/*
git pull origin master
RAILS_ENV=production bundle exec rake assets:sync:download
sudo service nginx restart
sudo service puma restart

# Update a dashboard of CloudWatch
# Update .bashrc
```