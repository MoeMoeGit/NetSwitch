# UI

PyQt6 浅色界面，颜色、字体、控件与菜单 QSS 统一在 ui_style.py；MENU_QSS/COMMON_QSS 共享 _MENU_RULES。主窗口、方案弹窗、设置和托盘保持相同状态色。

所有网络探测/写入置于后台线程；激活失败须同时更新主界面与托盘。窗口恢复需 showNormal；多屏位置需保证标题栏可见。截图不能替代 Windows 字体和真实桌面验收。
