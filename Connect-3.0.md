## For sure

- Remove multipart middleware. Use one of the following parsers or middleware instead:
  - [formidable](https://github.com/felixge/node-formidable)
  - [connect-multiparty](https://github.com/superjoe30/connect-multiparty) or [multiparty](https://github.com/superjoe30/node-multiparty)
  - [connect-busboy](https://github.com/mscdex/connect-busboy) or [busboy](https://github.com/mscdex/busboy)
- Remove limit middleware
- Use [raw-body](https://github.com/stream-utils/raw-body) for json and urlencoded body parsers (built in `limit` middleware and fixes #894)

## Maybe

- Remove staticCache middleware
- Remove node 0.8 support
  - Remove `pause` utility
  - Remove any unnecessary patches in https://github.com/senchalabs/connect/blob/master/lib/patch.js