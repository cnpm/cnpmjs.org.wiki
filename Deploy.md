## Dependencies
* Node >= 6.11.3
* MySQL >= 5.7.0, include `mysqld` and `mysql` cli
* Simple File Store Service, like [Amazon S3](https://aws.amazon.com/s3/), qiniu, aliyun-oss, tfs, upyun

## Deploy From Source Code [recommend]
### Get the Code

```bash
# clone from github
$ git clone git://github.com/cnpm/cnpmjs.org.git $HOME/cnpmjs.org
$ cd $HOME/cnpmjs.org

# create mysql tables
$ mysql -u yourname -p
mysql> create database cnpmjs
mysql> use cnpmjs;
mysql> source docs/db.sql
```

### Edit Your Own Config File

replace local file system with your preferred storage service. see https://github.com/cnpm/cnpmjs.org/wiki/NFS-Guide

```bash
$ vim config/config.js
```

config database and admin's username

```js
 module.exports = {
    debug: false,
    enableCluster: true, // enable cluster mode
    enablePrivate: true, // enable private mode, only admin can publish, other user just can sync package from source npm
    database: {
	db: 'cnpmjstest',
        host: 'localhost',
        port: 3306,unknown database cnpmjs
        username: 'cnpmjs',
        password: 'cnpmjs123'  
    },
    admins: {
      admin: 'admin@cnpmjs.org',
    },
    syncModel: 'exist'// 'none', 'all', 'exist'
  };  
```

### Install Dependencies

```bash
$  npm install --build-from-source --registry=https://registry.npm.taobao.org --disturl=https://npm.taobao.org/mirrors/node
```

### Run

```bash
$ npm run start
```

### Check

```bash
#open registry and web
# registry
open http://localhost:7001
# web
open http://localhost:7002
```
