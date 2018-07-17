系统：Raspbin

打开目录：

cd /etc/network

找到interfaces文件，并用vi对其编辑

vi interfaces


参考如下代码：
```
`# interfaces(5) file used by ifup(8) and ifdown(8)`
`# Please note that this file is written to be used with dhcpcd`
`# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'`
`# Include files from /etc/network/interfaces.d:`
`source-directory /etc/network/interfaces.d`
`auto lo`
`iface lo inet loopback`
`iface eth0 inet dhcp`
`auto wlan0`
`iface wlan0 inet dhcp`
        `wpa-ssid "walkghost"`
        `wpa-psk "walkghost"`
```

重启！！

terminal input:

sudo reboot

可以查看本地IP地址
terminal input:

hostname -I 

测试是否可以访问局域网资源
terminal inpu:

ping 192.168.1.1
