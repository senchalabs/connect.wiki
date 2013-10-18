## For sure

- Remove multipart middleware. Use one of the following parsers or middleware instead:
  - [formidable](https://github.com/felixge/node-formidable)
  - [connect-multiparty](https://github.com/superjoe30/connect-multiparty) or [multiparty](https://github.com/superjoe30/node-multiparty)
  - [connect-busboy](https://github.com/mscdex/connect-busboy) or [busboy](https://github.com/mscdex/busboy)
- Remove staticCache. Use one of the following alternatives (feel free to add more):
  - [st](https://github.com/isaacs/st)
  - [express-static-cache](https://github.com/expressjs/express-static-cache)
- Remove limit middleware. No longer used by any of the parsers.
- Limit connect to only a handler, not a server. 
  `app().listen()` is only present for convenience and should not be used during production.

## Maybe

- Remove node 0.8 support
  - Remove `pause` utility
  - Remove any unnecessary patches in https://github.com/senchalabs/connect/blob/master/lib/patch.js