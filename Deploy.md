## Dependencies
* Node
* Mysql
* Redis
* qiniu CDN (or other CDN)

## Deploy With NPM Module [recommend]
* First you need create your own mysql database and tables. [Get all the sqls here](https://github.com/cnpm/cnpmjs.org/blob/master/docs/db.sql).  
* Then you can see a complete example here [custom-cnpm-example](https://github.com/cnpm/custom-cnpm-example).

## Deploy From Source Code [not recommend]
### Get the Code

```bash
# clone from github
$ git clone git://github.com/cnpm/cnpmjs.org.git $HOME/cnpmjs.org
$ cd $HOME/cnpmjs.org

# create mysql tables
$ mysql -u yourname -p
mysql> use cnpmjs;
mysql> source docs/db.sql
```

### Edit Your Own Config File

```
$ vim config/config.js
```

```js
 module.exports = {
    debug: false,
    enableCluster: true, // enable cluster mode
    mysqlServers: [
      {
        host: 'localhost',
        port: 3306,
        user: 'cnpmjs',
        password: 'cnpmjs123',
      }
    ],
    mysqlDatabase: 'cnpmjstest',
    redis: {
      host: 'localhost',
      port: 6379,
    },
    nfs: null, //use your own CND here
    enablePrivate: true, // enable private mode, only admin can publish, other use just can sync package from source npm
    admins: {
      admin: 'admin@cnpmjs.org',
    },
    syncModel: 'exist'// 'none', 'all', 'exist'
  };  
```

### Install Dependencies

```bash
make install
```

### Run

```bash
npm run start

```

### Check

```bash
#open registry and web
# registry
open http://localhost:7001
# web
open http://localhost:7002
```

## Replace qiniu CDN with Your Own CDN System  

See an example with tfs: [tfs-cnpm](https://github.com/cnpm/tfs-cnpm)

Use `tfs-cnpm`:
* First install tfs-cnpm

```
$ cd $HOME/cnpmjs.org
$ cnpm install tfs-cnpm
```
* Then edit the `config/config.js`, add `nfs` options:

```
nfs: require('tfs-cnpm').create()
```
