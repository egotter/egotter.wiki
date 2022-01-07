```ruby
Redis.client.flushdb
Bot.api_client.cache.clear

DirectMessageReceiveLog.create(sender_id: UID, recipient_id: User::EGOTTER_UID, automated: false)
DirectMessageSendCounter.clear(UID)

request = CreatePeriodicReportRequest.create(user_id: USER_ID)
CreatePeriodicReportWorker.perform_async(request.id)
```

```ruby
request = CreateTestReportRequest.create(user_id: ID)
CreateTestReportWorker.perform_async(request.id, enqueued_at: Time.zone.now)
```