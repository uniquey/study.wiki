# console
meteor mongo
	进入mongo指令行

# 在js或coffee文件中加mongodb指令
建立mongodb： var People = new Meteor.Colletion(“people”) ， 前面的People是数据库，后面的people是在mongodb中的名字
在js中全部都是全局变量，改成coffeescript时记得要加@改成全局变量
在coffeescript中，设置全局变量要在变量前加@			
