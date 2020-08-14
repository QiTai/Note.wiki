# Use Awk to compare how many ids are co-existed in two files?
`awk -F"\t" 'NR==FNR{map[$1]=1} NR>FNR{if(map[$1]==1) print $0}' 31602_stat 31602_subscirbe  | wc -l`
+ condition NR==FNR is only true for the first file, as FNR resets back to 1 for the first line of each file but NR keeps on increasing

# [The Top Linux Command](https://www.commandlinefu.com/commands/browse/sort-by-votes)

# vim plugin for scala
+ download [Vundle](https://github.com/VundleVim/Vundle.vim) to manage vim plugin
+ download [vim-scala](https://github.com/QiTai/vim-scala) to get scala plugin, put vim-scala in ~/.vim/bundle/
+ done, enjoy the colored scala script!!!

# Linux Default Parameter
> ${parameter:-word}
   If parameter is unset or null, the expansion of word is substituted. 
   Otherwise, the value of parameter is substituted.

# Linux Find
+ [linux find command](https://www.tecmint.com/35-practical-examples-of-linux-find-command/)

# shawdowsocks
+ [install shawdscoks](https://www.linuxbabe.com/linux-server/setup-your-own-shadowsocks-server-on-debian-ubuntu-centos)
+ [mac start service](http://gnailuy.com/mac/2015/05/19/launchd-configuration-for-shadowsocks/)

# PS
+ ps -aux | awk '{print $2, $11}' | grep "xxx"  #a:显示所有程序 u:以用户为主的格式来显示 x:显示所有程序，不以终端机来区分

# Vim
## Vim Moving Split Screen
+ Crtl + w + L, refer to [FYI](https://coolshell.cn/articles/1679.html)
+ Vim死机：问题在于Ctrl+s 在vim下作用为锁定屏幕，解锁按 Ctrl+q 就可以了

# Moving Cursor on the command line
+ Ctrl + A : 移到command最左端
+ Ctrl + E : 移到command最右端
+ Ctrl + D : 往右端一个个删除
+ Ctrl + H : 往左端一个个删除
+ Ctrl + F : 往右走一个字符
+ Ctrl + B : 往左走一个字符
+ Ctrl + K : 删除剩余所有command

# search history command
+ Ctrl + R

# Vim及screen中文乱码
+ refer to [linux下vim中文乱码的解决方法](https://www.cnblogs.com/joeyupdo/archive/2013/03/03/2941737.html)
+ 在.vimrc中添加：
```linux
set fileencodings=utf-8,ucs-bom,gb18030,gbk,gb2312,cp936
set termencoding=utf-8
set encoding=utf-8
```
+ 用screen要不乱码要添加如下命令到.screenrc
```linux
# Define Encoding
defencoding UTF-8
encoding UTF-8 UTF-8
```

# IPython及Linux Shell快捷键
+ refer to 《利用Python进行数据分析》56页

# extract file from .rar while keeping the original structure
+ unrar x file.rar /path/to/extract

# check resources usage
+ pidstat -r -p pid x: show resource usage of pid process per x second

# screen like tmux
+ screen -s xxx: to start a screen named xxx
+ Crtl + a : 相当与tmux的Ctrl + b，其他组合键类似
+ refer to [screen for more](https://www.cnblogs.com/mchina/archive/2013/01/30/2880680.html)

# obtain CPUs/cores of unix server
+ cat /proc/cpuinfo | awk '/^processor/{print $3}' | tail -1
+ grep -c ^processor /proc/cpuinfo

# tr
+ for translating, deleting, squeezing repeated characters
+ read from STDIN and write to STDOUT
+ tr [OPTION] SET1 [SET2]
+ tr a-z A-Z 
+ tr [:lower:] [:upper:]
+ tr '{}' '()' < inputfile > outputfile
+ tr -s [:space:] ' ' (squeeze the repetition of spaces to one space)
+ tr -d 't' (delete specified characters 'd')
+ tr -cd [:digit:] (delete non-digit)

# split
+ split $s $file $split.split.prefix

# paste
+ displays the corresponding lines of multiple files side-by-side
+ paste file1.txt file2.txt

# tmux
+ crtl + b + [ 之后可以用上下键来滚动屏幕

# vim plugin
+ ctags(用于函数跳转,很有用) (refer to [vim 实现跳转的插件TagList+Ctags+Cscope](http://blog.csdn.net/u010670794/article/details/12872691))
  + ctags -R . (在当前目录生成tags文件)
  + ctrl + ](跳转) 
  + ctrl + t(返回跳转)
+ taglist(用于显示源码的整体架构)
  + :Tlist (打开或关闭架构)
+ cscope(比ctags强大，能够找出调用此函数的函数, only for C)
  + cscope -R .
  + :cs f c work


# grep
+ 在阅读代码时如何快速追踪某个关键词 `grep -n -H -R "REGISTER_LAYER_CREATOR" *`可以在caffe根目录下寻找所有出现REGISTER_LAYER_CREATOR的文件(-H)，并显示第几行(-n), -R递归查找
+ grep -F -f  file1 file2 功能：可以把文件2中存在文件1的行输出[如果文件1中没有重复的行，结果是对的！如果有重复的行，结果和没有重复的行是一样的！] refer to [grep -F](https://blog.csdn.net/zhuying_linux/article/details/7019132)

# xargs
+ sudo find /tmp -name "*.pyc" | xargs rm -rf


# diff & patch
+ diff A.txt B.txt > AB.patch
+ patch A.txt -i AB.patch -o Anew.txt

# Valgrind
+ valgrind --log-file=filename.debug ./acotsp -i d198.tsp

# Compile C++
+ [Linux GCC常用命令](http://www.cnblogs.com/ggjucheng/archive/2011/12/14/2287738.html)
+ gcc -c main.cpp Node.cpp (其中main.cpp和Node.cpp中含有#include)
+ gcc -o main main.o Node.o
+ ./main

# Compile C++ 11
+ g++ -std=c++0x your_file.cpp -o your_program
+ g++ -std=c++11 your_file.cpp -o your_program

# Tar command
+ tar -jxv -f filename.tar.bz2 -C 欲解压缩的目录
+ tar -jtv -f filename.tar.bz2
+ tar -jcv -f filename.tar.bz2 要被压缩的档案目录

# Copy gvim to/from command line
+ 在Vim中，可以使用 "+y 将内容复制到剪贴板，再粘贴到其它程序中;没有指定寄存器时，Vim使用“无名寄存器”存储内容
+ 在command line中，直接复制，在Vim中，用"+p即可粘贴

# Linux Software Setup
+ For .bz2 or .gz 
* tar -jxvf 包名 或 tar -zxvf 包名
* 配置:  ./configure
    * 编译:  make
    * 安装: make install
    * 卸载:  make uninstall或手动卸载
+ For RPM
* 直接 rpm -ivh *.rpm即可安装
+ For .bin
* 直接./文件名.bin
+ For .c 
* 直接gcc编译

# uninstall software which installed from apt-get install
+ sudo apt-get purge *
+ sudo apt-get uninstall *

# Check Linux version
+ cat /etc/issue

# Check Linux's bit 
+ getconf LONG_BITG

# Check Ubuntu is amd64 or i386
+ uname -a

# Miscellany
+ nautilus --> open "Home" directory in Xwindow.


  
