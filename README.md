# windows_ncsi_active_probing_reg

Win10/11 右下角网络图标变成小地球、提示“无 Internet 访问”，很多时候是系统自带的网络连通性检测（NCSI）连不上微软的探测地址，或者被代理、hosts 之类挡了。这里攒了几个跟 `NlaSvc\Parameters\Internet` 有关的注册表和命令，用来关掉主动探测，或者把探测地址换成别的。

## 文件

- `DNSProbing.cmd`：一行 reg add，把 `EnableActiveProbing` 设成 0，关掉主动探测
- `ConnectivityStatus.reg`：组策略那一项 `Policies\Microsoft\Windows\NetworkConnectivityStatusIndicator`，`NoActiveProbe` 和 `DisablePassivePolling` 都设成 1
- `EnableAcetiveProbing.reg`：探测用的域名和地址换成 OpenDNS 加 Firefox 那套（`detectportal.firefox.com`），探测开着
- `EnableAcetiveProbing - win.reg`：换回微软默认的探测地址（`www.msftncsi.com` 那几个）
- `EnableAcetiveProbing - disable.reg`：只动 `EnableActiveProbing` 一个值。文件名写的是 disable，里面写的是 1，等于把探测开回来，别拿反了
- `NCSI.reg`：微软默认那套全量导一遍，`EnableActiveProbing` 是 1
- `EnableAcetiveProbing - ali.reg`：IPv4 探测还是微软的，IPv6 换成了阿里 DNS（`idns.alidns.com`）

## 怎么用

`.reg` 双击合并，需要管理员；cmd 用管理员运行。改完可以重启 `NlaSvc` 服务，或者直接重启电脑。导之前最好把原来的值记一下，或者先导出备份。
