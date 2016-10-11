# 较全的中文版git guide
http://jlord.us/git-it/index-zhtw.html


# git  从电脑传到网络
### 第一次操作：
在github网上，点+ new repository
输入名字，确认
然后在terminal输入
`git init `
`git add --all`
`git checkout -b <房间名字> `  新建一个房间
`git commit -am '[commit information]'`（commit information是自己输入的任意的提示留言）
git remote add origin https://github.com/uniquey/test.get
(test是新建的repository的那个文件名)
git push -u origin master

### 以后操作：
add
commit
上传在这后面push

# 另外：
转换房间：git checkout 房间名字

# 从git上面拉下来：
首先在git那个项目那里按fork
然后terminal在想要建这个文件夹的目录上面打上：`git clone 网址`