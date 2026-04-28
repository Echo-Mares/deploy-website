### 部署网站

1.把项目提交到git上
2.链接服务器


### SSH
ssh @账号 公网IP

### Linux 命令
查看目录 ls
切换 cd
创建目录 mkdir
yum 跟nodejs的npm一样
cat 查看文件
查看隐藏文件 ls-a
获取目录位置 pwd /home/web/deploy-website/.vitepress/dist

nginx 安装完成之后 默认放到etc里
修改配置文件 
vim：编辑配置文件  vim nginx.config
编辑目录：i:insert
esc =>w:q 保存并推出


```sh
  yum install git
  yum install nginx
  yum install nginx
  yum install npm
```

nginx 配置location 
```ng
  location / {
            root /home/web/deploy-website/.vitepress/dist;
            index index.html;
      }
```

### http://101.132.242.55/ 