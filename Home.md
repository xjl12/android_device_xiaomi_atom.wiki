# 专为 Redmi 10X 5G 打造的 PixelExperience Plus 11

***

## 感谢
致敬本项目的[上游项目](https://github.com/Project-Cezanne/android_device_xiaomi_cezanne)中各位前辈的工作     
感谢以下网友的[资助](https://xjl12.gitee.io)😘
| 支付宝 | 微信  |
| --- | --- |
|  **宇  |  C*. |
|  **芳  |  A*l |


## 线刷安装步骤
1. 首先备份数据并通过小米官方[解锁设备](https://www.miui.com/unlock/)     
2. 刷入MIUI开发板底包（[推荐版本](https://bigota.d.miui.com/22.1.19/miui_ATOM_22.1.19_87c2a4d62e_11.0.zip)）    
3. [下载](https://pan.baidu.com/s/1m2kdz9o0fy03_m9y2QXsjA)`PEP11_1.4_线刷包.7z`（密码：juc8）     
4. 解压并核对MD5，运行flash.bat（请确保您的电脑装有fastboot 30.0以上版本）
5. 按照提示一步步操作即可

## 卡刷安装步骤
1. 首先备份数据并通过小米官方[解锁设备](https://www.miui.com/unlock/)
2. 下载以下文件
    > [MIUI开发版](https://bigota.d.miui.com/22.1.19/miui_ATOM_22.1.19_87c2a4d62e_11.0.zip)   
    >  [PixelExperience Plus 11 刷机包](https://github.com/xjl12/android_device_xiaomi_atom/releases)   
    > [OrangeFox](https://github.com/ymdzq/OFRP-device_xiaomi_bomb/releases)或其他可用的Android 11 TWRP Recovery 镜像  
    > vbmeta 镜像    
    > 本教程所有文件均备份至[百度网盘](https://pan.baidu.com/s/1m2kdz9o0fy03_m9y2QXsjA)（密码：juc8）
3. 在Bootloader下刷入TWRP或者OrangeFox，同时电脑输入以下命令禁用vbmeta验证：

   ```fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img```

4. 重启至Recovery模式，若Data分区已加密或不清楚状况则格式化Data分区，若未加密只需清除/data而无需清除/data/media
5. 刷入[MIUI开发版](https://bigota.d.miui.com/22.1.19/miui_ATOM_22.1.19_87c2a4d62e_11.0.zip)
6. 刷入PixelExperience Plus 11刷机包 
7. **禁用Data分区加密**     
    > 部分MIUI官改已经禁用了强制加密，无需此步      
    > 也可以刷入我改好的镜像`super.img`，bootloader下输入`fastboot flash super super.img`           
    > 禁用Data加密的方法很多，下面只介绍其中一种     
    > Recovery下电脑连接手机，键入以下命令([橙狐Rec](https://github.com/ymdzq/OFRP-device_xiaomi_bomb/releases)测试通过)   
    > `adb shell`    
    > `mount /dev/block/dm-1 /vendor`    
    > `busybox vi /vendor/etc/fstab.mt6873`     
    > 修改第23行行尾附近`fileencryption`改为`encryptable`  
    > 以同样的方法修改/vendor/etc/fstab.emmc
    >> 如果文件不存在，打开一片空白，执行：     
           `umount /vendor ; mount /dev/block/dm-2 /vendor ; busybox vi /vendor/etc/fstab.mt6873`           
    >> 提示：VI编辑器具体使用请百度，按i进入编辑，编辑完成后按ESC退出编辑模式，再输入:wq回车保存退出   
8. 重启至bootloader模式，输入命令：
   ```
   fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
   fastboot reboot
   ```

## 升级步骤

升级无需清除数据，从上述第五步执行

## 安装MIUI双系统

安装Magisk 23.0 ，下载或制作dsu.zip存放至内置存储的根目录(/sdcard/dsu.zip)，在开发者选项中点击DSU Loader即可安装官方MIUI开发版为第二系统.

## 正常工作
指纹（支持息屏指纹和指纹支付）、VoLTE、自动亮度、WiFi、3.5mm耳机孔、5G SA、短信、通话、蓝牙

##  已知问题
* 相机后置摄像头最高像素12MP且后置摄像头录像模式噪点严重
* 指纹识别会有轻度闪烁，不影响正常使用
* 缺少联发科显示库，部分界面屏幕会闪烁
* 部分特殊号码无法发送短信，如电信10001

## 注意事项
* 相机可以使用[MIUI相机](https://camera.aeonax.com/)或Google相机，请自行搜索下载
* 默认桌面为[Lawnchair](https://github.com/LawnchairLauncher/lawnchair)，使用其他桌面请安装相应桌面的Magisk模块
* 若当前网络受限，建议开机设置时不要连接Wifi，选择在离线状态下完成设置
* 若反复重启卡Redmi，请在Bootloader下禁用vbmeta验证
* 若卡开机动画，请禁用Data强制加密并格式化Data分区
* 若反复重启进Recovery，请禁用Data分区强制加密
* SELinux为permissive模式

## 安装部分MIUI优质软件
* 首先安装Magisk模块[MiuiCore](https://github.com/reiryuki/Miui-Core-Magisk-Module)
* [MIUI相机](https://www.pling.com/p/1321115#files-panel)
* [MIUI桌面](https://github.com/reiryuki/Miui-Home-Magisk-Module)
* [MIUI相册](https://github.com/reiryuki/Miui-Gallery-Magisk-Module)
* [MIUI录屏](https://github.com/reiryuki/Miui-Screen-Recorder-Magisk-Module)

## DSU包制作方法

1. 下载MIUI开发版卡刷包，从中解压出system.new.dat.br、system.transfer.list、product.new.dat.br、product.transfer.list
2. 运行以下命令
```
brotli -d system.new.dat.br
brotli -d product.new.dat.br
python sdat2img.py system.transfer.list system.new.dat system_root.img
python sdat2img.py product.transfer.list product.new.dat product.img
zip dsu.zip system_root.img product.img
```
> 注意：Magisk 24以上版本及未安装Magisk的用户在制作DSU包时，要将system_root.img 改名为system.img

## 郑重声明
**刷机有风险，由此造成的损失与作者无关。本项目为免费项目，未组建任何QQ微信群聊，系统发布及讨论渠道为[GitHub](https://github.com/xjl12/android_device_xiaomi_atom/releases)以及[酷安](https://www.coolapk.com/u/597475)，如需在本系统基础上二次改造，请与我联系！(xiao-xjle@outlook.com)**
