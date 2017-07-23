Welcome to the backupswftp wiki!

[2017-06-29]:
backupsw-ftp
1. bug修复：文件名乱码问题；
2. ftp 遗漏问题修复；


[2017-05-26]:
备份switchers的升级和补丁程序

[2017-05-22]:
backupsw2ftp
备份交换机的startup-config文件，目标文件到ftp【】保存为相应文件，
1. 省去了打开tftp程序；
2. 保存startup时，修改的ip ftp不必修改回去，利用生成的username, password暂存在running-config的缘故；
3. 修改ini文件即可得到相应的保存文件；
4. 访问URL后，点击备份txt文件即可打开；