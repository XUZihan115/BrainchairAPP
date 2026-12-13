# 脑控轮椅 · 脑电信号解析与轮椅控制

用 SSVEP 脑电信号驱动轮椅：注视不同频率的闪烁方块 → 解码出五类指令（前进 / 后退 / 左转 / 右转 / 停止）→ 通过 UDP 下发给虚拟轮椅。

课程项目 1105 结题交付。5 人小组，全部大一。**没有真实采集硬件**：在线用 App 模拟信号源，离线用 OpenBMI 公开数据集验证算法。

## 仓库结构

```
app/                 A 端：脑电信号发送 App（com.fifteen.eegsender）
                     生成五指令 SSVEP 信号、波形与频谱可视化、按 9000 端口发帧
apps/b-app/          B 端：上位机接收器（com.yourteam.brainchair.receiver）
                     收帧、FBCCA 解码、判决、按 9001 端口下发控制指令、急停与看门狗
Assets/              C 端：Unity 虚拟轮椅工程（场景、轮椅模型、UDP 接收与运动控制）
host-app/            网页版 3D 虚拟轮椅（Three.js），演示备份方案
Tools/               离线校验脚本（FFT / PSD / CCA）
docs/                需求、提案、技术设计文档
```

## 数据流

```
app/ (A 端)  --9000 脑电帧-->  apps/b-app/ (B 端)  --9001 指令-->  Assets/ (C 端) 或 host-app/
                  ▲                                                    │
                  └──────────────── 状态回显 ──────────────────────────┘
```

## 五人分工

| 端位 | 账号 | 负责 | 代码位置 |
|---|---|---|---|
| UI 设计 | `Monte-Cristo-1016` | 三页界面、视觉与交互、状态反馈 | `app/src/main/res/`、`MainActivity.kt` |
| 场景建模 | `DawidLiao` | 轮椅模型、场景资产、网页 3D | `host-app/` |
| A 端 | `XUZihan115` | SSVEP 刺激、波形频谱、UDP 发帧 | `app/` |
| B 端 | `闇桜` | 收帧判定、双模式、急停、看门狗 | `apps/b-app/` |
| C 端 | `ltriaA` | Unity 虚拟轮椅、指令租期、接管 | `Assets/` |

## 关于提交历史

`main` 上呈现的是最终整合版本：四个工程目录分别从各自的功能分支合并进来，取各分支的最终版本。其余实现与打包产物保留在原分支，可随时切换查阅。

各功能分支于 2026-12-13 全部归档至 `main` 历史，提交记录可按作者完整追溯。

## 协议与运行

- 端口：`9000` 收脑电帧（A 端 → B 端），`9001` 发指令（B 端 → C 端）
- 端到端延迟目标 ≤ 200 ms；急停响应 ≤ 500 ms
- 帧格式、五指令编码、安全机制详见 `docs/technical-design-BrainchairAPP.md`
- Android 端 `minSdk 24`，Kotlin 实现；Unity 端接收 UDP 指令驱动轮椅移动
