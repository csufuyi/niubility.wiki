# Niubility 项目计划书
![](http://img5.douban.com/view/photo/photo/public/p2240718208.jpg)


## 团队成员
- [free](https://github.com/csufuyi),[教程](http://csufuyi.gitbooks.io/python-startup/content/)
- [弓和箭](https://github.com/badboy315),[教程](http://badboy315.gitbooks.io/pythoncamp0/content/)
- [00](https://github.com/kidult00),[教程](http://kidult00.gitbooks.io/kidult-s-python-book/content/)

## 起源的故事

> 阳老在开智群中启动了[开智访谈计划], 跟大牛面对面, 汲取智慧和动力的源泉. 陈虎平老师的文章[动力、方向、技术 （之一）](http://weibo.com/p/1001603836012089489228)再次告诉我们, 年轻时多接触大师, 是一辈子的财富. 所以, 我们希望对更多大师的思想和著作有所了解. 

互联网世界， 忽然变得鸡汤多， 伪科学更多， 人们也相互传阅， 享受着彼此的「知识」。 虽然有时候， 我们无法成为大师， 可是我们可以选择， 该知道的和不需要知道的。 开智的人们试着用自己一点小行动开始， 让更多的人接触世界知识的顶端知识链， 从站在科技顶端的人开始学习， 为此， 选择从 TED 开始， 作为我们迈向传播科学的一个踏脚石。 


#### 社群的故事

> 创新不是一起关在小房间的人在相互吹牛逼， 而是吹完了之后， 把「牛逼」的想法做一点出来， 看见「牛逼」的感觉总是比听人「吹牛逼」爽， 毕竟这样， 才能继续吹下一个「牛逼」。 于是， **我们吹了个『牛逼』， 也试着把『牛逼』做出来**。

- 从开智社群开始
 + 一群不相识的小年青
 + 一群在微信群的唠叨党 
- 从Python开始
 + 一群编程小白
 + 一群爱折腾的人
- 从深圳开始
 + 一个喜爱追梦的城市
 + 一个起点：南山科技园

00，弓和箭和free一起开始这个叫Nibility的作品


##  Niubility 的设计思路

MIT的python编程课导论提到：如今的软件世界，已经不需要从头构建一幅作品，你只需要像一个雕刻家一样，去掉多余的部分。目前互联网上又众多可用的API可以调用，我们的思路是利用已经发明的轮子，构建自己想要的作品。

- 思路:
 + 怎样最快找到各领域的大牛?  一个简单的办法是通过 TED 的 TOP 500 Talks 筛选出大牛. 
 + 怎样按图索骥找到大牛的著作?  通过 豆瓣和 Google Books 查找.
 + 怎样通过大牛了解趋势?  通过提取大牛著作的**标签**,通过时间序列分析.
- 所以Niubility可以:找大牛-列著作-看趋势

时间源头论， 不是『信息』， 而是『人』。 建立时间源头的优势。 

##目标
Feature list:

- Feature 1:找大牛
	+ 输入:无
	+ 输出: Ted top 500 talks speaker 列表 (具体数量待定,或者可以选择查看top 100/500/1000)
	+ 问题1:Ted api 没有提供 talks 的播放量,是否暴力抓取?
		* 搜索一通后,发现网站已经有排序列表  http://www.ted.com/talks?sort=popular
	+ 问题2:同一 speaker 的不同 talk 是否需要合并?
		* 需要去重合并

- Feature 2:列著作
	+ 输入(或选择):大牛名字
	+ 输出:
		- 按时间排列的大牛著作
		- 每本著作的标签
		- 每本著作的关注度 (Google books 引用次数([API](https://developers.google.com/books/))? 豆瓣想读/已读数? 再版次数)
	+ 问题1:是否完全匹配名字?
		* 需要精确匹配,是否存在姓和名颠倒情况?是否会省略名字的一部分?
	+ 问题2:书籍有多个作者,按第一作者匹配,还是只要在作者内就可以
		* 先按第一作者匹配,看看搜索的结果数量如何
		

附草图:

![](http://imglf1.ph.126.net/dUBOxmlzq0oxNLpvy1gjOw==/6630619164955302916.jpg)

- Feature 3:看大牛兴趣路径演化
	+ 输入:大牛名字
	+ 输出:	
		- 大牛出现次数最多的标签统计
		- 大牛每10年的标签变化

- Feature 4:看牛群趋势
	+ 输入:领域 (ted 可能没有提供分类数据,得另想办法)或不限领域
	+ 输出:
		- 按时间段查看牛群最关注的标签
		- 按标签查找相应大牛

- Feature 5:标记想读
	+ 输入:著作
	+ 输出:豆瓣图书信息
	+ 其他:标记为想读
	+ 其他1:调用 Rainvoo 的智能购书订单 ? :P

- Feature 6:微信公众号搜索
	+ 输入:在公众号内输入大牛名字(是否支持模糊搜索...)
	+ 输出:大牛的 ted talks 和 豆瓣书籍列表 
	+ 其他:是否可以实现语音输入名字?(微信语音接口目前仅实现普通话识别)

#### 设计草图初稿

![](http://img3.douban.com/view/photo/photo/public/p2240747372.jpg)

	
## 计划
~ 5周规划, 通过日报持续增补

### Week0
~ 技术验证

- 目标:
    - 完成原型图
    - 技术实施检查， 制作项目规划
- 困难:
    - 技术困难0:TED 无播放排序的API 对策： 有相应页面直接有播放排序
    - 技术困难1:...对策...
    - ...
- 规划:
    - 周五-周日: 进行项目讨论， 项目选型中。 最终小组采用了 00 提出的本方案， 以 TED 的 talker 原型进行数据抓取， 跟踪， 满足人们对于大牛资源的学习。
    - 周一
      + 进行项目计划书撰写第一版撰写
      + 技术实施的评估
        + API 接口的技术条件满足
        + 服务器与平台的技术评估
        + 小组的初期内部协作分工
        + GITHUB 库的建立， 小组通过 GITHUB 进行版本控制， 内部协作
    - 周二
      + 项目实现原型， WEBCHAT + WEBSTIE
      + 根据逻辑关系， 查看技术实施检查 

### Week1
~ 原型开发

- 目标:
    - 完成...
- 困难:
    - 技术困难0:...对策...
    - 技术困难1:...对策...
    - ...
- 规划:
    - 周日: 进行..
    - 周一: 进行..
    - ...

### Week2
~ 功能填充

### Week3
~ 测试调整

### Week4
~ 演示筹备


## 资源
- 日报在wiki上共同起草
- 仓库入口: [Niubility](https://github.com/csufuyi/niubility)
- 参考:
    - [SAE 新浪的云计算平台](https://sae.sina.com.cn/)： 免费的，且有python应用环境
    - 了解下SVN，下载个客户端装上
      +  SAE平台不支持github。SVN用到的svn add, svn ci 两个命名就够了。
后续我们在github上的代码同步到新浪云后台的SVN上。
    - [bottle](http://bottlepy.org/docs/dev/index.html): 目前最简单好用的web框架, 后续做的功能，就靠它对外发布。
    - 豆瓣 和 TED的API，逐步了解
    - 微信公众号： 和自己的web服务关联起来，以后自己想折腾点啥，随便整。

## 日报

20150429 free  
- 学习SAE教程
http://chaos2.qiniudn.com/sae/build/html/index.html
https://sae-python.readthedocs.org/en/latest/tools.html#saecloud
  
- 了解两个github上的两个微信后台python库
https://github.com/whtsky/WeRoBot
https://github.com/doraemonext/wechat-python-sdk

## 进度
已完成：
微信公众号后台搭建
豆瓣API的申请和鉴权测试

待完成：
实际API的使用
返回数据的组织

存在的问题：
在web后台中第三方的token管理和刷新有什么好的建议？
目前计划用DB存储用户的相关数据，并在访问失效以后做刷新。


QA总结：
再考察一遍werobot；如何对微信的token进行管理；
考虑用kvdb管理token
主程完成工作，其他人分工合作；

QA演示总结问题：
完成的功能要讲解清楚：（这次默认大家看了邮件，没有提前讲解产品）
演示过程功能做成PPT或者示意图分享到群内：（这次用微信，资料发送的邮件）
产品功能要保证可用性：（调试授权代码合入后有问题）
遇到的问题提前列出清单：（方便老师查看，节约时间）

### 5.15 演示纪要
free 演示了目前进度:微信公众号实现基本的机器人查询-回复,如输入"书名",从豆瓣返回授权信息;输入"大牛",返回列表(列表信息还未抓取).

####问题

1. "微信- SAE - 豆瓣" 通路已通,但是产品功能和价值点尚不明确
2. 用微信作为交互界面,后面的多个接口调用总体时间较长,体验不佳

####调整计划

2015年05月16日三人碰头后,决定改用网页形式展示,待办事项:

- 完成网页(H5)原型 -- 00
- 网页设计和开发 -- 00
- 抓取 TED 网页的作者信息 -- 弓与箭
- 存储数据,接口调用和其他 -- free

附 H5 原型图,实现的功能主要包括:

- 展示 TED top 100 mosted viewed 作者列表
- 展示作者的著作列表(豆瓣数据)
- 单个著作跳转豆瓣书籍页面

![首页](/Users/ennolin/OneDrive/Documents/Coding/Python/tedprofiles/ui/list.png =320x568)

![展开著作列表](/Users/ennolin/OneDrive/Documents/Coding/Python/tedprofiles/ui/unfold copy.png =320x568)

![书籍列表页](/Users/ennolin/OneDrive/Documents/Coding/Python/tedprofiles/ui/booklist.png =320x568)
