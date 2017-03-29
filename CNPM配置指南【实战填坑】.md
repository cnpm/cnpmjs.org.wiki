[CNPM Github](https://github.com/cnpm/cnpmjs.org)

服务端配置

[安装Mysql](https://dev.mysql.com/doc/refman/5.7/en/linux-installation-yum-repo.html)

```
# 安装cnpm server
$ cd $HOME
$ git clone https://github.com/cnpm/cnpmjs.org.git
$ cd cnpmjs.org.git

# 启动cnpm，第一次启动会创建$HOME/.cnpmjs.org目录
$ npm start
$ npm run stop

# 修改config file
$ sudo vi $HOME/.cnpmjs.org/config.json
{
  "database": {
    "db":"cnpmjs",
    "dialect":"mysql",
    "host": "localhost",
    "port": 3306,
    "username": "root",
    "password": "",//需要重设root密码，mysql默认密码请查看启动日志
    "pool": {
      "maxConnections": 10,
      "minConnections": 0,
      "maxIdleTime": 30000
    }
  },
  "enablePrivate": true,
  "syncModel": "none",
  "bindingHost":"0.0.0.0", //默认监听本地，远程访问需修改
  "admins": {
    "sanzhi": "i@sanzhi.me",
  },
  "scopes": ["@company"], //自定义scope名称
  "registryHost":npm.sanzhi.me", //如果配置了dns解析，需添加这个属性，此处nginx监听80，代理指向7001端口
  "alwaysAuth":false
}

# 重新启动
$ npm start

# cnpm启动后，默认监听7001,7002端口，其中7001为通信端口，负责包的传递，7002为web admin管理界面访问端口，均为http请求，可以用nginx代理。

$ cd $HOME/cnpmjs.org
# 开发启动，带日志
$ npm run dev
# 启动服务
$ npm run start
# 测试服务状态
$ npm run status
# 停止服务
$ npm run stop
```
本地开发环境配置
```
# npm关联scope和registry
$ npm login --registry=http:/npm.sanzhi.me --scope=@ppd --always-auth
# 填写用户名/密码/邮箱

# 修改package.json
{
  "name":"@company/one-base",
  "version": "1.0.0",
}
# 其中name必须为@scope/$module_name

# 发布
$ npm publish

# 本地安装模块
$ npm i @scope/$module_name

# 查看npm配置文件
$ cat $HOME/.npmrc
```

