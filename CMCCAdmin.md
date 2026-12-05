# 移动光猫GM219-S超密破解

### 第一步 开启telnet：直接打开这个网页http://192.168.1.1/usr=CMCCAdmin&psw=aDm8H%25MdA&cmd=1&telnet.gch
>这里192.168.1.1是光猫IPv4地址

出现以下画面说明成功了
<img width="843" height="363" alt="telnet" src="https://github.com/user-attachments/assets/95cb4417-fe76-4dec-a693-e44a9fd65690" />

### 第二步，查找超密文件
#### 1 开启本地TFTP server （使用任何TFTP server软件都可以）
#### 2 登录光猫 
```shell
telnet 192.168.1.1 23
```
用户名**root**，密码**Pon521** 
进入目录/userconfig/cfg 用ls命令可以看到下面三个文件
- db_backup_cfg.xml
- db_default_cfg.xml
- db_user_cfg.xml
#### 3 导出配置文件
```shell
tftp -l db_xxx_cfg.xml -p 192.168.1.5
```
> 192.168.1.5 是你本地电脑的ip，即你的本地TFTP server 的ip
### 第三步、解密配置文件
#### 1 下载Offzip.exe
#### 2 获取明文， 使用Offzip解压
```shell
offzip -a db_user_cfg.xml C:\Temp 0
```
在解压的文件中查找CMCCAdmin就可以看到明文密码 (用下面命令定位哪个文件包含密码)
```shell
findstr "CMCCAdmin" *.*
```
