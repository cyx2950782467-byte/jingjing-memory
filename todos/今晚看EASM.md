# 待办：今晚（2026-12-15 20:00 下班后）看 all 里的 CAD 文件

陈 2026-12-15 说：「**晚上看，待办**」——指电脑桌面 `all` 文件夹里的 CAD 文件
（EASM 等）留到晚上再细看。

## 现状
- `all` 已用 SSH 从电脑拉到手机：`/sdcard/Download/all`（987 个文件，1.6 GB）；
  电脑原件在 `C:\Users\ZhuanZ\Desktop\all`。上手工传回电脑的待办仍未做。
- 已看过一个：`00-MTD-966 P3熔断器下壳体螺母埋入方案.easm`（注塑模内埋螺母自动化方案：
  三菱 RH-6CH 六轴机械手 ×2、公模/母模埋入治具/定位/模内螺母顶出/产品取出、振动盘、
  切料机构、安全门锁、配电板）。
  STEP 里读出 242 条产品记录 / 183 种零件；配套 `中停融螺母模板.zip` 的 IO 表是
  下压/复位/缓冲电磁阀 + 中停/保压计时的 PLC 模板。
- EASM 本身是 ZIP：里面带 256×192 的 `preview.jpg`，26/27 个 EASM 已提取到 `~/easm_prev/`。
  只有 `A022601052.EASM` 不是 zip（旧格式/坏了）。

## 晚上要做的
1. 看更多 EASM 的预览图 / 决定要不要看具体文件（`~/easm_prev/` 里 26 张）。
2. 看细节得靠电脑上的看图软件：**eDrawings**（`D:\eDrawings\eDrawings.exe`）能开
   EASM（标签页已经能看到 `A022601203.EASM`），但窗口画面没渲染出来，需陈在电脑上确认/手动打开。
   SolidWorks 2023 是**装了一半**（`D:\SOLIDWORKS\SLDWORKS.exe` 能起进程，一直 84 MB 无主窗口，
   COM 连不上，`SldWorks.Application.31` 注册在）——陈说不用等它。
3. 待办：陈下班后把 `/sdcard/Download/all` 传回 dsh 电脑（放哪等陈说）。

## 相关文件（电脑上）
- 已放到电脑 Public 的临时脚本：`C:\Users\Public\sw_open_test.ps1`、`sw_long.ps1`、`edraw.ps1`、
  `shot.ps1`、`run_task2.ps1`、`ev*.ps1`、`diag*.ps1` 等（都是这次调试留下的，可清）。
- SSH 通道：`SshUser@10.205.230.204`（`~/.ssh/id_ed25519`，手机侧封装 `~/rsh.sh`）
