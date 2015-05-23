## week3 20150522 QA大妈安利  
### 回顾上周：
邮件列表沉默，QA作业没有完成  
演示效果的反省没有看到  
微信渠道的演示有综合的方式，希望大家能改善  
 
### 加速编程运行检验的反馈过程  
上周讲怎么样快速建立MVP，建立本地MVP环境  
本地环境最重要的是测试，围绕核心功能，怎么样定义核心功能是可用的  
不仅用代码来构建运行，还要用另外一套代码来保证写出来的功能可用  
这套检验的代码，是为了加速编程，运行，检验过程  

#### 现状
产品功能都是面对用户，人性化的操作比较模糊的  
模糊不清的数据输入需要有明确的分类  
找出模糊输入边界状态，反复输入，迅速知道修改是否正确  
人工输入延长了反馈时间,SAE也不是一个方便的测试环境 
如果整个过程只有5分钟，两个小时只能修改24次，这是修改反馈的效率问题  
缩短反馈循环，不能超过1分钟  

### 问题
基于微信的关键词反馈怎么测试？  
实际上相关的测试代码已经释放出来了   

#### RESTFUL
HTTP协议应该这么用，而不是像FastCGI那么用  
HTTP 协议7种交互方式，GET，POST，PUT，DELETE,OPTION.当初设计不同的协议头，分适合互联网的使用  
补充一个文档介绍:《我所理解的RESTful Web API》  
http://www.cnblogs.com/artech/p/restful-web-api-02.html

#### URI
标示，而不仅是链接  
对资源该以什么方式操作  
GET一定要用幂等的方法，（GET方式被误用成甚至可被删除）  

#### 命令行
命令行是自然的抉择  
window下没有好的调试界面。商业策略吧。linux和mac，命令终端是非常自在的渠道  
bash,zsh，都有很方便的支持，随时调出上次运行的命令。反馈上百次模拟  
window是对shell拙劣的模拟，少了对行的处理  
换成了powershell，但与命令行有本质的不同  
window下，大妈putty连到linux上shell  

#### 解决方法
公众号是非常标准的RESTFUL体系，实际上只有POST关系  
提交过来的xml实际上包含了用户的标准信息，然后我们的后台反应  
对这种情况该如何测试？  
本地模拟SAE环境  
写一个命令行的工具脚本，模拟微信向微信后台发消息  
每次的测试循环控制在几秒内完成  

## week3 Niubility演示总结
### 问题记录
- 大牛列表选择大牛,这个还未实现  
- 关键词查询：模糊的对，不靠谱  
- 用户提示：应该有，大牛，dn,兼容的命令组  
- 使用兼容微信的环境  
  
### 总结
- 之前为了赶功能，没有做交互优化，完善微信操作的优化  
- 安排好时间，做H5展示大牛的页面
- 缩短测试的反馈时间。命令行脚本执行测试
- 尝试用语音识别接口处理语音消息
  
遗留问题：  
kvdb的key问题，什么样的姿势是正确的？  
目前使用的是werobot封装的一个转换函数 

```
def to_binary(value, encoding="utf-8"):
    if isinstance(value, six.binary_type):
        return value
    if isinstance(value, six.text_type):
        return value.encode(encoding)
    return six.binary_type(value)
```
bs4太老了，抓取网页的新工具有什么推荐？
  
## 演示过程  
## 项目架构图
http://www.xmind.net/m/qEQe/

## 经验
+ 2015.05.16 上周演示后00，弓和箭，free周六一起编程一天，效率很高  
- 团队成员对其进度，本地环境saecloud等安装，bottle运行原理，werobot的使用等  
- 明确产品形态，微信交互和web交互的内容  
+ 高强度的快速熟悉一个模块的基本用法kvdb,json,jinjia2,bs4,AngularJS...  
+ 小功能的完成，获得自我反馈

## 有趣的坑，后面会总结写到教程

- github .gitignore
- web端，以豆瓣授权的方式登陆网站并创建用户数据
- jinjia2的模板熟悉使用
- kvdb的使用，utf8的key
- 研究douban api，如何把豆瓣用户和微信用户关联起来，state参数
- 解析豆瓣返回数据，json与python的关联
- douban sdk居然没有封装想读
- 想读的post,put接口该怎么用，已经收藏的书该怎么办。
- AngularJS 与 python的{{}} 冲突
- bs4到底是怎么抓取网页的
- 豆瓣没返回的时候，怎么提示用户

## 困难
- web端 H5页面展示，目前采用AngularJs+Onsen存在技术风险
- 时间不够

  
  
  
  
  
 
  
  











