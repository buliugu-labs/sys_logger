# sys_logger 系统黑匣子

KernelSU 模块 · Android 低层遥测黑匣子 · **署名: buliugu-labs × Qwen4-35B**

> 📦 收录于 [rooted-modules](https://github.com/buliugu-labs/rooted-modules) —— Android root 模块合集索引

由 `charge_logger`（v1.4 电池日志记录器）原地演进；因形态分岔较大，**版本号重置为 1.0 并独立成仓**；模块 ID 仍为 `charge_logger`（设备端路径兼容）。

兄弟仓库: [kernelsu-battery-care](https://github.com/buliugu-labs/kernelsu-battery-care)（charge_power_limit / rogue_killer）。

## 能力

- **双层遥测** → `/data/adb/blackbox.jsonl`（JSONL，轮转 8MB×3）
  - **快档**（默认 5s，纯 sysfs/proc 零 dumpsys）: CPU 占用+loadavg、内存+zram 压缩账本、GPU busy%+频率（kgsl）、热区（cpu/gpu/skin）、电池全套（cap/tmp/ibat/vbat/fcc/utype/ccl/rt/fcm/uvbus/iusb）
  - **中档**（默认 30s，dumpsys 系）: 亮灭屏、旋转、前台窗口、WiFi 七件套（RSSI/链路速率/频段/SSID/收发/重传/丢包）、蜂窝原始串、环境光（可选）
  - **事件档**: boot、前台切换、dropbox 新崩溃/ANR/WTF（滤噪音）
- **手风琴 WebUI**（纯黑/纯白双主题）: 黑匣子 / CPU / GPU / 电池 / 软件 Debug / 信号 / 告警 / 通用；实时读数 + 火花线历史；记录开关、全选、JSONL 浏览器
- **v1.4 遗产原样保留**: `/data/adb/charge_logger.log` 电池日志 + 阈值告警 + wake_lock + WebUI 桥（旧分析脚本兼容）
- **双机兼容**: 无卡机 `cell=null`，插卡后中档自动变真值

## 配置 `/data/adb/modules/charge_logger/blackbox.conf`

| 键 | 默认 | 说明 |
|---|---|---|
| `BB` | 1 | 总开关（0=只跑电池日志，不写 JSONL） |
| `BB_FAST` / `BB_MED` | 5 / 30 | 快档 / 中档采样间隔（秒） |
| `BB_MODS` | cpu,mem,gpu,therm,batt,wake,rot,focus,wifi,cell | 采样模块清单（逗号分隔，删谁停谁） |
| `BB_EVENTS` | boot,focus,dropbox | 事件清单 |
| `BB_MB` / `BB_KEEP` | 8 / 3 | JSONL 单文件上限（MB）× 保留份数 |
| `BB_LIGHT` | 0 | 环境光 lux（姿态相关，默认关） |

## JSONL 样例

```json
{"ts":1798212106,"dt":"2026-12-25 23:21:46","tier":"fast","cpu":{"pct":7.1,"l1":0.93},"mem":{"total_mb":11190,"avail_mb":2748,"zram_orig_mb":877},"gpu":{"busy":0,"mhz":220},"therm":{"cpu":28.1},"batt":{"cap":100,"tmp":249,"ibat":7000,"vbat":4381000,"utype":"USB","ccl":0,"rt":"SDP"}}
{"ts":1798212120,"dt":"...","tier":"med","wake":"Asleep","rot":0,"focus":"com.x","wifi":{"rssi":-46,"mbps":2401,"freq":5220,"ssid":"..."},"cell":"..."}
{"ts":1798212130,"dt":"...","ev":"focus","pkg":"com.y","prev":"com.x"}
{"ts":1798212140,"dt":"...","ev":"db","tag":"data_app_anr","type":"...","size":12345}
{"ts":1798212150,"dt":"...","ev":"boot","ver":"1.0","up":39411}
```

缺失字段一律 `null`；快档按模块配置裁剪。

## 安装

1. KernelSU 管理器刷入 `sys_logger-v1.0.zip`（或手动拷贝各文件到 `/data/adb/modules/charge_logger/`）；
2. 手动安装的文件需 `chcon u:object_r:system_file:s0`；
3. 重启或手动拉起服务；WebUI 从管理器模块页打开（需 KernelSU 桥）。

## 导出

```sh
adb pull /data/adb/blackbox.jsonl      # 含 .1~.3 轮转份
```

任意 JSONL 工具解析；WebUI 内置尾部浏览器（点行展开原始 JSON）。

## 许可与署名

AGPL-3.0（见 LICENSE）。署名: **buliugu-labs × Qwen4-35B** —— 需求灵魂与验收: buliugu-labs；双手与键盘: Qwen4-35B。
