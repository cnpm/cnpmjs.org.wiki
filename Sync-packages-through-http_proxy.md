## background

> The server is behind firewall.How to sync repo through http_proxy?

## answer

Add `httpProxy` to config.js:

```js
{
  // ...
  httpProxy: 'http://proxy.yourcompany.com:8080',
}
```
