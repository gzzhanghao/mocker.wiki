This tutorial will guide you through a small example.

# Installation

Mocker is published under my own npm namespace. Run:

```bash
npm i -g @gzzhanghao/mocker
```

Then mocker is available in your environment:

```bash
mocker
```

# Configuration

Let's begin with a directory with following structure:

```
`
|- lib
   |- index.js
```

Then write your first mockup script in `lib/index.js`:

```javascript
exports.default = [
  '//mocker.io', req => ({
    headers: { 'content-type': 'text/html' },
    body: '<h1>It works!</h1>',
  }),
  '', req => req.send(),
]
```

Then startup your HTTP debugging proxy:

```bash
mocker
```

If everything goes well, it should display something like:

```bash
20160905 12:00:00 HTTP server listening at 8080
20160905 12:00:00 HTTPS server listening at 64000
```

Make sure your browser's requests goes through mocker's HTTP server, which is `http://localhost:8080` in the example above.

Open <a href="http://mocker.io" target="_blank">http://mocker.io</a> with your browser, it should display `It works!`.

# HTTPS support

If you'd like to hijack HTTPS requests, you should add mocker's certificate to browser's __Trusted Root Certification Authorities__ store. In the example above, mocker stores its self-signed root certificate as `keys/cert.pem`.

After trusting mocker's root certificate, you can open <a href="https://mocker.io" target="_blank">https://mocker.io</a> to check if mocker works as expected. If not, feel free to create an issue.
