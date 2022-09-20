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

