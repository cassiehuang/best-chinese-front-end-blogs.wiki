https://www.zhihu.com/question/34892985/answer/60466608
### jquery 提供的核心价值是什么？
* $和css选择器
* 处理浏览器的兼容问题和各种bug
* 链式调用
* 基于jquery生态

***
包括zepto，Underscore,lodash，都可以说是过时了，某种意义来说是可被替代，优势会逐渐瓦解
* 新的dom标准，已经加入许多新方法，覆盖绝大多数使用场景
* 主流浏览器兼容性大大提高，兼容问题变少
** 原生querySelector api
** 老浏览器不支持新的dom方法，解决方案就是polyfill，事实上，现在几乎所有的api都有polyfill/shim实现
* jq的链式调用，es6+ 已经解决这个问题
** （::）bind operator的语言特性已经可以在生产环境使用，同时也宣告了Underscore和loadsh的终结

