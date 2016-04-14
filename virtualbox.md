#virtualbox中无法启用usb设备 
1、使用环境
os： ubuntu 12.04 alternate
vb： virtualbox 4.1.12
Oracle VM Pack
2、问题说明
在虚拟机setting中的usb设置中虽然可以增加usb filter contrallor，但是无法选择具体宿主机上的usb设备，因而无法在虚拟机中使用usb设备
3、问题分析
主要是使用usb设备的权限需要用到管理员，而登录用户一般没哟管理员权限，具体测试可以是哦用如下：
sudo VBoxManage list usbhost
列出宿主机上的所有usb设备
4、解决方法
4.1、简单方法使用管理员启动virtualbox即可了，比如sudo virtualbox& 即可，缺点是需要命令行启动，后台运行，不是很直观、舒服
4.2、一劳永逸型
4.2.1、增加用户组（usbfs)
sudo groupadd usbfs 
4.2.2、将当前用户加入此租
sudo adduser $USER usbfs 
4.2.3、确认group的id
gedit /etc/group，查看其中usbfs的id，记录（比如1001）
4.2.4、修改fstab文件
sudo gedit /etc/fstab，增加如下一行；
none /proc/bus/usb usbfs devgid=1001,devmode=664 0 0
注意devgid=1001中的1001要改成你刚在group中查到的usbfs组的ID。保存文件。
4.2.5、重新启动ubuntu即可