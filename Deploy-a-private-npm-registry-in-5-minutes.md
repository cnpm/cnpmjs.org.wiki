### Requires

- Node.js >= 6.11.3
- Linux or OSX

### Install `cnpmjs.org` and `cnpm` from npm

```bash
$ npm install -g --build-from-source cnpmjs.org cnpm sqlite3
```

If you're in China, maybe you should use China mirror

```bash
$ npm install -g --build-from-source \
  --registry=https://registry.npm.taobao.org \
  --disturl=https://npm.taobao.org/mirrors/node \
  cnpmjs.org cnpm sqlite3
```

### Start `cnpmjs.org` server with configs

- admins: `myname,othername`
- scopes: `my-company-name,other-name`
- default ports: 7001-registry, 7002-web

```bash
$ nohup cnpmjs.org start --admins='myname,othername' \
  --scopes='@my-company-name,@other-name' &
```

### Change `cnpm` default registry to your private registry

```bash
$ cnpm set registry http://localhost:7001
```

### Use `cnpm` to login yourself on your private registry

```bash
$ cnpm login
Username: myname
Password: ***
Email: (this IS public) m@fengmk2.com
```

### Publish your private package now!

Private package should be a [scoped package](https://github.com/npm/npm/issues/5239)

```bash
$ cd /tmp
$ mkdir helloworld && cd helloworld
$ cnpm init
name: (helloworld) @my-company-name/helloworld
version: (1.0.0)

{
  "name": "@my-company-name/helloworld",
  "version": "1.0.0",
  "description": "my first scoped package",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}

$ cnpm publish
+ @my-company-name/helloworld@1.0.0
```

### View your private package

You can visit with bowsers

```bash
$ open http://localhost:7002/@my-company-name/helloworld
```

Or use `cnpm info`

```bash
$ cnpm info
```

### All public packages available directly

You can install all public packages from npmjs.org

```bash
$ cnpm install mocha
```