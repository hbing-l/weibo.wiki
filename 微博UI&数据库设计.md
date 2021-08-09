**UI包括页面元素、页面逻辑和基本的SQL语句，数据库采用Postgresql**
### 1. 登录界面
![登录界面](https://github.com/hbing-l/weibo/blob/main/image/%E7%99%BB%E5%BD%95%E7%95%8C%E9%9D%A2.jpg)

- 重置密码

![重置密码](https://github.com/hbing-l/weibo/blob/main/image/%E9%87%8D%E7%BD%AE%E5%AF%86%E7%A0%81.jpg)
```
Update user set password=new_password where id=user_id;
```

### 2. 注册界面
![注册界面](https://github.com/hbing-l/weibo/blob/main/image/%E6%B3%A8%E5%86%8C%E7%95%8C%E9%9D%A2.jpg)
```
Insert into user (id, name, email, password) values (id, name, email, password);
Update user set is_activated=true where id=user_id;
```

### 3. 主界面

![主界面](https://github.com/hbing-l/weibo/blob/main/image/%E4%B8%BB%E7%95%8C%E9%9D%A2.jpg)

- 个人主页

![个人主页](https://github.com/hbing-l/weibo/blob/main/image/%E4%B8%AA%E4%BA%BA%E4%B8%BB%E9%A1%B5.jpg)
```
Select * from message where id=user_id,id=follow_id;
```
- 其他主页

![其他主页](https://github.com/hbing-l/weibo/blob/main/image/%E5%85%B6%E4%BB%96%E4%B8%BB%E9%A1%B5.jpg)
```
Select * from message where id=user_id;
```

- 修改密码

![修改密码](https://github.com/hbing-l/weibo/blob/main/image/%E4%BF%AE%E6%94%B9%E5%AF%86%E7%A0%81.jpg)
```
Update user set password=new_password where id=user_id;
```

- 发布消息

![发布消息](https://github.com/hbing-l/weibo/blob/main/image/%E5%8F%91%E5%B8%83%E6%B6%88%E6%81%AF.jpg)
```
Insert into message (id, user_id, content, send_date) values (id,  user_id, content, date)
```

- 我的关注/关注我的人

![关注](https://github.com/hbing-l/weibo/blob/main/image/%E5%85%B3%E6%B3%A8.jpg)
```
Select follow_id from follow where user_id=id;
Select user_id from follow where follow_id=id;
Insert into follow (id, user_id, follow_id, follow_date) values (id, user_id, follow_id, date);
```

- 消息详情

![消息详情](https://github.com/hbing-l/weibo/blob/main/image/%E6%B6%88%E6%81%AF%E8%AF%A6%E6%83%85.jpg)
```
Insert into comment (id, message_id, content, comment_date) values (id, message_id, content, date)
```

- 转发

![转发](https://github.com/hbing-l/weibo/blob/main/image/%E8%BD%AC%E5%8F%91.jpg)

- 用户搜索与推荐

![搜索推荐](https://github.com/hbing-l/weibo/blob/main/image/%E6%90%9C%E7%B4%A2%E6%8E%A8%E8%8D%90.jpg)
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

![密码显示](https://github.com/hbing-l/weibo/blob/main/image/%E5%AF%86%E7%A0%81%E6%98%BE%E7%A4%BA.jpg)

