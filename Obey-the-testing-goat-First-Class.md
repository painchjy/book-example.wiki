# 测试驱动开发学习课程一
[课程链接](http://www.obeythetestinggoat.com/book/praise.harry.html)
## 安装
### 安装步骤
1. 安装python3 选custom install, add python3.6 to path
2. geckodriver --version
3. virtualenvwrapper

.. _Flask: http://flask.pocoo.org

.. code-block:: python

    from flask import Flask, request, redirect, jsonify, session, abort
    from wechatpy.enterprise import WeChatClient
    import functools


    app = Flask(__name__)

4. 创建虚拟环境
5. 在虚拟环境下安装Django和Selenium    
### Windows注意事项
待补充
### MacOS
待补充
## vi使用
### hjkl
vi最重要的命令是左右上下hjkl，这是和其他编辑器最主要的差别。虽然现在vi也支持方向键，但每种操作都要学会两种以上的方法，是你能应付意外状况的基础，在意外状况下的表现是领导更关注的。另外hjkl是需要练习的，而方向键是不需要练习的。程序员是否愿意刻意练习有难度的技巧，也是我们区分程序员层级的基本原则。
### yuiop
再说一下hjkl上面一排yuiop的用处：
* y、就是复制，yy复制一行,2yy复制两行
* u、undo，回退操作
* i、在光标前插入
* o、新增一行，shift+o(大写O)在前面增加一行，.py自带缩进
* p、paste，把复制和剪切下来的文本粘贴到光标之后，你们从网页上复制下来的也可以用p贴到脚本里

### a和d等左手区域的命令：
* a、在光标后插入
* d、一般认为是删除，实际上是剪切，dd是剪一行，2dd就是剪2行。。。，大写D剪切到行尾
* r、替换单个字符
* x、删除当前光标所在字符，大写X删除光标前一个字符

### 再说一下v：
这是比较新的功能，含义是可视化编辑，可以从任意位置开始选择文本，然后配合y/d/p操作进行复制/剪切/粘贴。这个命令出来后，windows上的编辑器能做到的基本操作都涵盖了。可以比较一下用方向键或鼠标+ctrl c/v的组合操作的差别

### 还有几个技巧：
* cw，在一个单词前输入cw命令，整个单词会一起被替换
* .  点操作很强大，重复前一组操作，ue有强大的列编辑，vi用.操作基本够了。不过需要你们自己探索用法。
* / 搜索功能，是可以用正则表达式来搜索的，在底部输入查询规则后，用n或shift+n前后定位
掌握这些逼格已经很高了。冒号命令的用法，我就不在微信里说了，涉及到正则表达式，替换等功能，不是特别着急，可以慢慢学习
参考文档见：[Vim的SFDocument](https://stackoverflow.com/documentation/vim/topics)

