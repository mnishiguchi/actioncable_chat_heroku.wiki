## ActionCable

- Uses the Rack socket hijacking API to take over control of connections from the application server.
- Manages connections internally in a multithreaded manner.
- Uses Redis as a data store for transient data, syncing content across instances of your application.
- Message go from client to server (not p2p)
- Message can be:
  + data, or
  + Rails-rendered template partial

### Setup

- Can be configured to:
  + run on a stand-alone server, or 
  + run on its own processes within the main application server.
- Can be done with only one server and no resque/sidekiq -> everything is done in sync (threaded)
- connects to `/cable` on Rails server
- If there are more than one server/dyno, use Redis in order to keep all the servers in sync.

```
Server        Server
      \      /
        Redis
```

### Use cases
- Collaboration
- Asynchronous tasks

### Channels
- Mounted on a sub-URI of your main application.
- Stream from certain areas of your application and broadcast to other areas.

### Server-side
- Broadcasts certain content (think new messages or notifications) over the channel, to a subscriber. 

### Client-side
- The subscriber is instantiated with a JavaScript(jQuery) function that appends new content to the DOM.
- `App.cable.channel` is global and can be accessed from anywhere inside JavaScript (jQuery, React, Angular, etc)

### Flow
- By requiring ActionCable, the cable cables to the Rails.
- The browser upgrades the "/cable" to a web sockets connection.
- When a subscription subscribed, a connection connects.

## References
- [RailsConf 2016 - ActionCable for Not-Another-Chat-App-Please](https://youtu.be/IeYGfM32Iqs) by Jesse Wolgamott
- [How to Deploy ActionCable and Rails 5 To Production](https://gorails.com/episodes/deploy-actioncable-and-rails-5) by GoRails
  + [demo app](http://actioncable-gorails.herokuapp.com/)
- [Real-Time Rails: Implementing WebSockets in Rails 5 with Action Cable](https://blog.heroku.com/real_time_rails_implementing_websockets_in_rails_5_with_action_cable) by Heroku
  + [demo app](https://github.com/SophieDeBenedetto/action-cable-example)
