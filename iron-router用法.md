1. $ mrt add iron-router
2. meteor那个项目下面，新建lib文件夹,然后下面建route.coffee
3. 编辑文件route.coffee
用coffeescript语言：
* * `> Router.configure`
* * `>  	layoutTemplate:'layout'`
* * `>  Router.map ->`
* * `>  	@route 'zjlist',`
* * `> 		path:'/'`
* * `>  	@route 'hello',`
* * `> 		path:'/helloclick'`
