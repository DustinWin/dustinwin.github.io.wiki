## 说明：若无法访问 `raw.githubusercontent.com`，请使用 `cdn.jsdelivr.net`（内容更新会延迟 12 小时）
## 一、 安装 [ShellClash](https://github.com/juewuy/ShellClash)
运行如下命令：
```
curl -o /tmp/ShellClash.tar.gz -L https://raw.githubusercontent.com/juewuy/ShellClash/master/bin/ShellClash.tar.gz
mkdir -p /tmp/SC_tmp && tar -zxf '/tmp/ShellClash.tar.gz' -C /tmp/SC_tmp/ && source /tmp/SC_tmp/init.sh
```
或
```
curl -o /tmp/ShellClash.tar.gz -L https://cdn.jsdelivr.net/gh/juewuy/ShellClash@master/bin/ShellClash.tar.gz
mkdir -p /tmp/SC_tmp && tar -zxf '/tmp/ShellClash.tar.gz' -C /tmp/SC_tmp/ && source /tmp/SC_tmp/init.sh
```
## 二、 安装 [Clash.Meta 内核](https://github.com/MetaCubeX/Clash.Meta)
运行如下命令：
```
curl -o /tmp/clash-linux-armv8 -L https://raw.githubusercontent.com/juewuy/ShellClash/master/bin/clash.meta/clash-linux-armv8
clash
```
或
```
curl -o /tmp/clash-linux-armv8 -L https://cdn.jsdelivr.net/gh/juewuy/ShellClash@master/bin/clash.meta/clash-linux-armv8
clash
```
此时脚本会自动“发现可用的内核文件”，选择 1 加载，后选择 3 Clash.Meta 内核  
**拓展：**  
ShellClash v1.7.1+ 版本已更新 Clash.Meta 内核至 v1.14.2+，即支持了分流（如指定国内域名走阿里或腾讯 DNS 解析），快速设置分流执行如下命令：  
注：DNS 监听端口为 56252，采用 fake-ip 模式；搭配 AdGuardHome 时不要使用
```
curl -o /data/clash/user.yaml -L https://raw.githubusercontent.com/DustinWin/Router-Plugins/main/user.yaml
clash -s stop
clash -s start
```
或
```
curl -o /data/clash/user.yaml -L https://cdn.jsdelivr.net/gh/DustinWin/Router-Plugins@main/user.yaml
clash -s stop
clash -s start
```
## 三、 安装 [AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)
注：DNS 服务器监听端口须设置为 5625
### 1. 安装 AdGuardHome
运行如下命令：
```
mkdir -p /data/AdGuardHome
curl -o /data/AdGuardHome/AdGuardHome -L https://raw.githubusercontent.com/DustinWin/Router-Plugins/main/AdGuardHome
chmod +x /data/AdGuardHome/AdGuardHome
/data/AdGuardHome/AdGuardHome -s install
/data/AdGuardHome/AdGuardHome -s start
iptables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 5625
iptables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 5625
ip6tables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 5625
ip6tables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 5625
vi /data/auto_ssh/auto_ssh.sh
```
或
```
mkdir -p /data/AdGuardHome
curl -o /data/AdGuardHome/AdGuardHome -L https://cdn.jsdelivr.net/gh/DustinWin/Router-Plugins@main/AdGuardHome
chmod +x /data/AdGuardHome/AdGuardHome
/data/AdGuardHome/AdGuardHome -s install
/data/AdGuardHome/AdGuardHome -s start
iptables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 5625
iptables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 5625
ip6tables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 5625
ip6tables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 5625
vi /data/auto_ssh/auto_ssh.sh
```
### 2. 添加开机启动
粘贴如下命令并保存：
```
/data/AdGuardHome/AdGuardHome -s install
/data/AdGuardHome/AdGuardHome -s start
iptables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 5625
iptables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 5625
ip6tables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 5625
ip6tables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 5625
```
## 四、 升级 AdGuardHome
运行如下命令：
```
curl -o /data/AdGuardHome/AdGuardHome -L https://raw.githubusercontent.com/DustinWin/Router-Plugins/main/AdGuardHome
chmod +x /data/AdGuardHome/AdGuardHome
reboot
```
或
```
curl -o /data/AdGuardHome/AdGuardHome -L https://cdn.jsdelivr.net/gh/DustinWin/Router-Plugins@main/AdGuardHome
chmod +x /data/AdGuardHome/AdGuardHome
reboot
```