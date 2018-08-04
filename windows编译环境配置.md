## 依赖

- Microsoft Visual Studio 2017
- Qt Creator 4.7.0 Based on Qt 5.11.1 (MSVC 2015, 32 bit)
- opencv (3.0.0 ~ 3.4.0) installed to `C:/opencv_3.0/`

## 过程

1. 下载本项目到任意路径，用Qt Creator打开其中的`.pro`文件，然后选择`Desktop Qt 5.11.1 MSVC2017 64bit`作为编译器。

2. 更改项目设置中的编辑器设置，由`全局设置`改为`自定义设置`后，修改`文件编码`中的`UTF-8 BOM`，由`目前存在了则保留`改为`如果编码是UTF-8则添加`。

3. 然后将构建配置由`Debug`改为`Release`。

4. 点击`构建项目`。

5. 从项目文件夹中找到编译出来的`HardhatSystem.exe`文件，拷贝到另一个全新文件夹下，用命令行进入该文件夹，输入：
```shell
/d/Qt/5.11.1/msvc2017_64/bin/windeployqt.exe HardhatSystem.exe --qmldir /d/Qt/5.11.1/msvc2017_64/qml/ 
```
其中的路径替换为本机Qt的安装路径。

6. 将以下几个文件拷贝到该文件夹下：
- `yolo_cpp_dll.dll`
- `yolov3-headhat.cfg`
- `yolov3-headhat_final.weights`
- `C:\opencv_3.0\opencv\build\bin\opencv_ffmpeg340_64.dll`
- `C:\opencv_3.0\opencv\build\x64\vc14\bin\opencv_world340.dll`

7. 打开`HardhatSystem.exe`。

## TROUBLESHOOOTING

### 缺失`pthreadVC2.dll`
这个库的x64版本存在于`C:\Windows\System32\`，x86版本存在于`C:\Windows\SysWOW64\`。
可以从网上下载，放到对应的目录。