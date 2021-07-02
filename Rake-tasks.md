### Retweet

```
RAILS_ENV=production bundle exec rake periodic_tweets:retweet TWEET_ID=xxx LIMIT=100
```


### Send a reminder

```
RAILS_ENV=production bundle exec rake shop_orders:send_email FROM="support@egotter.com" TO="xxx"
```


### Add a coupon

```
RAILS_ENV=production bundle exec rake coupons:add_stripe_coupon coupons:send_dm STRIPE_COUPON_ID=xxx SCREEN_NAME=yyy
```

### Add a order


```
RAILS_ENV=production bundle exec rake orders:create PRICE_ID=xxx SCREEN_NAME=yyy EMAIL=zzz MONTHS_COUNT=1
```

