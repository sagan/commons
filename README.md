# Common files

* `caddy_schema.json` : [Caddy][] v2 json schema file.

## caddy_schema.json

Install [xcaddy][].

```
xcaddy build --with github.com/mholt/caddy-l4 --with github.com/abiosoft/caddy-json-schema
caddy json-schema
```

[Caddy]: https://github.com/caddyserver/caddy
[xcaddy]: https://github.com/caddyserver/xcaddy
