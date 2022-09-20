## 一.koa简介
  Koa -- 基于 Node.js 平台的下一代 web 开发框架，nodejs 是一个基于 ChromeV8 javascript 引擎的 javascript运行时  目前最新版本为 16.7.0  LTS版本为14.17.5(Recommended For Most Users) 
  Koa 是一个新的 web 框架，由 Express 幕后的原班人马打造， 致力于成为 web 应用和 API 开发领域中的一个更小、更富有表现力、更健壮的基石。 通过利用 async 函数，Koa 帮你丢弃回调函数，并有力地增强错误处理。 Koa 并没有捆绑任何中间件，            而是提供了一套优雅的方法，帮助您快速而愉快地编写服务端应用程序。当前最新版本为2.13

## 二.koa 框架的核心
基于node原生req和res为request和response对象赋能，并基于它们封装成一个context对象。
基于async/await（generator）的中间件洋葱模型机制。
kao文件目录
![image](https://user-images.githubusercontent.com/4131679/191205453-2423ac9e-082d-4833-b630-72f4621c4831.png)
核心代码在lib 目录下
![image](https://user-images.githubusercontent.com/4131679/191205540-a1e97438-e3bf-405f-8a62-08ab7ca2df16.png)
由4个文件组成，application 为入口文件   context 上下文对象  request 请求。response 响应
```
'use strict';
 
/**
 * Prototype.
 */
 
module.exports = {
 
  /**
   * Return request header.
   *
   * @return {Object}
   * @api public
   */
 
  get header() {
    // this.req 指向 node原生的req对象
    return this.req.headers;
  },
 
  /**
   * Set request header.
   *
   * @api public
   */
 
  set header(val) {
    this.req.headers = val;
  },
 
  ......省略很多其他的属性   
};
 
 
 
 
'use strict';
 
/**
 * Prototype.
 */
 
module.exports = {
 
  /**
   * Get response body.
   *
   * @return {Mixed}
   * @api public
   */
 
  get body() {
    return this._body;
  },
 
  /**
   * Set response body.
   *
   * @param {String|Buffer|Object|Stream} val
   * @api public
   */
 
  set body(val) {
    const original = this._body;
    this._body = val;
 
    // no content
    if (null == val) {
      if (!statuses.empty[this.status]) this.status = 204;
      if (val === null) this._explicitNullBody = true;
      this.remove('Content-Type');
      this.remove('Content-Length');
      this.remove('Transfer-Encoding');
      return;
    }
 
    // set the status
    if (!this._explicitStatus) this.status = 200;
 
    // set the content-type only if not yet set
    const setType = !this.has('Content-Type');
 
    // string
    if ('string' === typeof val) {
      if (setType) this.type = /^\s*</.test(val) ? 'html' : 'text';
      this.length = Buffer.byteLength(val);
      return;
    }
 
    // buffer
    if (Buffer.isBuffer(val)) {
      if (setType) this.type = 'bin';
      this.length = val.length;
      return;
    }
 
    // stream
    if (val instanceof Stream) {
      onFinish(this.res, destroy.bind(null, val));
      if (original != val) {
        val.once('error', err => this.ctx.onerror(err));
        // overwriting
        if (null != original) this.remove('Content-Length');
      }
 
      if (setType) this.type = 'bin';
      return;
    }
 
    // json
    this.remove('Content-Length');
    this.type = 'json';
  },
```
context 对象
![image](https://user-images.githubusercontent.com/4131679/191205852-32fcead5-964c-46b5-aab0-adebda23150e.png)
![image](https://user-images.githubusercontent.com/4131679/191205940-2297bb2d-f937-4f20-ad42-2fa091da5ac9.png)
context对象委托模式
```
const proto = module.exports = {
/**
 * Response delegation.
 */
// 委托模式 proto 为context 对象本身
delegate(proto, 'response')
  .method('attachment')
  .method('redirect')
  .method('remove')
  .method('vary')
  .method('has')
  .method('set')
  .method('append')
  .method('flushHeaders')
  .access('status')
  .access('message')
  .access('body')
  .access('length')
  .access('type')
  .access('lastModified')
  .access('etag')
  .getter('headerSent')
  .getter('writable');
 
 
/**
 * Request delegation.
 */
 
delegate(proto, 'request')
  .method('acceptsLanguages')
  .method('acceptsEncodings')
  .method('acceptsCharsets')
  .method('accepts')
  .method('get')
  .method('is')
  .access('querystring')
  .access('idempotent')
  .access('socket')
  .access('search')
  .access('method')
  .access('query')
  .access('path')
  .access('url')
  .access('accept')
  .getter('origin')
  .getter('href')
  .getter('subdomains')
  .getter('protocol')
  .getter('host')
  .getter('hostname')
  .getter('URL')
  .getter('header')
  .getter('headers')
  .getter('secure')
  .getter('stale')
  .getter('fresh')
  .getter('ips')
  .getter('ip');
}
```
主要分析一下 getter  setter access 方法
```
// 调用Delegator的时候 内部已经做了实例化了
// 相当于单例模式
function Delegator(proto, target) {
  if (!(this instanceof Delegator)) return new Delegator(proto, target);
  this.proto = proto;
  this.target = target;
  this.methods = [];
  this.getters = [];
  this.setters = [];
  this.fluents = [];
}
/**
 * Delegate method `name`.
 *
 * @param {String} name
 * @return {Delegator} self
 * @api public
 */
 
 
Delegator.prototype.method = function(name){
  var proto = this.proto;
  var target = this.target;
  this.methods.push(name);
 
  proto[name] = function(){
    return this[target][name].apply(this[target], arguments);
  };
 
  return this;
};
 
/**
 * Delegator accessor `name`.
 *
 * @param {String} name
 * @return {Delegator} self
 * @api public
 */
 
Delegator.prototype.access = function(name){
  return this.getter(name).setter(name);
};
 
/**
 * Delegator getter `name`.
 *
 * @param {String} name
 * @return {Delegator} self
 * @api public
 */
 
Delegator.prototype.getter = function(name){
  var proto = this.proto;
  var target = this.target;
  this.getters.push(name);
 
  proto.__defineGetter__(name, function(){
    return this[target][name];
  });
 
  return this;
};
 
/**
 * Delegator setter `name`.
 *
 * @param {String} name
 * @return {Delegator} self
 * @api public
 */
 
Delegator.prototype.setter = function(name){
  var proto = this.proto;
  var target = this.target;
  this.setters.push(name);
    
  proto.__defineSetter__(name, function(val){
    return this[target][name] = val;
  });
 
  return this;
};
// Object.prototype.__defineSetter__()
//__defineSetter__ 方法可以将一个函数绑定在当前对象的指定属性上，当那个属性被赋值时，你所绑定的函数就会被调用。
 
 
//Object.prototype.__defineGetter__()
// __defineGetter__ 方法可以将一个函数绑定在当前对象的指定属性上，当那个属性的值被读取时，你所绑定的函数就会被调用。
```
## 三.js 流程控制的演变过程
1.回调函数Callbacks
2.异步JavaScript
3.Promise/a+
4.生成器Generators/ yield
5.Async/ await
![image](https://user-images.githubusercontent.com/4131679/191206243-e5c3cfb9-a20d-4ec1-abbb-9cb77b6066a9.png)
```
// 早期的处理
stepOne(function(value){
    stepTwo(function(value){
        stepThree(function(value){
            stepFour(function(value){
                // ... 
            })   
        })
    })
})
 
 
 
 
// promise A+
 
 
const p = new Promise(function(resolve, reject){
     resolve("one")
})
 
const p2 = new Promise(function(resolve, reject){
    resolve("two")
})
 
const p3 = new Promise(function(resolve, reject){
    resolve("three")
})
 
const p4 = new Promise(function(resolve, reject){
    resolve("four")
})
 
p.then(p2).then(p3).then(p4).catch(e=>{
   // error handle
})
 
 
 
 
// generator + yield
 
 
function* gen(){  
    for(let i=0;i<4;i++){
       yield i;
    }
}
 
 
const ge = gen()
console.log(ge.next())
console.log(ge.next())
console.log(ge.next())
console.log(ge.next())
 
 
输出
{ value: 0, done: false }
{ value: 1, done: false }
{ value: 2, done: false }
{ value: 3, done: false }
 
 
// async function + await
async function fn(){
  const value1 = await Promise.resolve("value1");
  console.log(value1);
  const value2 = await Promise.resolve("value2");
  console.log(value2);
  const value3 = await Promise.resolve("value3");
  console.log(value3);
  const value4 = await Promise.resolve("value4");
  console.log(value4);
}
fn()
 
 
// 输出
value1
value2
value3
value4
```

## 四.洋葱模型中间件实现原理

中间件是什么？    
 中间件是介于应用系统和系统软件之间的一类软件，它使用系统软件所提供的基础服务（功能），衔接网络上应用系统的各个部分或不同的应用，能够达到资源共享、功能共享的目的。 在NodeJS中，中间件主要是指封装http请求细节处理的方法。
 Koa 也可以认为是一个中间件框架，可以采用两种不同的方法来实现中间件：
* async function  
* common function 普通函数
以下是使用两种不同方法实现一个日志中间件的示例：

```
app.use(async (ctx, next) => {
  const start = Date.now();
  await next();
  const ms = Date.now() - start;
  console.log(`${ctx.method} ${ctx.url} - ${ms}ms`);
});
 
 
// 中间件通常带有两个参数 (ctx, next), ctx 是一个请求的上下文（context）,
// next 是调用执行下游中间件的函数. 在代码执行完成后通过 then 方法返回一个 Promise.
app.use((ctx, next) => {
  const start = Date.now();
  return next().then(() => {
    const ms = Date.now() - start;
    console.log(`${ctx.method} ${ctx.url} - ${ms}ms`);
  });
});
```

为啥叫洋葱模型呢？先上图

![image](https://user-images.githubusercontent.com/4131679/191206634-c4758292-3735-416d-838a-e3551231e3d8.png)
![image](https://user-images.githubusercontent.com/4131679/191206686-d492a3e9-1d2c-4ab0-ba79-6860127ce933.png)

以下是一个由多个中间件组成的例子

```
const Koa = require('koa');
const app = new Koa();
 
// x-response-time
 
app.use(async function responseTime(ctx, next) {
  const start = new Date();
  await next();
  const ms = new Date() - start;
  ctx.set('X-Response-Time', ms + 'ms');
})
 
// logger
 
app.use(async function logger(ctx, next) {
  const start = new Date();
  await next();
  const ms = new Date() - start;
  console.log(ctx.method, ctx.url, ms);
})
 
// response
 
app.use(async function respond(ctx, next) {
  await next();
  ctx.body = 'Hello World';
})
 
app.listen(3000, function() {
    console.log('server is running listen 8080');
});
```
* 创建一个跟踪响应时间的日期
* 等待下一个中间件的控制
* 创建另一个日期跟踪持续时间
* 等待下一个中间件的控制
* 将响应主体设置为“Hello World”
* 计算持续时间
* 输出日志行
* 计算响应时间
* 设置 X-Response-Time 头字段
* 交给 Koa 处理响应
![image](https://user-images.githubusercontent.com/4131679/191206916-4ba2425d-4b13-4173-90d1-c3d213d5f04b.png)
接下来从源代码的角度分析一下中间件的执行过程及原理

从上面的代码看出首先引入koa模块，并创建koa实例

以下为application的源码
```
'use strict';
 
 
/**
 * Module dependencies.
 */
 
const isGeneratorFunction = require('is-generator-function');
const debug = require('debug')('koa:application');
const onFinished = require('on-finished');
const response = require('./response');
const compose = require('koa-compose');
const context = require('./context');
const request = require('./request');
const statuses = require('statuses');
const Emitter = require('events');
const util = require('util');
const Stream = require('stream');
const http = require('http');
const only = require('only');
const convert = require('koa-convert');
const deprecate = require('depd')('koa');
const { HttpError } = require('http-errors');
 
/**
 * Expose `Application` class.
 * Inherits from `Emitter.prototype`.
 */
 
// 继承自Emitter 说明具有异步处理事件的能力
module.exports = class Application extends Emitter {
  /**
   * Initialize a new `Application`.
   *
   * @api public
   */
 
  /**
    *
    * @param {object} [options] Application options
    * @param {string} [options.env='development'] Environment
    * @param {string[]} [options.keys] Signed cookie keys
    * @param {boolean} [options.proxy] Trust proxy headers
    * @param {number} [options.subdomainOffset] Subdomain offset
    * @param {boolean} [options.proxyIpHeader] proxy ip header, default to X-Forwarded-For
    * @param {boolean} [options.maxIpsCount] max ips read from proxy ip header, default to 0 (means infinity)
    *
    */
 
  constructor(options) {
    super();
    options = options || {};
    this.proxy = options.proxy || false; //当真正的代理头字段将被信任时
    this.subdomainOffset = options.subdomainOffset || 2; //忽略 .subdomains 的 app.subdomainOffset 偏移量，默认为 2
    this.proxyIpHeader = options.proxyIpHeader || 'X-Forwarded-For'; //代理 ip 消息头, 默认为 X-Forwarded-For
    this.maxIpsCount = options.maxIpsCount || 0; //从代理 ip 消息头读取的最大 ips, 默认为 0 (代表无限)
    // 初始化环境变量
    this.env = options.env || process.env.NODE_ENV || 'development';
    if (options.keys) this.keys = options.keys; //签名的 cookie 密钥数组
    // 存放中间件的队列
    this.middleware = [];
    // this.context 继承自 context对象
    this.context = Object.create(context);
    // this.request 继承自 request 对象
    this.request = Object.create(request);
    // this.response 继承自 response 对象
    this.response = Object.create(response);
    // util.inspect.custom support for node 6+
    /* istanbul ignore else */
    if (util.inspect.custom) {
      this[util.inspect.custom] = this.inspect;
    }
  }
 
  /**
   * Shorthand for:
   *
   *    http.createServer(app.callback()).listen(...)
   *
   * @param {Mixed} ...
   * @return {Server}
   * @api public
   */
 
  listen(...args) {
    debug('listen');
    // 创建一个服务器 this.callback 为一个请求处理函数 
    const server = http.createServer(this.callback());
    // 监听端口
    return server.listen(...args);
  }
 
  /**
   * Return JSON representation.
   * We only bother showing settings.
   *
   * @return {Object}
   * @api public
   */
  toJSON() {
    return only(this, [
      'subdomainOffset',
      'proxy',
      'env'
    ]);
  }
 
  /**
   * Inspect implementation.
   *
   * @return {Object}
   * @api public
   */
 
  inspect() {
    return this.toJSON();
  }
 
  /**
   * Use the given middleware `fn`.
   *
   * Old-style middleware will be converted.
   *
   * @param {Function} fn
   * @return {Application} self
   * @api public
   */
 
  use(fn) {
    if (typeof fn !== 'function') throw new TypeError('middleware must be a function!');
    // 判断是不是 generator function
    if (isGeneratorFunction(fn)) {
      deprecate('Support for generators will be removed in v3. ' +
                'See the documentation for examples of how to convert old middleware ' +
                'https://github.com/koajs/koa/blob/master/docs/migration.md');
      // 把generator fn 转换成正常的 fn
      fn = convert(fn);
    }
    debug('use %s', fn._name || fn.name || '-');
    // 加入中间件里面
    this.middleware.push(fn);
    // 返回当前实例
    return this;
  }
 
  /**
   * Return a request handler callback
   * for node's native http server.
   *
   * @return {Function}
   * @api public
   */
 
  callback() {
    // 把多个中间件组合成一个中间件
    const fn = compose(this.middleware);
    // 如果在app上没有监听的话  app上全局监听error事件
    if (!this.listenerCount('error')) this.on('error', this.onerror);
 
    const handleRequest = (req, res) => {
      const ctx = this.createContext(req, res);
      return this.handleRequest(ctx, fn);
    };
 
    return handleRequest;
  }
 
  /**
   * Handle request in callback.
   *
   * @api private
   */
 
  handleRequest(ctx, fnMiddleware) {
    const res = ctx.res;
    res.statusCode = 404;
    const onerror = err => ctx.onerror(err);
    const handleResponse = () => respond(ctx);
    onFinished(res, onerror);
    return fnMiddleware(ctx).then(handleResponse).catch(onerror);
  }
 
  /**
   * Initialize a new context.
   *
   * @api private
   */
  // 初始化一个上下文
  createContext(req, res) {
    const context = Object.create(this.context);
    const request = context.request = Object.create(this.request);
    const response = context.response = Object.create(this.response);
    context.app = request.app = response.app = this;
    context.req = request.req = response.req = req;
    context.res = request.res = response.res = res;
    request.ctx = response.ctx = context;
    request.response = response;
    response.request = request;
    context.originalUrl = request.originalUrl = req.url;
    context.state = {};
    return context;
  }
 
  /**
   * Default error handler.
   *
   * @param {Error} err
   * @api private
   */
  // 错误处理函数
  onerror(err) {
    // When dealing with cross-globals a normal `instanceof` check doesn't work properly.
    // See https://github.com/koajs/koa/issues/1466
    // We can probably remove it once jest fixes https://github.com/facebook/jest/issues/2549.
    const isNativeError =
      Object.prototype.toString.call(err) === '[object Error]' ||
      err instanceof Error;
    if (!isNativeError) throw new TypeError(util.format('non-error thrown: %j', err));
 
    if (404 === err.status || err.expose) return;
    if (this.silent) return;
 
    const msg = err.stack || err.toString();
    console.error(`\n${msg.replace(/^/gm, '  ')}\n`);
  }
 
  /**
   * Help TS users comply to CommonJS, ESM, bundler mismatch.
   * @see https://github.com/koajs/koa/issues/1513
   */
 
  static get default() {
    return Application;
  }
};
 
/**
 * Response helper.
 */
 
function respond(ctx) {
  // allow bypassing koa
  if (false === ctx.respond) return;
 
  if (!ctx.writable) return;
 
  const res = ctx.res;
  let body = ctx.body;
  const code = ctx.status;
 
  // ignore body
  if (statuses.empty[code]) {
    // strip headers
    ctx.body = null;
    return res.end();
  }
 
  if ('HEAD' === ctx.method) {
    if (!res.headersSent && !ctx.response.has('Content-Length')) {
      const { length } = ctx.response;
      if (Number.isInteger(length)) ctx.length = length;
    }
    return res.end();
  }
 
  // status body
  if (null == body) {
    if (ctx.response._explicitNullBody) {
      ctx.response.remove('Content-Type');
      ctx.response.remove('Transfer-Encoding');
      return res.end();
    }
    if (ctx.req.httpVersionMajor >= 2) {
      body = String(code);
    } else {
      body = ctx.message || String(code);
    }
    if (!res.headersSent) {
      ctx.type = 'text';
      ctx.length = Buffer.byteLength(body);
    }
    return res.end(body);
  }
 
  // responses
  if (Buffer.isBuffer(body)) return res.end(body);
  if ('string' === typeof body) return res.end(body);
  if (body instanceof Stream) return body.pipe(res);
 
  // body: json
  body = JSON.stringify(body);
  if (!res.headersSent) {
    ctx.length = Buffer.byteLength(body);
  }
  res.end(body);
}
 
/**
 * Make HttpError available to consumers of the library so that consumers don't
 * have a direct dependency upon `http-errors`
 */
 
module.exports.HttpError = HttpError;
```
先创建一个koa实例，然后在服务器启动前 app.use 先把中间件加入到 this.middlewave队列中， 然后把定一个handleRequest 对象传入到 http.createServer中，并监听端口 启动服务。之后就是 请求进来经过handlerRequest 处理 最后在 respond 结束
先分析一下callback 中的代码 
```
/**
   * Return a request handler callback
   * for node's native http server.
   *
   * @return {Function}
   * @api public
   */
  const compose = require('koa-compose');
 
  callback() {
    // 把多个中间件组合成一个中间件 compose 为
    const fn = compose(this.middleware);
 
    if (!this.listenerCount('error')) this.on('error', this.onerror);
     
    const handleRequest = (req, res) => {
      // 根据node 原生的 req, res 创建一个
      const ctx = this.createContext(req, res);
      return this.handleRequest(ctx, fn);
    };
 
    return handleRequest;
  } 
 
 
 
 
'use strict'
 
 
/**
 * Expose compositor.
 */
 
module.exports = compose
 
/**
 * Compose `middleware` returning
 * a fully valid middleware comprised
 * of all those which are passed.
 *
 * @param {Array} middleware
 * @return {Function}
 * @api public
 */
 
function compose (middleware) {
  if (!Array.isArray(middleware)) throw new TypeError('Middleware stack must be an array!')
  for (const fn of middleware) {
    if (typeof fn !== 'function') throw new TypeError('Middleware must be composed of functions!')
  }
 
  /**
   * @param {Object} context
   * @return {Promise}
   * @api public
   */
 
  return function (context, next) {
    // last called middleware #
    let index = -1
    return dispatch(0)
    function dispatch (i) {
      // 如果在一个中间件中多次调用 next方法 则会抛错
      if (i <= index) return Promise.reject(new Error('next() called multiple times'))
      index = i
      // 取出中间件
      let fn = middleware[i]
      // 如果中间件执行完的话 把next 赋值给 fn
      if (i === middleware.length) fn = next
      // 直接返回promise
      if (!fn) return Promise.resolve()
      try {
        // 在 async function 中 本身就返回 promise 之所以用Promise.resolve 包一层的话 主要是为了兼容普通中间件函数
        // dispath 其实就是next 函数 绑定了下一个中间件  await next()的时候 其实就是在执行下一个中间件
        // 这样中间件就自动执行了起来
        return Promise.resolve(fn(context, dispatch.bind(null, i + 1)));
      } catch (err) {
        return Promise.reject(err)
      }
    }
  }
}
```

请求进来以后 执行

```
const handleRequest = (req, res) => {
   // 根据node 原生的 req, res 创建一个 ctx 对象
   const ctx = this.createContext(req, res);
    
   return this.handleRequest(ctx, fn);
};
 
 
  /**
   * Initialize a new context.
   *
   * @api private
   */
  createContext(req, res) {
    const context = Object.create(this.context);
    const request = context.request = Object.create(this.request);
    const response = context.response = Object.create(this.response);
    context.app = request.app = response.app = this;
    context.req = request.req = response.req = req;
    context.res = request.res = response.res = res;
    request.ctx = response.ctx = context;
    request.response = response;
    response.request = request;
    context.originalUrl = request.originalUrl = req.url;
    context.state = {};
    return context;
  }
 
 
  /**
   * Handle request in callback.
   *
   * @api private
   */
   
  handleRequest(ctx, fnMiddleware) {
    const res = ctx.res;
    res.statusCode = 404;
    // 错误用ctx.onerror 处理
    const onerror = err => ctx.onerror(err);
    // 响应用 respond 函数处理
    const handleResponse = () => respond(ctx);
    onFinished(res, onerror);
    // 开始触发中间件的执行 返回一个promise 如果有错误的话 就被catch捕获 执行onerror 请求执行完以后 执行 handleResponse响应
    return fnMiddleware(ctx).then(handleResponse).catch(onerror);
  }
```
## 四.co的实现原理 如何将generator 函数转化为async 函数的
generator和async 唯一的区别就是async会自动执行，而generator每次都要调用next函数。

```
/**
   * Use the given middleware `fn`.
   *
   * Old-style middleware will be converted.
   *
   * @param {Function} fn
   * @return {Application} self
   * @api public
   */
  const convert = require('koa-convert');
  use(fn) {
    if (isGeneratorFunction(fn)) {
      deprecate('Support for generators will be removed in v3. ' +
                'See the documentation for examples of how to convert old middleware ' +
                'https://github.com/koajs/koa/blob/master/docs/migration.md');
      // 把generator fn 转换成正常的 fn
      fn = convert(fn);
    }
  }
   
const co = require('co')
 
 
// 转换函数 
function convert (mw) {
  // 如果中间件不是函数的话 抛错
  if (typeof mw !== 'function') {
    throw new TypeError('middleware must be a function')
  }
  // 如果不是genarator 函数的话 直接返回
  if (mw.constructor.name !== 'GeneratorFunction') {
    // assume it's Promise-based middleware
    return mw
  }
  // 转换完的函数
  const converted = function (ctx, next) {
     // 关键代码
     return co.call(ctx, mw.call(ctx, createGenerator(next)))
  }
  converted._name = mw._name || mw.name
  return converted
}
 
function * createGenerator (next) {
  return yield next()
}
 
 
 
 
/**
 * Execute the generator function or a generator
 * and return a promise.
 *
 * @param {Function} fn
 * @return {Promise}
 * @api public
 */
 
 
function co(gen) {
  var ctx = this;
  var args = slice.call(arguments, 1)
 
  // we wrap everything in a promise to avoid promise chaining,
  // which leads to memory leak errors.
  // see https://github.com/tj/co/issues/180
  // 返回一个promise 对象
  return new Promise(function(resolve, reject) {
    if (typeof gen === 'function') gen = gen.apply(ctx, args);
    if (!gen || typeof gen.next !== 'function') return resolve(gen);
 
    onFulfilled();
 
    /**
     * @param {Mixed} res
     * @return {Promise}
     * @api private
     */
     
    function onFulfilled(res) {
      var ret;
      try {
        // 执行 生成器函数
        // {vlue:promise, done:false}
        ret = gen.next(res);
      } catch (e) {
        return reject(e);
      }
      // 传入next
      next(ret);
    }
 
    /**
     * @param {Error} err
     * @return {Promise}
     * @api private
     */
 
    function onRejected(err) {
      var ret;
      try {
        ret = gen.throw(err);
      } catch (e) {
        return reject(e);
      }
      next(ret);
    }
 
    /**
     * Get the next value in the generator,
     * return a promise.
     *
     * @param {Object} ret
     * @return {Promise}
     * @api private
     */
      
    function next(ret) {
      // 如果迭代器执行完以后 则返回promise 并把当前的值返回
      if (ret.done) return resolve(ret.value);
      // 无论ret.value 是什么 全部转化成promise
      var value = toPromise.call(ctx, ret.value);
      // 自动执行后面的代码
      if (value && isPromise(value)) return value.then(onFulfilled, onRejected);
      return onRejected(new TypeError('You may only yield a function, promise, generator, array, or object, '
        + 'but the following object was passed: "' + String(ret.value) + '"'));
    }
  });
}
 
/**
 * Convert a `yield`ed value into a promise.
 *
 * @param {Mixed} obj
 * @return {Promise}
 * @api private
 */
 
 
function toPromise(obj) {
  if (!obj) return obj;
  if (isPromise(obj)) return obj;
  if (isGeneratorFunction(obj) || isGenerator(obj)) return co.call(this, obj);
  if ('function' == typeof obj) return thunkToPromise.call(this, obj);
  if (Array.isArray(obj)) return arrayToPromise.call(this, obj);
  if (isObject(obj)) return objectToPromise.call(this, obj);
  return obj;
}
```

把一个generator封装在一个Promise对象中，然后再这个Promise对象中再次把它的gen.next()也封装出Promise对象，相当于这个子Promise对象完成的时候也重复调用gen.next()。
当所有迭代完成时，把父Promise对象resolve掉。这就成了一个类async函数了。
来一个例子

```
function* gen(){
   const first =   yield Promise.resolve("first call")
   console.log('first', first);
 
   const second =   yield Promise.resolve("second call")
   console.log('second', second);
 
   const third =   yield Promise.resolve("third call")
   console.log('third', third);
 
   const fourth =   yield Promise.resolve("fourth call")
   console.log('fourth', fourth);
}
 
 
// 目的是让 generator 自动执行next  这样就跟 async 类似
function co(gen){
    return new Promise((resolve, reject)=>{
        gen = gen();
        onFulFilled();
        function onFulFilled(res){
            const ret = gen.next(res)
            next(ret)
        }
        function next(ret){
            const promise = ret.value;
            promise && promise.then(onFulFilled)
        }
    })
}
 
co(gen)
 
 
// 按顺序输出
first first call
second second call
third third call
fourth fourth call
```
## 五.异步函数统一错误
```
callback() {
    // 合并多个中间件
    const fn = compose(this.middleware);
    // 在app上监听error 事件
    if (!this.listenerCount('error')) this.on('error', this.onerror);
 
    const handleRequest = (req, res) => {
      const ctx = this.createContext(req, res);
      return this.handleRequest(ctx, fn);
    };
 
    return handleRequest;
}
 
 
handleRequest(ctx, fnMiddleware) {
    const res = ctx.res;
    res.statusCode = 404;
    // 中间件异步函数有错误的话 执行ctx.error
    const onerror = err => ctx.onerror(err);
    const handleResponse = () => respond(ctx);
    onFinished(res, onerror);
    return fnMiddleware(ctx).then(handleResponse).catch(onerror);
}
 
 
ctx.onerror
/**
   * Default error handling.
   *
   * @param {Error} err
   * @api private
   */
 
 
  onerror(err) {
    // delegate
    // 最终也触发到app上的error 事件
    this.app.emit('error', err, this);
  },
 
  get cookies() {
    if (!this[COOKIES]) {
      this[COOKIES] = new Cookies(this.req, this.res, {
        keys: this.app.keys,
        secure: this.request.secure
      });
    }
    return this[COOKIES];
  },
 
  set cookies(_cookies) {
    this[COOKIES] = _cookies;
  }
};

```

## 六.调试

基于 vscode 调试
在项目的根目录下创建.vscode 文件夹 里面 创建 launch.json 文件
```
{
    "version": "0.2.0",
    "configurations": [
      {
        "type": "node",
        "request": "launch",
        "name": "启动程序",
        "skipFiles": ["<node_internals>/**"],
        "program": "${workspaceFolder}\\src\\app.js",
         "serverReadyAction":{
            "pattern": "listening on port ([0-9]+)",
            "uriFormat": "[http://localhost:%s"](http://localhost:%s/),
             "action": "openExternally"
         }
      }
    ]
  }
```
然后点击 按钮开始debug调试
参考:https://code.visualstudio.com/docs/editor/debugging

## 七.koa vs Express
![image](https://user-images.githubusercontent.com/4131679/191207974-aa21de2d-0f1c-48e8-8dcc-7aaf58565235.png)







