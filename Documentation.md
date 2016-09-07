# Documentation

## CLI usage

Usage:

```
mocker [options]
```

Available options:

- `-c` / `--config`
  Specify configuration file for mocker. Points to `mocker.config.js` by default.

## Configuration

Configuration file exports a configuration object:

```javascript
module.exports = {
  // configurations
}
```

Available options:

- `port`
  Port for the HTTP proxy server to listen.
- `keyPath`
  Points to the directory where mocker stores its self-signed certificates in.
- `mockupPath`
  Points to the entry of mockup script.
- `upstream`
  Specify upstream for mocker.

  e.g.
  ```
  PAC http://path.to.pac/file.pac
  HTTP https://your.https.proxy:8080
  ```

  Supported proxy types:
  - DIRECT
  - HTTP
  - PAC
  - SOCKS

## Mockup script API

Mockup script exports a routing object:

```javascripts
exports.default = [
  // routing
]
```

Note that the mockup script exports the routing object as `exports.default`, so you can use __export default__ syntax in ES2015:

```javascript
export defualt [
  // routing
]
```

### Routing

Please check out our [Routing documentation](https://github.com/gzzhanghao/mocker/wiki/Routing) for detailed usage of routing feature in mocker.

### Request object

__Properties__

A request object has following properties:

- protocol
- secure
- method
- hostname
- servername
- port
- path
- pathname
- search
- query
- hash
- href
- headers
- auth
- agent
- rejectUnauthorized

Modifying properties above will update related values automatically.

e.g.
```javascript
req.search = '?key=val' // req.query = { key: 'val' }
req.query = { foo: 'bar' } // req.search = '?foo=bar'
```

Relationship of values:

- secure <=> protocol == 'https:'
- host <=> hostname + port
- path <=> pathname + search
- search <=> stringify(query)

In particular, __servername__ is related to __headers.host__. While __href__ is the full URL of the request object.

__Methods__

Request provides following methods:

- setQuery(query: __Object__): __Request__
- unsetQuery(key: __string__): __Request__
- setHeaders(headers: __Object__): __Request__
- unsetHeaders(key: __string__): __Request__
- send(): __Promise&lt;http.IncomingMessage&gt;__

### Response Object

Response object has following properties:

- statusCode
- headers
- body

Response will be sent to client when handlers finished handling a request. The __body__ property accepts a readable stream or anything that is available for the `res.write` method.
