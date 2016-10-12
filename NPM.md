##查看你的npm已存列表  
`npm ls`

#创建账号后可以自建package  
npm adduser  

#自建package步骤：  
##1、建立package  
`npm init --scope=<username>`  
按照步骤一步一步写下去，其中，name要填package的名字  
##2、保存package（第二步？）  
`npm install <pkg> --save`  
此时建立了package.json  
package.json中
`"scripts": {`
    `"test": "node test.js"`
  `},`  
是运行内容  
  
再输入npm init可以编辑package.json的内容
  
##建立module  
`npm install <modulename>`  
如出错可用 
`npm install <modulename> --save`  

#发布package步骤： 
1、改版本  
2、npm publish  
