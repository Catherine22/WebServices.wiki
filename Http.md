* 只能由用户端发出请求
* 七种请求方式: POST, GET, HEAD, OPTIONS, DELETE, TRACE, PUT, 真正使用是POST, GET
* GET提交，请求参数将会附加在请求的URL后面作为请求地址的一部分带到服务器端，可以传输的数据大小有限制一般不允许超过1K。
* POST提交，请求参数将会在http请求的实体内容中进行传输，这种方式传输的数据没有大小限制。
* 利用form表单提交数据时，form表明明确的声明要用POST提交，这是请求参数就是POST提交，除此以外所有方式的请求参数都是GET提交。
* 与缓存相关：
```
pragma: no-cache
expires: Fri, 01 Jan 1990 00:00:00 GMT
cache-control: no-cache, no-store, must-revalidate
```
pragma：通知浏览器是否缓存。<br>
expires：以毫秒为单位，代表缓存时间，如果0或-1代表不缓存。<br>
cache-control: no-cache：通知浏览器是否缓存。<br>
由于历史因素有三个字段，每次设置时三者一并修改。<br>

[Http 1.1 Reference](https://www.w3.org/Protocols/rfc2616/rfc2616.html)<br>
[Http 1.1 Reference中文版](https://github.com/Catherine22/WebApplication/tree/master/res/HTTP协议(RFC2616)中文版.pdf)