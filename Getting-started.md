This tutorial will guide you through a small example.

# Installation

Mocker is published under my own npm namespace. Run:

```bash
npm i -g @gzzhanghao/mocker
```

Then mocker is available in your environment:

```bash
mocker -h
```

# Configuration

Let's begin with an empty directory.

Create a `mocker.config.js` file with following content:

```javascript
module.exports = {
  port: 8080,
  keyPath: 'keys',
  mockupPath: 'src',
}
```

Check out the [documentation](https://github.com/gzzhanghao/mocker/wiki/Documentation#configuration) for other available options.

# Mocking

Create the `src` directory, along with a file named `index.js` inside. Put the following content into `index.js`:

```javascript
exports.default = [
  '//mocker.io', (req, res) => {
    res.headers['content-type'] = 'text/html'
    res.body = '<h1>It works!</h1>'
    return false
  },
  '', (req, res) => req.send().then(remoteRes => {
    res.statusCode = remoteRes.statusCode
    res.headers = remoteRes.headers
    res.body = remoteRes
    return false
  }),
]
```

Then you can run mocker to start the proxy server:

```bash
mocker
```

If everything goes well, it should display something like:

```bash
20160905 12:00:00 HTTP server listening at 8080
20160905 12:00:00 HTTPS server listening at 64000
```

# Hacking

Make sure your browser's requests goes through mocker's HTTP proxy server, which is `http://localhost:8080` in the example above.

Open http://mocker.io in your browser, it should display `It works!`.

If you'd like to hijack HTTPS requests, you should add mocker's certificate to browser's __Trusted Root Certification Authorities__ store. In the example above, mocker stores its self-signed root certificate as `keys/cert.pem`.

After trusting mocker's root certificate, you can open https://mocker.io to check if mocker works as expected. If not, feel free to create an issue.

# Mocker utils

Mocker utils provides us a set of useful tools in mockup scripts. The example above is identical with the following example:

```javascript
import { html, pass } from '@gzzhanghao/mocker-utils'

export default [
  '//mocker.io', html('<h1>It works!</h1>'),
  '', pass,
]
```

For detailed usage of mocker-utils, check out it's documentation [here](https://github.com/gzzhanghao/mocker-utils).