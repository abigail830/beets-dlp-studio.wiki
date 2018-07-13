## 1，下载Raspbin img镜像文件
下载地址：
https://www.raspberrypi.org/downloads/raspbian/


这里选择RASPBERRY STRETCH LITE，命令行版本

本实例中下载后解压，会得到一个
2018-06-27-raspbian-stretch-lite.img
的镜像文件

## 2，插入SD卡
现在用读卡器插入SD卡

## 3，用df命令查看当前已挂载的卷
terminal input:

df



## 4，SD找到所对应的卷
根据其名称和大小，判断SD卡的卷名称，在这里是 /dev/disk2s1

## 5，使用diskutil unmount 将对应的卷卸载
terminal input:

sudo diskutil unmount /dev/disk2s1



卸载分区成功

## 6，使用dd命令将镜像文件写入SD机卡
terminal input:

sudo dd bs=4m if=2018-06-27-raspbian-stretch-lite.img of=/dev/rdisk2

注意这里的rdisk2，不是之前的disk2s1
/dev/disk2s1 是分区
/dev/disk2     是块设备
/dev/rdisk2    是原始字符设备



## 7，等待
出现上面类似的信息后，写入成功

## 8，使用diskutil unmountDisk 卸载卷

terminal input:

diskutil unmountDisk /dev/disk2



## 9，拔出SD卡
这动作非常简单而又潇洒。

现在可以把SD卡，插进Raspberry Pi 3里启动系统了。