In monitor.rb:

```ruby
def mon_synchronize
  # Prevent interrupt on handling interrupts; for example timeout errors
  # it may break locking state.
  Thread.handle_interrupt(EXCEPTION_NEVER){ mon_enter }
  begin
    yield
  ensure
    Thread.handle_interrupt(EXCEPTION_NEVER){ mon_exit }
  end
end
```

In logger.rb:

```ruby
    def write(message)
      begin
        synchronize do
          if @shift_age and @dev.respond_to?(:stat)
            begin
              check_shift_log
            rescue
              warn("log shifting failed. #{$!}")
            end
          end
          begin
            @dev.write(message)
          rescue
            warn("log writing failed. #{$!}")
          end
        end
      rescue Exception => ignored
        warn("log writing failed. #{ignored}")
      end
    end

```

In redis gem:

```ruby
  def synchronize
    mon_synchronize { yield(@client) }
  end
```

In mysql2 gem:

```ruby
    def query(sql, options = {})
      Thread.handle_interrupt(::Mysql2::Util::TIMEOUT_ERROR_CLASS => :never) do
        _query(sql, @query_options.merge(options))
      end
    end
```

```ruby
class StuckWorker
  include Sidekiq::Worker
  sidekiq_options queue: 'misc', retry: 0, backtrace: false

  def perform
    always_timeout { redis_job }
  end

  def always_timeout
    Timeout.timeout(0.1) do
      loop { yield }
    end
  rescue Timeout::Error => e
  end

  def redis_job
    redis = self.class.redis

    10000.times do |n|
      redis.set('a', n)
      redis.get('a')
    end
  end

  MUTEX = Mutex.new

  class << self
    def redis
      MUTEX.synchronize do
        @redis ||= Redis.new
      end
    end
  end
end
```