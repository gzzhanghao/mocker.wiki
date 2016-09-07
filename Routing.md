Mockup script exports an array, which configures routing information

```javascript
export defualt [
  // router
]
```

# Basic rules

A router config has three kinds of elements: __filters__, __handlers__ and __packages__.

A __filter__ is generally a malformed URL, it's used to test against with the incoming requests with a set of [matching rules](#matching). Requests that passed the test will get to the handlers behind the filter.

A __handler__ is a function that performs actions to the given requests. It may return a Promise if the action is asynchronous.

A __package__ is an array containing a set of filters, handlers and other packages. We'll introduce package's usages in the [structuring section](#structuring).

e.g.
```javascript
export default [
    'filter1',
        handler1,
        handler2,
    'filter2',
        handler3,
]
```

In the example above, `handler1` and `handler2` will handle requests that passed the `filter1`, while `handler3` will handle requests that passed the `filter2`.

# Matching

Mocker will parse the filters into some components:

`protocol//hostname:port/pathname?query#method`

When there's an incoming request, mocker will try to match the request with the components with following rules:

## Protocol

Match the reuqest's protocol. Filters can specify multiple protocols to match, protocols are separated by a vertical slash.

e.g.
```
http:|https://github.com -> matches both http: and https: requests
```

## Hostname

Match the request's hostname (specified in `request.headers.host`). Supports DNS wildcard syntax.

e.g.
```
//*.github.com -> matches DIRECT sub-domains of github.com
//*.*.github.com -> matches ANY sub-domains of github.com
```

## Port

Match the request's port. Filters can specify multiple ports to match, ports are separated by a vertical slash.

e.g.
```
//hostname:8080|8081 -> matches both 8080 and 8081 port
```

## Pathname

Match the request's pathname. Supports express-like pathname parameters.

e.g.
```
/path:param/::params -> matches pathnames that starts with /path
```

With __one__ leading colon, the parameter will match any characters __excepts__ the slash character. With __two__ leading colon, it will match any characters available.

In the example above, the pattern will be compiled to a regular expression: `/\/path([^\/]+)\/(.+)`.

## Query

Match the request's query. You can either specify a query exists or assign it a specific value.

e.g.
```
?key1&key2=val -> key1 must exists and key2 must be equals to val
```

## Method

Match the request's method. You should specify request's method in URL's hash. Multiple methods are supported, methods are separated by a vertical slash.

e.g.
```
#POST|PUT -> match both POST and PUT requests
```

# Structuring

A package is an array containing a set of filters, elements and other packages. With package, we can easily create and manage a large mockup script project.

e.g.
```javascript
export default [
    '//mocker.io/', [
        (req, res) => res.body = 'It works!',
        'foo', (req, res) => res.body = 'Foo, bar!',
    ],
]
```

The example above is identical with the following example:

```javascript
export default [
    '//mocker.io/', (req, res) => res.body = 'It works!',
    '//mocker.io/foo', (req, res) => res.body = 'Foo, bar!',
]
```

# Pipeline

Sometimes you may like to stop the mockup pipeline for the specific request. If so, return `false` from the handler, mocker will stop the pipeline and response the request immediately.

e.g.
```javascript
export default [
    (req, res) => res.body = 'foo',
    () => false,
    (req, res) => res.body = 'bar',
]
```

In the example above, mocker will stop at the second handler and the response body will be `foo`.