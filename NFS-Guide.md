**cnpmjs.org** support custom storage, but all the storage need follow the rules:

## Protocols

- **function *uploadBuffer(fileBuffer, options)**
  - fileBuffer: upload file content buffer
  - options
      - key: identifie of this file
      - size: file size
- **function *remove(key)**
  - key: file identifie
- **function *download(key, savePath, options)**[optional]
  - key: file identifie
  - savePath: download path
  - options
    - timeout
- **url(key)**[optional]
  - key: file identifie
 
`uploadBuffer`, `download` and `remove` need be [yieldables](https://github.com/visionmedia/co#yieldables).

## Support Storage Types

1. Can download the uploaded file through http request. like [qn-cnpm](https://github.com/cnpm/qn-cnpm).

  * `uploadBuffer`: use `options.key` to customize the filename, then callback `{url: 'http://test.com/xxx.tgz'}`.
  * `url`: accept a `key` and respond download url.
  * `remove`: remove file by key

2. Can **not** download by http request. like [tfs-cnpm](https://github.com/cnpm/tfs-cnpm/blob/master/lib/tfs.js) , [sfs-client](https://github.com/cnpm/sfs-client/blob/master/lib/client.js) or [oss-cnpm](https://github.com/cnpm/oss-cnpm/blob/master/index.js).

  * `uploadBuffer`: upload the file, and must callback `{key: 'xxx'}`, so cnpmjs.org can record the key, and use this key to download or remove.
  * `download`: need provide download api to download the file by key.
  * `remove`: remove file by key

