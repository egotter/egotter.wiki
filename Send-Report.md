```ruby
Redis.client.flushdb
Bot.api_client.cache.clear

request = CreatePromptReportRequest.create(user_id: ID)
CreatePromptReportWorker.perform_async(request.id)
```

```ruby
request = CreateTestReportRequest.create(user_id: ID)
CreateTestReportWorker.perform_async(request.id, enqueued_at: Time.zone.now)
```