## ActionCable

- Message go from client to server (not p2p)
- Message can be:
  + data, or
  + Rails-rendered template partial
- Can be done with only one server and no resque/sidekiq -> everything is done in sync (threaded)
- connects to '/cable' on Rails server
- If there are more than one server/dyno, use Redis in order to keep all the servers in sync.

```
Server        Server
      \      /
        Redis
```

### Use cases
- Collaboration
- Asynchronous tasks

### ActionCable terms
- Cable
  + connection from client to rails
- Channel
  + rooms
- Broadcast
  + broadcasting from rails to clients
- Subscription
  + a JavaScript listener

### Flow
- By requiring ActionCable, the cable cables to the Rails.
- The browser upgrades the "/cable" to a web sockets connection.
- When a subscription subscribed, a connection connects.

### `App.cable.channel`
- global
- can be accessed from anywhere inside JavaScript (jQuery, React, Angular, etc)
- create subscription

## References
- [RailsConf 2016 - ActionCable for Not-Another-Chat-App-Please](https://youtu.be/IeYGfM32Iqs) by Jesse Wolgamott

