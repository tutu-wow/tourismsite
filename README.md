# tourismsite
旅游管理系统 在线旅游平台 计算机毕业设计

所有源码均本人开发，项目是前后端分离的，所有的项目都具备了完整的业务逻辑，不仅仅局限于基础的增删改查（CRUD）操作，系统亮点众多。

本文注重于计算机毕业设计选题指导，列出题目均有源码， 大家可以去【公众号】(毕业终点站)获取或者加我【qq】(2112698948)提意见(别忘记Star哟)。备注：git

声明：仅用于学习使用，请勿用于任何商业行为！

1.系统非商用，非开源，非无偿。

2.由本人开发，如需源码，请联系以下方式，qq:2112698948。

3.项目有很多，并未全部上传，如果未找到想要的，可直接咨询。

<font style="color:rgb(17, 124, 238);">🎈</font><font style="color:rgb(17, 124, 238);">系统亮点：websocket及时聊天，协同过滤算法，中国地图，可分享链接到扣扣、微博，Echarts图形化分析，腾讯地图API、支付宝沙盒支付；</font>

# <font style="color:rgb(72, 179, 120);">一.系统开发工具与环境搭建</font>
## <font style="color:rgb(38, 38, 38);">1.系统设计开发工具</font>
<font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">后端使用Java编程语言的Spring boot框架</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">项目架构：B/S架构</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">运行环境：win10/win11、jdk17</font>

<font style="color:rgb(38, 38, 38);"></font>



<font style="color:rgb(38, 38, 38);"></font><font style="color:rgb(72, 179, 120);">前端：</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">技术：框架Vue.js；UI库：ElementUI；   
</font><font style="color:rgb(38, 38, 38);">开发工具：Visual Studio Code；</font>

---

<font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(72, 179, 120);">后端:</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">技术：Java语言、mybatis plus、Spring boot框架；   
</font><font style="color:rgb(38, 38, 38);">开发工具：IDEA 2024版本；</font>

---

<font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(72, 179, 120);">数据库：</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">数据库：mysql5.7/8.0 </font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">数据库工具：Navicat12版本；</font>

---

# <font style="color:rgb(72, 179, 120);">二.系统实现（部分截图）</font>
## 2.1 用户
### 2.1.1 首页
![](https://cdn.nlark.com/yuque/0/2025/jpeg/45326128/1764922493904-6511d6c7-c551-459e-b45c-6cbc4bd1c021.jpeg)

### 2.1.2景区列表
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922453931-0e207f9e-21c6-4e12-a0ae-25b8f46c8da8.png)

### 2.1.3景区详情
![](https://cdn.nlark.com/yuque/0/2025/jpeg/45326128/1764922441767-9c932c4e-60ba-49aa-91e1-bf6a0bd32be2.jpeg)

### 2.1.4订单确认
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922406749-6d3b693b-c7bc-4906-9874-bb45e4e167af.png)

### 2.1.5支付
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922400821-94bb2b00-0593-473c-ae3a-e28c7f9d5549.png)

### 2.1.6 我的订单
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922397673-19aedd29-70c0-419f-8a9b-68935a76481c.png)

### 2.1.7旅游景点
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922395800-34206d58-2528-477d-b329-9fc4ba3e1b91.png)

### 2.1.8 景点详情
![](https://cdn.nlark.com/yuque/0/2025/jpeg/45326128/1764922391220-9b679a62-48af-4164-84f3-86cc3aba4335.jpeg)

### 2.1.9 旅游行程
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922384930-daf452b1-db58-46fc-b23b-a3410b8429e6.png)

### 2.1.10 故事详情
![](https://cdn.nlark.com/yuque/0/2025/jpeg/45326128/1764922378835-609556a1-a012-43fc-8729-523f70a5e090.jpeg)

### 2.1.11旅游攻略
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922367778-e27cd297-d553-4d63-aec4-410db522d996.png)

### 2.1.12攻略详情
![](https://cdn.nlark.com/yuque/0/2025/jpeg/45326128/1764922363214-724b4a94-c42e-4e36-a27e-5ef696cdc2d3.jpeg)

### 2.1.13 去过的省份
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922343187-12c6d663-f5a5-4ec3-aaf4-ddbc5a8b5a40.png)

### 2.1.14 我的行程
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922339795-e2755c00-9327-4a40-92da-a76fbab1b01b.png)

### 2.1.15路线图
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922337105-c34d5c4c-e1f3-4dcc-8afd-09faa5503235.png)

### 2.1.16行程明细
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922334147-f63287f4-ce8d-4cc5-bcad-d8a96ac045a1.png)

### 2.1.17 我的游记打卡
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922330738-9e3156eb-6883-4e4c-aaca-bba2ba4d45f4.png)

### 2.1.18 我的反馈
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922327202-e69ce8cb-b8e4-49ba-a306-9ae2a8c7a662.png)

### 2.1.19我的攻略
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922324218-b91b1905-5c13-4e68-b1c4-90d24a5c7906.png)

### 2.1.20我的关注
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922311453-4bc83b1a-30e1-4bbb-a611-2d35de18b118.png)

### 2.1.21 我的咨询
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922307666-dad94348-f9d5-4b2f-85c8-353af82e94b4.png)

## 2.2 管理员
### 2.2.1 用户信息
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922303525-a5ac01b5-4201-4e4f-83a2-744f0e673f75.png)

### 2.2.2 攻略信息
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922300019-8e5613fa-e6a5-4342-9940-4659862456e1.png)

### 2.2.3攻略综合分析
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922297058-692d60bc-7c3f-4938-bcc4-b694375defa8.png)

### 2.2.4 反馈信息
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922293959-e619a62f-191e-47ed-b07d-2f2468661086.png)

### 2.2.5咨询管理
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922290361-d4892d2d-793b-4508-a2b4-9624129e4cf2.png)

### 2.2.6景区
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922287168-0199d150-e60a-4705-90b3-b1c5b03030b0.png)

### 2.2.7 门票
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922279247-3ecc4079-5dc1-43df-8a1d-99e4261b7561.png)

### 2.2.8游客信息
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922274923-3dfbfde9-7d6b-4481-841e-1873a752f9a2.png)

### 2.2.9预约订单
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922271932-73685583-b192-4d74-9b49-b671f7611580.png)

### 2.2.10景点
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922268559-c4237a30-5e0a-451c-ae67-a1d27fef134f.png)

### 2.2.11 游记打卡
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922264289-897b8a47-14a6-4e4c-8889-a7c2434cf5dd.png)

### 2.2.12 景点收藏
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922261184-32839f8e-668f-4d27-9231-3c60dbfeebdf.png)

### 2.2.13美食
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922257417-c3b0abf4-aa88-478a-bca6-df7bffdd2254.png)

### 2.2.14景点统计
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922253870-b6f8cde1-d02d-4b22-98e8-f578ab6cef9d.png)

### 2.2.15行程
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922250275-d7f89df6-2799-4b0a-b318-725b502d36e8.png)

### 2.2.16综合统计
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922247755-88236cc5-da17-4d99-99e8-06a53a673a99.png)

### 2.2.17系统标签
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922244122-c69a846b-35a6-44e3-8e2e-574862d494bb.png)

# <font style="color:rgb(72, 179, 120);">三.系统代码结构截图</font>
## <font style="color:rgb(38, 38, 38);">3.1 前端</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922235431-fde6b4a2-7a8a-41aa-8956-9650fe8a409a.png)

## <font style="color:rgb(38, 38, 38);">3.2 后端</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922230994-d5024805-0df0-44d9-854f-d5566a0fbf2b.png)

## <font style="color:rgb(38, 38, 38);">3.3 数据库</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764922224506-308a811c-6749-403d-9cd6-7f4717000b6c.png)

# <font style="color:rgb(72, 179, 120);">四.</font><font style="color:rgb(26, 173, 25);">源码获取</font>
<font style="color:rgb(0, 0, 0);">1.原创系统非商用，非开源，非无偿。</font>

<font style="color:rgb(0, 0, 0);">2.项目有很多，并未全部上传，如果未找到想要的，可直接咨询。</font>





