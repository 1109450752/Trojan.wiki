免杀powershell 绕过
小白看了各种大佬做的免杀文章感觉太神奇了，于是自己也做了一个………….有点low，Don't laugh at me！
本次实验用到了，如下工具：
一台公网VPS（这可以打击公网的个人机了）
frp（端口转发）
venom（制作powershell）
Invoke-Obfuscation（加密powershell）
docker部署tomcat服务（存放恶意代码）
Easy CHM（触发命令执行）

