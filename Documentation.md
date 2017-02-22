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

```javascript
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

Routing object contains three kinds of elements:

- A `string` represents a __pattern__ which is used to match specific request.
- A `function` represents a __handler__ which accepts requests that matches patterns above.
- An `array` represents a __sub-router__ which contains sub-rules under current context.

### Pattern

A pattern is generally a malformed url. Mocker will parse the pattern as a url and match requests with these url components with following rules:

- protocol, accepts multiple protocols. e.g. `http:|https:`
- hostname, supports wildcard DNS rules. e.g. `*.*.github.com`
- port, accepts multiple ports. e.g. `80|8081`
- pathname, supports path parameters. e.g. `/:param/::longParam`
- query, supports query matching. e.g. `?exists&strict=equals`

Note that all of these components are optional.

### Handler

A handler is a function that accepts the request object and returns the response object.

```typescript
type Handler = (Request) =>
  void |
  Handler |
  Response |
  Promise<void|Handler|Response>
```

When handler returns another handler, mocker will invoke the returned handler recursively.

When it returns an object, mocker will stop processing the request and treat the object as a Response object.

### Sub-router

For convenience, mocker will flatten mockup rules when it receive it.

e.g.

```javascript
export default [
  '//mocker.io/foo', [
    handler1,
    'bar',
    handler2,
    handler3,
  ],
]
```

The rules above are identical with following rules:

```javascript
export default [
  '//mocker.io/foo', handler1,
  '//mocker.io/foobar', handler2,
  '//mocker.io/foobar', handler3,
]
```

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

Request objects has following methods:

- setQuery(query: __Object__): __Request__
- unsetQuery(key: __string__): __Request__
- setHeaders(headers: __Object__): __Request__
- unsetHeaders(key: __string__): __Request__
- send(): __Promise&lt;http.IncomingMessage&gt;__

## Response object

A response object contains following properties:

- statusCode: __number__
- headers: __Object__
- body: __string|Buffer|Readable__

The __body__ field can be omitted if the response object itself is a __Readable__.