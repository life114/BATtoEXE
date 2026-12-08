# BATtoEXE

把 .bat / .cmd 打包成独立 .exe。图形界面，零 Python 依赖（调用 Windows 自带 csc.exe），
支持批量、自定义图标、控制台/无黑框两种目标、隐藏 cmd 输出、中英双语。

## 原理

读 bat 原始字节 -> Base64 -> 塞进 C# 模板 -> csc 编译成 exe。
exe 运行时还原临时 bat、用 cmd /c 执行（在 exe 同目录，相对路径正确）、退出后清理。
生成的 exe 是正常 .NET 程序，目标机器无需装 Python（.NET 4.x Windows 自带）。

## 用法

1. 双击 BATtoEXE.exe
2. 待打包 BAT：【添加文件】多选 / 【添加文件夹】批量导入
3. 输出目录：留空=各 bat 同目录
4. 程序标题 / 图标(.ico)：可选
5. 目标类型：控制台 exe(默认，能看到输出) / 窗口 exe(无黑框)
6. 隐藏 cmd 输出：勾选则不显示 echo
7. 【开始打包】-> 进度 + 日志
8. 右下角【English】切中英，选择会记住

## 文件

BATtoEXE.exe     图形程序（内嵌 bat_template.cs，单文件即跑）
BatPack.cs       GUI 源码
bat_template.cs  运行时 C# 模板（Base64 占位）
app.ico          程序图标

## 重新编译

csc /target:winexe /out:BATtoEXE.exe /win32icon:app.ico /resource:app.ico,app.ico /resource:bat_template.cs,bat_template.cs /r:System.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll BatPack.cs

## 许可

MIT。
