```Ruby
items = []
options = {status: 'active', limit: 100}

1000.times do
  if items.any?
    options[:starting_after] = items.last.id
  end

  if (data = Stripe::Subscription.list(options).data).any?
    items.concat data
  else
    break
  end

  sleep 0.1
  print '.'
end
```