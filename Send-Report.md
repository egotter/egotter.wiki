```ruby
Redis.client.flushdb
Bot.api_client.cache.clear

request = CreatePeriodicReportRequest.create(user_id: ID)
CreatePeriodicReportWorker.perform_async(request.id)
```

```ruby
request = CreateTestReportRequest.create(user_id: ID)
CreateTestReportWorker.perform_async(request.id, enqueued_at: Time.zone.now)
```