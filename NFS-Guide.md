**cnpmjs.org** support custom storage, but all the storage need follow the rules:

## Protocols

- **function\* upload(filepath, options)**
  - filepath: upload file path
  - options
      - key: identifie of this file
      - size: file size
- **function\* uploadBuffer(fileBuffer, options)**
  - fileBuffer: upload file content buffer
  - options
      - key: identifie of this file
      - size: file size
- **function\* remove(key)**
  - key: file identifie
- **function\* download(key, savePath, options)**[optional]
  - key: file identifie
  - savePath: download path
  - options
    - timeout
- **function\* createDownloadStream(key, options)**[optional]
  - key: file identifie
  - options
    - timeout
  - return `{ReadStream}`
- **function[\*] url(key)**[optional] `url` method maybe `generator`
  - key: file identifie
 
`upload`, `uploadBuffer`, `download`, `createDownloadStream`, and `remove` need be [yieldables](https://github.com/visionmedia/co#yieldables).

## Support Storage Types

1. Can download the uploaded file through http request. like [qn-cnpm](https://github.com/cnpm/qn-cnpm).

  * `uploadBuffer`: use `options.key` to customize the filename, then callback `{url: 'http://test.com/xxx.tgz'}`.
  * `url`: accept a `key` and respond download url.
  * `remove`: remove file by key

2. Can **not** download by http request. like [sfs-client](https://github.com/cnpm/sfs-client/blob/master/lib/client.js) or [oss-cnpm](https://github.com/cnpm/oss-cnpm/blob/master/index.js).

  * `uploadBuffer`: upload the file, and must callback `{key: 'xxx'}`, so cnpmjs.org can record the key, and use this key to download or remove.
  * `download`: need provide download api to download the file by key.
  * `createDownloadStream`: streaming download file by key
  * `remove`: remove file by key

## Present Storage wrappers

- [fs](https://github.com/cnpm/fs-cnpm): A filesystem storage wrapper
- [sfs](https://github.com/cnpm/sfs-client): A wrapper for a simple distribute file storage system [sfs](https://github.com/cnpm/sfs)
- [qn](https://github.com/cnpm/qn-cnpm): [qiniu](http://www.qiniu.com/) cloud storage service wrapper
- [oss](https://github.com/cnpm/oss-cnpm): [ali oss](http://www.aliyun.com/product/oss/) storage service wrapper
- [upyun](https://github.com/cnpm/upyun-cnpm): [upyun](https://www.upyun.com/index.html) cloud storage service wrapper
- [cos](https://github.com/cnpm/cos-cnpm): [cos](https://cloud.tencent.com/product/cos) Qcloud Cloud Object Storage