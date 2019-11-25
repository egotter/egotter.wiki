```ruby
Redis.client.flushdb
Bot.api_client.cache.clear

request = CreatePromptReportRequest.create(user_id: ID)
CreatePromptReportWorker.perform_async(request.id)
```