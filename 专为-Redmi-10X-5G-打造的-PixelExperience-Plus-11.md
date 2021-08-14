# 安装步骤
1. 首先通过小米官方[解锁设备](https://www.miui.com/unlock/)
2. 在[MIUI官网](https://www.miui.com/download-366.html#543)下载最新稳定版刷机包并刷入
3. 下载以下文件
    >  [PixelExperience Plus 11 刷机包](https://github.com/xjl12/android_device_xiaomi_atom/releases)  
    >  [OrangeFox](https://github.com/ymdzq/OFRP-device_xiaomi_bomb/releases)或TWRP Recovery 镜像  
    >  [Magisk](https://github.com/topjohnwu/Magisk/releases)刷入包
4. 在Bootloader下刷入TWRP或者OrangeFox
5. 重启至Recovery模式，若Data分区已加密则应该格式化Data分区，若未加密只需清除/data而无需清除/data/media
6. 依次刷入PixelExperience Plus 11，Magisk （底包为**MIUI开发版**还需再刷入miui-developing-version-boot-with-magisk.img至Boot分区）
7. 重启进入系统后打开面具刷入fingerfix-magisk-module.zip再重启即可启用指纹

# 正常工作
指纹、VoLTE、亮度、WiFi、3.5mm耳机孔、5G SA、收发短信、通话

# 已知问题
* 蓝牙地址不正确
* 相机后置摄像头最高像素12MP
* 不支持息屏指纹
* TEE无法正常工作，不支持支付宝、微信指纹和人脸识别
* 5G网络下无法使用VoLTE

# 注意
默认桌面为[Lawnchair](https://github.com/LawnchairLauncher/lawnchair)