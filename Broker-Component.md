## Modules

### Serialization 

Stores client information, data nodes values, users, etc.

```
class Data {
  readValue(key, value);
  loadValue(key, value);
  release();
}

readAll(); // figure out what to do with saved data when broker starts
```


### Authorization

See [Authorization](Authorization)

## Packages

### network handler (TCP, HTTP)

raw network api -> binary data

handshake

###  responder API handler

Maintain subscriptions and streams and the queue. Accepts requests from multiple streams.

### responder Model handler

Maintains the node hierachy and attributes and configs

### requester API handler

Maintains a single request 

### requester Model structure

Used for request API parameters and results and as a placeholder to maintain the collection of the API handler.