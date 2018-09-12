Welcome to the VirtualAPK wiki!

此demo 为Virtual 接入demo，包含两个插件。

Host 为宿主 APK Demo 为插件1 DemoB 为插件2

运行步骤： 1.安装 Host 2.将Demo ，DemoB放在 getExternalStorageDirectory()+"/Download/" 下 3.运行 Host 即可

注意事项：Demo，DemoB 需要用gradle 命令 ./gradlew assemblePlugin 构建 构建后包放在 app\build\outputs\plugin\release 目录下

构建失败等一般问题可以看此博客 https://blog.csdn.net/a31081314/article/details/82661009 或联系 QQ 781217278