# html中
1. `{{> loginButtons}} （大于号后有空格）【需要在terminal中下达指令“meteor add account-password  account-ui”后才有登录框功效】 `
`{{#if currentUser}}……{{/if}} 如果是目前客户，就显示……中的内容`
2.*  `html中{{>XX}}，连接<template name=“XX”>，而{{YY}}连接到js文件中`
  * `{{#each ZZ}}……{{/each}}，表示一个一个计算ZZ数组`
3. `js特殊用语在html中都有{{#XX}}……{{/XX}}的格式，故此处为{{#if ZZ}}，ZZ为js中反馈出来的定义过的作用的词语，意思为如果反馈了ZZ，就执行下面的，然后中间插入单个{{esle}}，这个后面跟的就是否则就执行什么`

# js文件
1.  `if （xx） {yy}；，xx是条件（true），yy是作用，每个作用之间用分号隔开`
2.` function (e,t) {if (e.XXXX) {YYY}}，if 跟 function 的格式差不多`

# function
1.` function （--参数，可不填） {--作用}`
2. `return XX，意思是反馈什么， “return !!” 表示反馈为真，“return !!this.name.match(/^c.*o$/)”,意思是如果这个name符合c什么什么o的话，就反馈为真`
3. `new Date  现在时间`
4. `Template.whichone.events({'XXX': function (e,t) {}});`
	`注意，whichone填的是Teamplate的name，然后event后面的内容用（{}）围起来，里面的内容首先是‘XXX’，这个XXX是发生的事件名称，如果发生了这个事件，就会出现后面的作用`
5. `var 设置一个变量， var input = t.find (“input”);  此处，t为function里面的t，设置变量input，这个变量就是在“input”里面找到的内容`
6. `find也是个function，在template中find出来的是该项，在mongodb中find出来的是cursor，如果要具体的document，要加 .fetch()  , fetch也是function`
7. `Session，短期数据库，有几个作用，get、set、……；Sesstion.set(“list”,[”one”,”two”]),在短期数据库中设置list这个词条，内容是one、two；但这个短期数据库是短期的，刷新后就没有了`
8. `window，中期数据库，浏览器关闭前都记住，window.XX = what`
9. `reverse（），这是个function，例：Session.set(“list”,list.reverse())；这里后面的没有双引号的list是前面有设置过的变量`
10. `events，function之一，表示发生的事件events（{'event的name+css的id': function (e,t){}}）；斜体的就是这个event的流程、程序、作用`
11.* ` rendered 加载: 对function的定义`
			`Template.item.rendered 加载后运作； `
            `Template.item.rendered = function(){}; 注意，render后面的function不认参数`
  `* created 做,创造 ：对function 的定义`
			`Template.item.created 做后运作 ； `
 `* destroyed  消除 ：对function的定义`
			`Template.item.dstroyed = function(){console.log(“destroyed”,this.date)}  `
12. `consle.log(“renderde”,this.data); 在consle中显示参数，参数是小括号里面的数`