1） 用AMIBCP64_5.02打开H11STXC7.30 BIOS ROM，在Setup Configuration选项卡里
Advanced→PCH-FW Configuration→Firwmware Update Configuration下查看Me FW Image Re-Flash，
但该项无法在BIOS里查看修改，被华擎隐藏了。

2） 用UEFITool打开H11STXC7.30，Ctrl+F搜索文本re-flash，
返回查询结果点击选中，右键Extract body…，另存为Section_PE32_image_Setup_Setup_body.efi

3） 用IRFExtractor打开Section_PE32_image_Setup_Setup_body.efi提前文本Section_PE32_image_Setup_Setup_body IFR.txt

4） 用文本编辑器打开Section_PE32_image_Setup_Setup_body IFR.txt，查找re-flash
返回结果如下

`0x27BB1 	Form: Firmware Update Configuration, FormId: 0x2728 {01 86 28 27 E1 03}
0x27BB7 		Gray Out If {19 82}
0x27BB9 			QuestionId: 0x997 equals value 0x1 {12 06 97 09 01 00}
0x27BBF 			One Of: Me FW Image Re-Flash, VarStoreInfo (VarOffset/VarName): 0x28, VarStore: 0x1, QuestionId: 0x11D, Size: 1, Min: 0x0, Max 0x1, Step: 0x0 {05 91 E3 03 E4 03 1D 01 01 00 28 00 10 10 00 01 00}
0x27BD0 				One Of Option: Disabled, Value (8 bit): 0x0 (default) {09 07 04 00 30 00 00}
0x27BD7 				One Of Option: Enabled, Value (8 bit): 0x1 {09 07 03 00 00 00 01}
0x27BDE 			End One Of {29 02}
0x27BE0 			Suppress If {0A 82}
0x27BE2 				QuestionId: 0xA05 equals value 0x3 {12 86 05 0A 03 00}
0x27BE8 					Not {17 02}
0x27BEA 				End {29 02}
0x27BEC 				One Of: Local FW Update, VarStoreInfo (VarOffset/VarName): 0x29, VarStore: 0x1, QuestionId: 0x11E, Size: 1, Min: 0x0, Max 0x1, Step: 0x0 {05 91 E5 03 E6 03 1E 01 01 00 29 00 10 10 00 01 00}
0x27BFD 					One Of Option: Disabled, Value (8 bit): 0x0 {09 07 04 00 00 00 00}
0x27C04 					One Of Option: Enabled, Value (8 bit): 0x1 (default) {09 07 03 00 30 00 01}
0x27C0B 				End One Of {29 02}`  
其中One Of: Me FW Image Re-Flash, VarStoreInfo (VarOffset/VarName): 0x28，0x28就是我们要修改的地址，默认值0x0禁用，0x1是启用

5） 下载网盘里的efi boot (grub)，解压缩放在U盘根目录下(\efi\boot\bootx64.efi)，重启电脑进入grub：
输入命令setup_var 0x28，返回值是0X00，即默认禁用Me FW Image Re-Flash；
输入命令setup_var 0x28，返回值是0X00，即默认启用Local FW Update；

然后输入命令setup_var 0x28 0x01和setup_var 0x29 0x01启用Me FW Image Re-Flash；注意单独输入命令setup_var 0x28 0x01是不行的。

exit后进入系统，管理员运行Intel Flash Programming Tool，输入fptw64 -d me.bin -me尝试导出me region，成功的话说明me region解锁成功。

6） 用UEFITool打开H11STXC7.20 BIOS，Intel image→ME region右键Extract as is...，另存11.6版的ME region --me_fix.bin，注意检查大小是1.98M的。

7） 打开FPT，输入fptw64 -me -f me_fix.bin，重启

8） 进入grub，输入命令setup_var 0x28 0x00，禁用Me FW Image Re-Flash，修改后可以用setup_var 0x28查看值是否是0x00即禁用


至此，ME降级完成，进入windows后可以用MEInfo和MEManuf检查ME的运行状态。
命令分别是“MEInfoWin64 -verbose”和“MEManufWin64 -verbose”

x） 重启，打开FPT，输入fptw64 -greset重置ME ？