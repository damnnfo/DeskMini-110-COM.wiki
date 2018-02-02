Deskmini 110的BIOS ROM是8MB的，结构是Flash_Descriptor_region 4KB + GbE_region 8KB + ME_region 1.9XMB + BIOS_region 6MB。

![1](https://files.homepagemodules.de/b602300/secure/ZjQzITlXdC8xeTZSNS44Y3A0MiE0VzQvMnkzUm4uN2NfNG0hRldRL0F5SlJELmFjZzQistgleich.png/0ed3c1404bb838d42685a990b3eb158b/5a59568c/ae9b8a.png)

UEFI 全称为 unified extensible firmware interface（统一可扩展固件接口）

1）        MMTool_V5.02.0024，网友jjxaker分享的2017年版本，MMTool_V5.02.0024_Win10是替换雅黑字体让软件界面完整显示的版本
![](http://i67.tinypic.com/9sctvq.png)

2）        UEFITool_0.22.1，图形化的BIOS编辑工具，目前UEFITool New Engine更适合查看和提取  

3）        Intel® Binary Modification Program 2.67e PV—官方的二进制修改工具

4）        VBIOS_and_BSF.7z—各版本的VBIOS data和对应的脚本文件

5）        MicroCode微码—这里通用，例如06E3 Sky lake、06E9 Kaby lake、06EB Coffee lake
           可用CPU-Z查看，6代表系列、E代表型号、9代表步进

6）        UEFI GOP(Graphic Output Protocol)，图形输出协议驱动程序，这里通用

7）        VBIOS视频BIOS，Intel核显会用到，不同型号主板不通用（例如集成显卡的输出接口不同）

8）        Intel Management Engine(Intel ME)英特尔管理引擎，100/200系主板的ME固件版本都是v11.x；这里推荐的ME版本是11.6~11.7。

9）        AFUWIN，AMI官方的BIOS刷新工具，可以在Windows下备份或刷写BIOS，建议新手用。
          https://ami.com/ami_downloads/Aptio_V_AMI_Firmware_Update_Utility.zip

10）       Intel Flash Programming Tool（FPT），英特尔出品的general SPI software flasher，AFU刷不了的时候可以用FPT。