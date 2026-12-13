# 脑控轮椅 · 脑电信号解析与轮椅控制

用 SSVEP 脑电信号驱动轮椅：注视不同频率的闪烁方块 → 解码出五类指令（前进 / 后退 / 左转 / 右转 / 停止）→ 通过 UDP 下发给虚拟轮椅。

课程项目 1105 结题交付。5 人小组，全部大一。**没有真实采集硬件**：在线用 App 模拟信号源，离线用 OpenBMI 公开数据集验证算法。

## 仓库结构

```
app/              Android 上位机（B 端）：收脑电帧、FBCCA 解码、下发控制指令
Assets/           Unity 虚拟轮椅工程：场景、轮椅模型、UDP 接收与运动控制
host-app/         网页版 3D 虚拟轮椅（Three.js），作为演示备份方案
Tools/            离线校验脚本（FFT / PSD / CCA）
docs/             需求、提案、技术设计文档
```

三套东西各自独立可跑，互不依赖，对应 PPT 里的「三端一条链」。

## 各端代码在哪

| 端 | 目录 / 分支 | 负责账号 |
|---|---|---|
| A 端（脑电信号发送、波形频谱） | 分支 `feature/a-app-eeg-waveform` | `XUZihan115` |
| B 端（上位机解码与指令） | `app/` | `XUZihan115`、`Monte-Cristo-1016` |
| B 端整包交付（v0.4.4） | 分支 `feature/b-app-stage3`、`codex/b-app-0.4.4` | `闇桜` |
| C 端（Unity 虚拟轮椅） | `Assets/` | `ltriaA` |
| 网页 3D 与建模 | `host-app/`、分支 `LiaoHanwei` | `DawidLiao` |

## 五人分工

| 端位 | 账号 | 负责 |
|---|---|---|
| UI 设计 | `Monte-Cristo-1016` | 三页界面、视觉与交互、状态反馈 |
| 场景建模 | `DawidLiao` | 轮椅模型、场景资产、网页 3D |
| A 端 | `XUZihan115` | SSVEP 刺激、波形频谱、UDP 发帧 |
| B 端 | `闇桜` | 收帧判定、双模式、急停、看门狗 |
| C 端 | `ltriaA` | Unity 虚拟轮椅、指令租期、接管 |

## 关于提交历史

`main` 上呈现的是最终整合版本：`app/`、`Assets/`、`host-app/` 三个工程分别从各自分支合并进来；同名目录（多条分支的 `app/`）以最终版本为准，其余实现保留在原分支，可随时切换查阅。

各功能分支于 2026-12-13 全部归档至 `main` 历史，提交记录可按作者完整追溯。

## 协议与运行

- 端口：`9000` 收脑电帧（A 端 → B 端），`9001` 发指令（B 端 → C 端）
- 端到端延迟目标 ≤ 200 ms；急停响应 ≤ 500 ms
- 帧格式、五指令编码、安全机制详见 `docs/technical-design-BrainchairAPP.md`
- Android 端 `minSdk 24`，Kotlin 实现；Unity 端接收 UDP 指令驱动轮椅移动
