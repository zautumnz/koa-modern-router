# koa-modern-router

**DEPRECATED**

I forked koa-router originally because it was sold to an unknown actor. The Koa
org now has their own [official fork](https://github.com/koajs/router), so I
recommend using that instead.

----

Simple and modern router middleware for [Koa](https://github.com/koajs/koa).
Based on [koa-router](https://github.com/ZijianHe/koa-router).

## IMPORTANT

It is not my goal to simply maintain koa-router under a new name. There may be breaking changes in the future. If you just want to keep using koa-router safely, you should `npm i koa-router@7.4.0` and always use `npm ci` and
`save-exact=true` in your `.npmrc`.

* Express-style routing using `app.get`, `app.put`, `app.post`, etc.
* Named URL parameters.
* Named routes with URL generation.
* Responds to `OPTIONS` requests with allowed methods.
* Support for `405 Method Not Allowed` and `501 Not Implemented`.
* Multiple route middleware.
* Multiple routers.
* Nestable routers.
* ES7 async/await support.

{{#module name="koa-modern-router"}}{{>body}}{{/module}}

## Installation

Install using [npm](https://www.npmjs.org/):

```sh
npm i koa-modern-router
```

## API Reference
{{#module name="koa-modern-router"~}}
  {{>body~}}
  {{>member-index~}}
  {{>members~}}
{{/module~}}

## License

[MIT](./LICENSE.md)
