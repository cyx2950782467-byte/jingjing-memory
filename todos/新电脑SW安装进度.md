# 新电脑（聪聪 / 10.205.230.190 / 用户孙聪）装 SolidWorks 2026 进度（12-16 13:00）

## 已做（可验证）
- SSH 通了：`ssh -i ~/.ssh/id_ed25519 孙聪@10.205.230.190`（公钥在 C:\ProgramData\ssh\administrators_authorized_keys + 用户 .ssh，icacls SID 授权）
- 安装源：C:\baidunetdiskdownload\2026\SolidWorks2026\SolidWorks2026\（setup.exe, Crack/）
- Defender 实时监控关了 + 排除目录；防火墙三个 profile 已是关的
- reg 导入 sw2026_network_serials_licensing.reg 成功（序列号进 HKLM\SOFTWARE\SolidWorks\Licenses\Serial Numbers）
- Flexnet 服务：C:\SolidWorks_Flexnet_Server（从 Crack 拷贝），server_install.bat 装好服务；原有问题=许可证 SERVER 行是 this_host，机器名是中文「聪聪」lmgrd 解析不到 → 改成 `SERVER 127.0.0.1 ANY 25734`（原文件备份 sw_d_SSQ.lic.bak），服务 Running
- 安装管理程序：用计划任务 SWRun（交互会话 1，用户 聪聪\孙聪，Highest，跑 C:\Windows\Temp\sw_run.ps1，输出写 C:\Windows\Temp\sw_outNN.txt）驱动 UIA；走完 欢迎→序列号→系统检查警告(14条,下一步)→摘要→产品选择→勾「还显示不属于这些软件包一部分的产品」→OK → 产品从 2 个变成 12 个（含 SOLIDWORKS Design，27GB）→ 返回到摘要 → 现在安装
- 当前：点了「现在安装」后弹出对话框「为 SolidNetWork License (SNL) 服务器指定端口号和服务器名称 … 端口@服务器: 25734@localhost」+ 确定/取消，停在这里，点不了（屏幕锁了，UIA 的 确定 是 Pane 不是 Button，invoke 失败；SendKeys 回车无效）

## 下一步（解锁屏幕后）
1. 在弹窗上点「确定」（25734@localhost）
2. 等安装（27GB，估计 30-60 分钟）— 用 SWRun 任务轮询 sw_run_out 看进度
3. 装完后按 Crack\readme_SSQ.txt：结束 sldworks_fs.exe；删 C:\Program Files\SOLIDWORKS Corp\SOLIDWORKS\netapi32.dll；SOLIDWORKS PDM\StoredProcs.dll 改名 .bak；把 Crack\SOLIDWORKS Corp 覆盖到 C:\Program Files\SOLIDWORKS Corp\；导入 SolidSQUADLoaderEnabler.reg；重启；桌面放快捷方式；验证启动

## 工具
- 本地脚本 ~/sw_run.ps1（带 BOM！PS5.1 读无 BOM 的中文会乱码）scp 到 C:\Windows\Temp\sw_run.ps1，然后 ssh 里 `Start-ScheduledTask -TaskName SWRun`，输出 base64 读回
- 计划任务：New-ScheduledTaskPrincipal -UserId "$env:COMPUTERNAME\$env:USERNAME" -LogonType Interactive -RunLevel Highest（必须带计算机名，否则 0x80070534）
