## pros:

* cnpmjs.org can use MySQL, while [Verdaccio](https://verdaccio.org) only use local database
* cnpmjs.org use [nfs](https://github.com/cnpm/cnpmjs.org/wiki/NFS-Guide) protocol and can be easily integrated to storage service like Amazon S3. While the same integration of [Verdaccio](https://verdaccio.org) is complex.
* cnpmjs.org can use your company's own authentication. 
* cnpmjs.org can choose different granularity of sync strategy.
* https://npm.taobao.org is based on cnpmjs.org. It's the biggest npm mirror in China.

## cons: 

* [Verdaccio](https://verdaccio.org) has more wide English community and articles. And it's docs is better structured.




## Conclusion 

cnpmjs.org is more scalable than [Verdaccio](https://verdaccio.org). If you want a serious mirror of npm, just use cnpmjs.org