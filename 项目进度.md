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
api返回的json是否需要转化，按理可以直接打印dict测试下。
不需要授权的响应速度的问题，是否需要用豆瓣账号登陆来测试。
如何关联豆瓣账号和微信号。

以微信用户为关联；
把授权码存储在werobot的会话中。
如何把豆瓣的授权码填入微信；

- todolist:
1. 如何直接返回URL并在浏览器中打开，应该是返回一个页面？搞定跳转。

2. 比输入douban uid更好的关联方式？
直接传参数过来。
实现，在kvdb中保存json的接口，相当于
kvdb uid
guid  
access_token


3. kvdb 列出 手工写入的ted来的人名列表。(待完成)

4. GET https://api.douban.com/v2/book/17604305?fields=id,title,url
如何带fields过滤。

5. 微信机器人如何返回一个带模板的网页；（未知，已提问）

         <div class="media__message">
             <h4 class="h12 talk-link__speaker">Ken Robinson</h4>
             <h4 class="h9 m5"> <a href="/talks/ken_robinson_says_schools_kill_creativity"> How schools kill creativity </a> </h4>
             <div class="meta">
              <span class="meta__item"> <span class="meta__val"> 33M views </span> </span>
              <span class="meta__item"> <span class="meta__val"> Jun 2006 </span> </span>
             </div>
            </div>

~ 测试调整

api返回的json是否需要转化，按理可以直接打印dict测试下。
不需要授权的响应速度的问题，是否需要用豆瓣账号登陆来测试。
如何关联豆瓣账号和微信号。



以微信用户为关联；
把授权码存储在werobot的会话中。
如何把豆瓣的授权码填入微信；


https://api.weibo.com/oauth2/authorize?client_id=2857799177&redirect_uri=https%3A%2F%2Fsae.sina.com.cn%2Fssl%2F%3Fm%3Dsso%26a%3Dweibo_callback%26sccb%3Dhttp%253A%252F%252Fsae.sina.com.cn%252F%253Fm%253Duser%2526a%253Dreg_check_login&response_type=code&forcelogin=true


https://www.douban.com/service/auth2/auth?scope=douban_basic_common%2Cbook_basic_r%2Cbook_basic_w&redirect_uri=http%3A%2F%2Ffreesz.sinaapp.com%2Flogin&response_type=code&client_id=09009bd8ce37c64f1b01d38a6aa752ed

todolist:


### Week4
~ 演示筹备
