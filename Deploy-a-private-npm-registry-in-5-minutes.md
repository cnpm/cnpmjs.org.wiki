### Install `cnpmjs.org` and `cnpm` from npm

```bash
$ npm install -g --build-from-source cnpmjs.org cnpm sqlite3
```

If you're in China, maybe you should use China mirror

```bash
$ npm install -g --build-from-source \
  --registry=http://registry.npm.taobao.org \
  --disturl=http://npm.taobao.org/mirrors/node