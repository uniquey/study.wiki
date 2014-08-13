 
  $ set -o vi

可以开启以兼容vi的快捷键操作bash命令，此时你可以在终端使用Esc切换到命令模式，在命令模式下，按 h，l 可以左右移动光标，按 j，k 可以切换前一条后一条命令。x可以修改字符，"$， ^"可以返回命令尾部或头部，i 可以返回编辑模式。

Vi/Vim 本身不需要安装，但是如果你更乐衷于视觉效果更好，功能更丰富的GUI版本可以安装GVim:

    $ sudo apt-get install vim-gnome

安装完毕以后，在终端界面中随时键入以下命令就可以开始编辑文件：

    $ vi filename
    $ gvim -f filename (# Ubuntu 12.04 和 gvim 有冲突，需要加 -f 参数，否则启动gvim后有假死现象。https://www.zybuluo.com/ghosert/note/3454)

