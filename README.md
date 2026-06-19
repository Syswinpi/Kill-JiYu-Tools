# Kill-JiYu-Tools

一个不先进但够用的“极域助手”

## 注意事项
- 不能在有机房管理助手的情况下运行
- 如果把Kill JiYu Tools放在移动存储上检测极域功能将会被禁用

## 使用方法

### 功能及原理
#### 检测按钮
 当你按下第一个按钮，他会执行如下命令
 ```
cmd /c tasklist /fi imagename eq StudentMain.exe  >  （运行目录）\检查结果
 ```
#### 解控按钮
 当你按下第二个按钮，他会执行如下命令
 ```
reg delete “HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\StudentMain.exe” /f
 ```
#### 开控按钮
 当你按下第三个按钮，他会执行如下两个命令
 ```
reg add “HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\StudentMain.exe” /v debugger /t REG_SZ /d “akisuydgweygyd.exe”  /f
 ```
 ```
taskkill /im StudentMain.exe /f
 ```
 #### 屏蔽开关机按钮
 当你按下第四个按钮，他会执行如下命令
 ```
reg add ”  “HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\Shutdown.exe” /v debugger /t REG_SZ /d “akisuydgweygyd.exe”  /f
 ```
  #### 解除开关机按钮
 当你按下第五个按钮，他会执行如下命令
 ```
reg delete “HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\Shutdown.exe”  /f
 ```
