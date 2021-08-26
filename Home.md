# 专为 Redmi 10X 5G 打造的 PixelExperience Plus 11

***

## 安装步骤
1. 首先通过小米官方[解锁设备](https://www.miui.com/unlock/)
2. 在[MIUI官网](https://www.miui.com/download-366.html#543)下载最新**MIUI稳定版**卡刷包并刷入
3. 下载以下文件
    >  [PixelExperience Plus 11 刷机包](https://github.com/xjl12/android_device_xiaomi_atom/releases)  
     >  [刷机包备用地址](https://pan.baidu.com/s/1m2kdz9o0fy03_m9y2QXsjA) （密码：juc8）  
    > [OrangeFox](https://github.com/ymdzq/OFRP-device_xiaomi_bomb/releases)或可用的Android 11 TWRP Recovery 镜像  
4. 在Bootloader下刷入TWRP或者OrangeFox
5. 重启至Recovery模式，若Data分区已加密则应该格式化Data分区，若未加密只需清除/data而无需清除/data/media
6. 直接刷入PixelExperience Plus 11刷机包（底包为**MIUI开发版**还需再刷入miui-developing-version-boot-with-magisk.img至Boot分区） 
7. 重启手机，纵享丝滑！

## 正常工作
指纹（支持息屏指纹）、VoLTE、自动亮度、WiFi、3.5mm耳机孔、5G SA、短信、通话、蓝牙耳机

##  已知问题
* 蓝牙地址不正确
* 相机后置摄像头最高像素12MP且后置摄像头录像模式噪点严重
* TEE无法正常工作，不支持支付宝、微信指纹和人脸识别
* 5G网络下不能开启VoLTE，否则会出现无法打电话、发短信的情况

## 注意事项
* 默认桌面为[Lawnchair](https://github.com/LawnchairLauncher/lawnchair) 
* 若当前网络受限，建议开机设置时不要连接Wifi，选择在离线状态下完成设置
* 若发现WiFi无法使用，请将miui-developing-version-boot-with-magisk.img刷写至Boot分区