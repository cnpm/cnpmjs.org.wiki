**cnpmjs.org** support custom nfs, but all the nfs need follow the rules:

## APIs
* **function *upload(filePath, options)**: 
* **function *uploadBuffer(fileBuffer, options)**
* **function *remove(key)**
* **function *download(key, savePath, options)**[optional]
* **url(key)**[optional]

`upload`, `uploadBuffer`, `remove` need be [yieldables](https://github.com/visionmedia/co#yieldables).

## Support NFS Types
1. Can custom the file name by key, and download by http request. see [qnfs](https://github.com/cnpm/cnpmjs.org/blob/master/common/qnfs.js).
  * `upload` and `uploadBuffer` use `options.key` to custom the filename, then callback `{url: 'http://test.com/xxx.tgz'}`.
  * `url` use `key` to generate a download url.

2. Random file name, and can **not** download by http request. see [tfs-cnpm](https://github.com/cnpm/tfs-cnpm/blob/master/lib/tfs.js) , [sfs-client](https://github.com/cnpm/sfs-client/blob/master/lib/client.js) or [oss-cnpm](https://github.com/cnpm/oss-cnpm/blob/master/index.js).
  * `upload` and `uploadBuffer` upload the file, and must callback `{key: 'xxx'}`, so cnpmjs.org can record the key, and use this key to download or remove.
  * Must `download` api to download the file by key.

3. Random file name, and can download by http request.
  * `upload` and `uploadBuffer` callback `{url: 'http://test.com/xxx.tgz'}`, so cnpmjs.org can record the url, when user request this module, we will redirect them to this url.
