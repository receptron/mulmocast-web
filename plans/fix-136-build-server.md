# yarn build:server always fails (#136)

The root script calls a `build` script that the server package does not have. Add one that checks the types, because wrangler bundles the Worker on deploy, and run it in CI.
