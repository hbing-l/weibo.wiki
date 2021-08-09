**UI包括页面元素、页面逻辑和基本的SQL语句，数据库采用Postgresql**
### 1. 登录界面
![登录界面](/Users/liuhanbing/Documents/javatrain/weibo/ui/登录界面.jpg)

- 重置密码

![重置密码](/Users/liuhanbing/Documents/javatrain/weibo/ui/重置密码.jpg)
```
Update user set password=new_password where id=user_id;
```

### 2. 注册界面
![注册界面](/Users/liuhanbing/Documents/javatrain/weibo/ui/注册界面.jpg)
```
Insert into user (id, name, email, password) values (id, name, email, password);
Update user set is_activated=true where id=user_id;
```

### 3. 主界面

![主界面](/Users/liuhanbing/Documents/javatrain/weibo/ui/主界面.jpg)

- 个人主页

![个人主页](/Users/liuhanbing/Documents/javatrain/weibo/ui/个人主页.jpg)
```
Select * from message where id=user_id,id=follow_id;
```
- 其他主页

![其他主页](/Users/liuhanbing/Documents/javatrain/weibo/ui/其他主页.jpg)
```
Select * from message where id=user_id;
```

- 修改密码

![修改密码](/Users/liuhanbing/Documents/javatrain/weibo/ui/修改密码.jpg)
```
Update user set password=new_password where id=user_id;
```

- 发布消息

![发布消息](/Users/liuhanbing/Documents/javatrain/weibo/ui/发布消息.jpg)
```
Insert into message (id, user_id, content, send_date) values (id,  user_id, content, date)
```

- 我的关注/关注我的人

![关注](/Users/liuhanbing/Documents/javatrain/weibo/ui/关注.jpg)
```
Select follow_id from follow where user_id=id;
Select user_id from follow where follow_id=id;
Insert into follow (id, user_id, follow_id, follow_date) values (id, user_id, follow_id, date);
```

- 消息详情

![消息详情](/Users/liuhanbing/Documents/javatrain/weibo/ui/消息详情.jpg)
```
Insert into comment (id, message_id, content, comment_date) values (id, message_id, content, date)
```

- 转发

![转发](/Users/liuhanbing/Documents/javatrain/weibo/ui/转发.jpg)

- 用户搜索与推荐

![搜索推荐](/Users/liuhanbing/Documents/javatrain/weibo/ui/搜索推荐.jpg)
```
Select name from where name like 'name%'
```

-------
### <密码加密>
1. 安装插件
```
create extension pgcrypto;
```

2. 加密函数实例

- digest()
- hmac()
- crypt()

crypt()和gen_salt()专用于密码哈希加密，crypt()计算哈希值，gen_salt()为crypt()提供算法参数，gen_salt()是随机产生一个值并传递给crypt()使用。

插入：
```
insert into "user" (id, email, password, name) values (2, '456@qq.com', crypt('1234abcd', gen_salt('bf',8)), '张三');
```

查询：
```
select crypt('1234abcd', password)=password from "user" where id=1;
```

数据库显示：

![密码显示](/Users/liuhanbing/Documents/javatrain/weibo/ui/密码显示.jpg)

