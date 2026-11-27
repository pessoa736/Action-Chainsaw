# Action-Chainsaw

> **Status: in development (early stage).** Nothing here is usable yet: the API, structure and dependencies are still changing.

A web framework for Lua, where pages and components are written with JSX-like markup and served by an existing web server instead of a hand-made one.

## Building blocks

- **[DSLX](https://github.com/pessoa736/DLuaXML)**: my JSX-like syntax for Lua, used to write pages and components in `.dslx` files.
- **[Pegasus](https://github.com/EvandroLG/pegasus.lua)**: the HTTP server.
- **[HFDSLX](https://github.com/pessoa736/HFDSLX)**: planned as the HTML tag layer, kept as a separate library so the framework stays modular.

It takes the place of my earlier attempts, [PudimWeb](https://github.com/pessoa736/PudimWeb) and [Pudim Server](https://github.com/pessoa736/PudimServerAPIs).

## What exists so far

- `src/`: first pieces of the framework (page registration, server config, a placeholder HTML tag module);
- `app-test/`: a "hello world" app (`App.dslx`) used to try things out while the base is being built.

Requires Lua 5.5.
