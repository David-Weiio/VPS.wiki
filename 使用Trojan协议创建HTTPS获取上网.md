# 一：系统要求及脚本介绍

1.系统支持centos7+/debian9+/ubuntu16+

2.域名需要解析到VPS并生效。

3.脚本自动续签https证书

4.自动配置伪装网站，位于/usr/share/nginx/html/目录下，可自行替换其中内容

5.请不要在任何生产环境中使用一键脚本，此条适用于本站所有脚本，专门用于科学上网的VPS可以轻松使用。

6.Trojan不能使用CDN，不要开启CDN

7.如果您在使用谷歌云、阿里云等产品的时候，需要在控制台开放80、443端口。

# 二：安装Trojan前需要用到的东西：

1. VPS一台（CN2 GIA,CN2或者其他普通线路等）

2. 域名一个（已经解析到cloudflare）

# 三：开始搭建

1.首先第一步要选择安装curl~根据你的系统的应答命令进行复制命令粘贴运行即可

ubuntu/debian系统安装Curl命令：
```
apt-get update -y && apt-get install curl -y
```
centos系统安装Curl命令：
```
yum update -y && yum install curl -y
```
2.完成后然后运行这行命令：
```
curl https://get.acme.sh | sh
```
apt-get install cron
```
3.完成之后运行以下命令：
```
alias acme.sh=~/.acme.sh/acme.sh
```
4.完成后再运行此命令安装Socat，注意，根据你的系统选择对应命令：

Centos系统安装socat运行这行命令：
```
yum install -y socat
```
Debian/Ubuntu系统安装socat运行这行命令：
```
apt-get install -y socat
```
5.完成后运行以下命令，注意按提示将[myemail@example.com](mailto:myemail@example.com)改成你自己的邮箱
```
acme.sh  --register-account  -m myemail@example.com --server zerossl
```
其中，[myemail@example.com](mailto:myemail@example.com)改成你的邮箱，如邮箱为[12345@qq.com](mailto:12345@qq.com)，则完整命令为：
acme.sh --register-account -m [12345@qq.com](mailto:12345@qq.com) --server Zerossl
## 补充
acme.sh --set-default-ca --server letsencrypt
```

acme.sh --register-account -m myemail@example.com
```

6.最后运行此命令，注意按提示将example.com改成你已解析的IP的域名：
```
acme.sh  --issue  -d example.com  --standalone
```
其中，example.com改成你已解析的域名，比如我将IP解析到域名a.test.xyz，则此完整命令为acme.sh --issue -d a.test.xyz --standalone
还有个15完成秒倒计时，安装等待，安装完成后，就可以按视频中的步骤直接进行第三步的安装一键脚本，保证成功！或者直接进入『三、使用一键脚本安装』中的提示文字安装～

# 三:使用一键脚本安装

复制以下命令在VPS中执行，选择安装Trojan，然后输入解析到VPS的域名并回车（不要带http://，只输入域名，例如atrandys.com或者xxx.atrandys.com），开始安装，然后等待安装完成即可。

注意：如果提示SELinux状态问题，请按要求输入Y重新启动VPS，然后再执行本脚本，否则可能https申请证书错误
```
curl -O https://raw.githubusercontent.com/pitech007/trojan/76dbf66c1e7aed225cffa0916ff464fe218c3e17/trojan_mult.sh && chmod +x trojan_mult.sh && ./trojan_mult.sh
```
> 如果提示curl: command not found，那是你的VPS没安装curl
ubuntu/debian系统安装curl方法：
```
apt-get update -y && apt-get install curl -y
```
centos系统安装curl方法：
```
yum update -y && yum install curl -y
```

安装好curl同样安装可以脚本了
> 如安装完成后，弹出的下载链接无法下载
可以先运行 yum install vi -y 或 apt-get install vi -y 
安装vi工具或vim工具
再运行 vi /usr/src/trojan/server.conf 
就可以查看Trojan的配置信息

另外建议安装bbr，来源于网络分享，以下脚本安装，建议使用原版bbr加速，不赘述了
如果VPS自带了BBR（可运行命令查看）则不需要再次按照，退出即可
```
cd /usr/src && wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
```
四：客户端安装
Windows客户端 [V2ray](https://github.com/2dust/v2rayN/releases)
IOS(小火箭） 

结束






