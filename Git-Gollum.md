## github + gollum 搭建个人wiki
看了一遍文章：[程序员的知识管理](http://blog.jobbole.com/101321/?from=timeline&isappinstalled=0)，深觉自己从业十多年这一方面做的确实很烂，没有一个像样的个人博客都不好意思说自己是名程序猿。

好了，既然决定了记录点什么，那就从整个时髦的个人wiki入手吧，想过用sae，但太弱，云主机又太花钱，最终选择在github上搭建自己的wiki。

### 1. 在Github上创建一个仓库，clone下wiki仓库，如：
> 
`$git clone https://github.com/glumu/wiki.wiki.git`

### 2. 安装Gollum
[gollum](https://github.com/gollum/gollum) 是github使用的一个基于markdown的wiki系统的本地化工具，简单易用。
需要 [ruby1.9.2+](http://cache.ruby-lang.org/pub/ruby/2.1/ruby-2.1.1.tar.gz) [rubygems](http://production.cf.rubygems.org/rubygems/rubygems-2.2.2.tgz)
> 
`$gem install gollum redcarpet`

切到你的wiki所在目录，执行命令：
> 
`$gollum`

在浏览器中输入地址127.0.0.1:4567(默认)就可以开始编写wiki了，
编写完后发布到github的仓库wiki上。

[Markdown语法说明](http://www.appinn.com/markdown/)


