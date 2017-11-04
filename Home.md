为了避免在windows下打包在linux下运行出现“ No such file or directory”的问题，在119.29.18.186服务器安装了**dos2unix**，通过dos2unix实现windows下的sh文件转码成linux下的sh格式。
执行命令如下：`dos2unix /app/mpush-0.8.0/bin/*.sh`

参考知识库：[http://192.168.80.12/webdoc/view/Pub4028d08c5da8f4cd015f84904fb700c1.html](http://192.168.80.12/webdoc/view/Pub4028d08c5da8f4cd015f84904fb700c1.html)
