# CLI usage

Usage:

```
mocker [entry] [options]
```

Available options:

- `-p` / `--port`
  Which port should mocker listen to. Default: `8123`
- `-k` / `--keys`
  The directory to store mocker's self-signed certificates. Default: `keys`
- `-u` / `--upstream`
  Specify upstream for mocker.

  e.g.
  ```
  PAC http://path.to.pac/file.pac
  ```

  Supported proxy types:
  - direct
  - http
  - pac
  - socks

  Default: `direct`

# Configuration

Mockup script exports a routing object:

```javascripts
exports.default = [
  // routing
]
```

Note that it exports the routing object as `exports.default`, so you can use __export default__ syntax in ES2015:

```javascript
export default [
  // routing
]
```

## Routing

Please check out our [Routing documentation](https://github.com/gzzhanghao/mocker/wiki/Routing) for detailed usage of routing feature in mocker.

## Request object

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

Updating properties above will update related values automatically.

Relationship of properties:

```
  https:    //mocker.io : 8123   /foo/bar  ?foo=bar
|----------|------------|------|----------|----------------|
| protocol |  hostname  | port | pathname | search / query |
|----------|-------------------|---------------------------|
| secure   |  host             | path                      |
------------------------------------------------------------
```

In particular, __servername__ is related to __headers.host__. While __href__ is the full URL of the request object.

__Methods__

Request provides following methods:

- setQuery(query: __Object__): __Request__
- unsetQuery(key: __string__): __Request__
- setHeaders(headers: __Object__): __Request__
- unsetHeaders(key: __string__): __Request__
- send(): __Promise&lt;http.IncomingMessage&gt;__
