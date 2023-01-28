# Windows 总结

***

## 【1】关机方法

1：开始按钮，关机

2：AIT+f4，关机

3：Ctrl+Alt+delete(右下角会有个关机按钮

4：win+r，输入cmd，shutdown/s,或打开power shell，输入cmd，然后在输入shutdown/s

5：新建快捷方式，然后在键入对象位置的框中输入，slidetoshutdown

***
Edge建议
由于老版本edge已经停止支持，我推荐升级到最新的edge，也包括win7和win8.1
新版edge增加了很多功能，可以自定义他的外观，还新增了 Microsoft reward（估计就是个游戏应用）而win10的1511到2004始终用的是老版本edge，当然我用的是1903
老版本的edge界面简洁，新版edge更新了许多有用的功能，比如说扩展，老版本的edge扩展现在是用不了的，新版本edge我唯一给他添加的扩展就是IDM下载器，支持多线程下载，有些同志会登录自己的微软账户，而我觉得在edge上登录微软账户也没啥用

老版本edge的界面是很整洁的

新版本edge的界面加了一些功能
在老版本的edge的设置上是没有显示这些东西的
１Microsoft　forward　２性能　

小娜
我觉得小娜基本上是摆设，在老版本的Windows１０系统上是使用不了小娜的，如果要使用小娜要更新Windows，结果更新完Windows之后，结果不支持中文，这不是摆设吗？

Windows１０版本
Windows的早期版本是不支持管理员账户　administrator登录的，而在后期的版本修复了此功能，是从１８０３开始的，如果你是游戏爱好者的话就装Windows　１９０９，而Windows１０　的２２ｈ２硬盘降速很严重，有些大佬修复了此功能，但是微软方面好像没有做出回应，而Windows的功能更新将不会提供给Windows１０　而将会提供给Windows１１，这对大多数使用Windows１０的人估计会很不方便，微软为了普及Windows１１还在ｏｏｂｅ里面推荐Windows１１，而现在大多数出场的笔记本都是Windows１１系统
而且Windows１１的右键菜单非常烦人类，但是你可以使用工具更改

常用Windows工具
Regedit　注册表
ｃｍｄ　命令提示符
Powershell　运行脚本的工具
ｇｐｅｄｉｔ　组策略
Msconfig　我也不知道这是啥，知识有限

如何释放Windows的Ｃ盘空间
１使用ｄｉｓｍ，选择空间回收，直接点清理
２使用设置删除点应用
３开启设置里的存储感知，并且改变新内容的保存位置
播放工具
Windows７　：Windows　media　player，Windows　media　center
Windows８．１：　Xbox音乐和视频
Windows１０：groove音乐，电影和电视，Windows　media　player
Windows１１，媒体播放器，电影和电视
而有些视频格式他们播放不出来，我推荐ｐｏｔplayer

切换输入法的改变，
Windows７之前的系统切换输入法使用的是CTRL＋shift
而从８．１开始使用的是ｗｉｎ＋X

复制遇到错误怎么办
Win+r 输入cmd，在cmd里面输入chkdsk /盘符/f
有的人就会说了为什么要加F呢，加了F的话是可以修复硬盘和u盘里的文件的
那如果u盘和硬盘还是这样咋办，就是质量问题了

系统扫描
在cmd输入 sfc/scannow，这时候系统就在自动扫描

终止程序
一般我们使用Windows的时候会遇见无响应这种情况，而这时候Windows会弹出来某个程序未响应
 
在这里我们有3种选择，1：找解决方案并重新启动程序，当然我觉得这个方法没啥用
2关闭程序，就啥保存都做不了，假如你在办公，结果突然一下wps没响应你点了一下关闭程序，那你做的全白费了，那如果你点了关闭程序，不关咋办？这时候就要用到cmd了
或者任务管理器
在任务管理器中，需要找到你要终止的程序，然后结束任务
 
那如果用任务管理器也没有咋办，就用cmd
 
这种方式是普通终止程序，强制终止程序，like this，taskkill /IM cmd.exe
强制终止：taskkill /F /IM cmd.exe /T
 
如何看Windows的版本
1，控制面板，老款的Windows右键此电脑是打开控制面板看的
2，设置里面也可以看，新版的Windows，你右键此电脑，选择属性，电脑就会打开设置，来到关于，就可以看到版本号
或者你win+r输入winver也是一样的

Windows蓝屏怎么办
Win7：按F8，选择最近一次的正确配置，win10：进去安全模式，找到错误的文件删掉，或者进入高级选项模式，重置此电脑

Windows更新
Windows更新遇到错误怎么办，我们可以借助这个工具，Windows10 易升，不过我觉得这个不好用。假如你在Windows系统上安装了office，想接受office的更新怎么办，，打开设置，进入Windows更新，选择高级选项，勾选接收Windows更新的时候并接受其他Microsoft产品的更新

Windows10官方的精简版
我们都知道Windows官方的精简版分为LTSB和LTSC，哪个系统更好呢，其实我觉得2者是没有区别的，都精简了一些UWP应用，这个系统在日常使用的时候没有任何问题，可以放心使用
 

对于Windows11的看法
Windows11给我们带来了新外观，新的体验，新的软件，还有多窗口，这些在以前的系统是没有的，但是我们可以用360文件夹来解决这个问题或者其他软件，现在Windows11最新的版本是22h2版本，可以我在看B站是，有些人说win11 22h2的bug太多了，而有些人认为win11的22h2版本重回巅峰，不过在我看来如果我要用Windows11的话，我会使用21h2版本。

Windows 的选择
众所周知，现在常见的系统要么是XP，7，10，11
Xp的话一大堆软件都不支持了，win7，也是一样，
Win10呢。他就剩余2年时间停止支持了，只有这一个操作系统在瑟瑟发抖，微软也不会给win10的功能更新，而会全部推给win11这就有点恶心，win8.1为什么不说，如果你是老爷机的话，说不定8.1带的动，带不动的话就win7吧

系统网站选择
1，微软官方
2，系统库（www.xitongku.com)
3，Next Itell you
4, www.oem321.com




