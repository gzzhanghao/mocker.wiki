# Mocker

Yet another debugging proxy.

__Key features__

- Hijacking HTTP(s) requests with node.js
- Full-featured routing
- Various upstream type

## Getting started

Install mocker with following command:

```bash
npm i -g @gzzhanghao/mocker
```

Check out mocker's [Getting Started tutorial](https://github.com/gzzhanghao/mocker/wiki/Getting-started) for a quick Getting Started guide.

Or check out our [Documentation](https://github.com/gzzhanghao/mocker/wiki/Documentation.md) for detailed usage.

## Development

Mocker is written in ES2015, so make sure your node.js supports ES0215 features such as generator.

__Setup__

```bash
git clone https://github.com/gzzhanghao/mocker.git
cd mocker && npm i
```

Then you can either build mocker once:

```bash
npm run build
```

or:

```bash
npm run watch
```

to let mocker build incrementally when files changed.

__Tests__

Tests are missing, it'll be great if you can bring it to us. :P
