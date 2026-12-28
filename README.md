# GTA 6 (GTA VI) PC 移植进度追踪 · 中文导航与实测榜

> [English README](./README.en.md) · 实时交互版与电脑配置检测请访问 **[Vice Port Radar (gtavi.111mod.com)](https://gtavi.111mod.com/?lang=zh&utm_source=github&utm_medium=readme)**

本仓库每日自动同步 **Vice Port Radar** 公开观测数据，汇总《GTA 6 (GTA VI)》社区 PC 移植项目的最新进度评分、玩家众测帧率、独立项目档案与 Windows 启动硬性要求。

- **最近同步时间**：2026-12-29 06:52 UTC+8
- **当前收录项目**：179 个社区仓库/构建
- **在线工具直达**：
  - [实时进度榜与任务路线](https://gtavi.111mod.com/?lang=zh&utm_source=github&utm_medium=readme)
  - [我的电脑能跑吗？（在线硬件配置检测）](https://gtavi.111mod.com/can-i-run?lang=zh&utm_source=github&utm_medium=readme)
  - [全部项目档案与 7 天提交活跃度](https://gtavi.111mod.com/porting?lang=zh&utm_source=github&utm_medium=readme)
  - [每日榜单日报与双语技术资讯](https://gtavi.111mod.com/news?lang=zh&utm_source=github&utm_medium=readme)

---

## 一、最新 GTA 6 PC 移植排行榜（Top 12）

| 排名 | 项目 / 构建 | 玩家众测分 | 光追模式 | 参考机估算帧率 | 当前阶段 |
| --- | --- | --- | --- | --- | --- |
| #1 | [**PengVIn**](https://gtavi.111mod.com/projects/radicle.network__z2K8fticzSEZb5PF9YDFk2GHY3V3b?lang=zh&utm_source=github&utm_medium=readme) | 96.1% | 开光追 | 37.8 FPS | playable |
| #2 | [**tequila**](https://gtavi.111mod.com/projects/recompdev__tequila?lang=zh&utm_source=github&utm_medium=readme) | 96.1% | 开光追 | 30.3 FPS | playable |
| #3 | [**Suspect**](https://gtavi.111mod.com/projects/DKSus17__Suspect?lang=zh&utm_source=github&utm_medium=readme) | 95.9% | 开光追 | 28.8 FPS | playable |
| #4 | [**vodka-continued**](https://gtavi.111mod.com/projects/codefloe.com__ClemEsBot1__vodka-continued?lang=zh&utm_source=github&utm_medium=readme) | 95.5% | 开光追 | 30.3 FPS | playable |
| #5 | [**larp-more-better**](https://gtavi.111mod.com/projects/larp-more-better__larp-more-better?lang=zh&utm_source=github&utm_medium=readme) | 95.0% | 开光追 | 29.2 FPS | playable |
| #6 | [**Darner**](https://gtavi.111mod.com/projects/radicle.network__z3ULDktgDAGeQZNxJa1e6gfoNzFzt?lang=zh&utm_source=github&utm_medium=readme) | 94.7% | 开光追 | 30.2 FPS | playable |
| #7 | [**mandy**](https://gtavi.111mod.com/projects/MandyFR__mandy?lang=zh&utm_source=github&utm_medium=readme) | 94.5% | 开光追 | 30.7 FPS | playable |
| #8 | [**victory-bogdy**](https://gtavi.111mod.com/projects/radicle.network__zAcnoYcDAjaT2pVwiEwrtdHZ2DRk?lang=zh&utm_source=github&utm_medium=readme) | 93.4% | 开光追 | 30.9 FPS | playable |
| #9 | [**coroq**](https://gtavi.111mod.com/projects/radicle.network__z4UZCHMaBaq3yLXwHoG1q5DXVQL5U?lang=zh&utm_source=github&utm_medium=readme) | 92.1% | 开光追 | 28.4 FPS | playable |
| #10 | [**vcrr**](https://gtavi.111mod.com/projects/sh4rron__vcrr?lang=zh&utm_source=github&utm_medium=readme) | 91.0% | 开光追 | 28.0 FPS | playable |
| #11 | **vodka-rdna** | 89.4% | 开光追 | 32.1 FPS | playable |
| #12 | [**Palmline**](https://gtavi.111mod.com/projects/DismalWraps__Palmline?lang=zh&utm_source=github&utm_medium=readme) | 87.8% | 开光追 | 23.9 FPS | playable |

> 查看完整榜单、历史每日趋势曲线与样本明细，请访问 [Vice Port Radar 首页](https://gtavi.111mod.com/?lang=zh&utm_source=github&utm_medium=readme#labRankings)。

---

## 二、已核实的 Windows 启动硬性要求速查

绝大多数已核实的 GTA 6 社区 PC 移植构建要求 **64 位 Windows 10/11**、**AVX2 处理器** 与 **DirectX 12 Mesh Shaders 显卡**（RTX 20 系 / RX 6000 系 / Intel Arc 及以上），建议 **32–64 GB 内存 + NVMe SSD**。**暂不支持 GTX 10/16 系老卡、原生 macOS（含 Apple Silicon）及 Windows on ARM。**

| 项目 | 已核实启动要求 |
| --- | --- |
| [ReVIctory](https://gtavi.111mod.com/projects/revictory?lang=zh&utm_source=github&utm_medium=readme) | Windows 10/11 x64 · AVX2 · DX12 Mesh Shaders · 最低 32 GB 内存（推荐 64 GB） |
| [VIctory-NVIDIA](https://gtavi.111mod.com/projects/victory-nvidia?lang=zh&utm_source=github&utm_medium=readme) | Windows 10/11 x64 · AVX2 · DX12 Mesh Shaders · NVIDIA RTX · 最低 32 GB 内存 · SSD |
| [AnyXboxX](https://gtavi.111mod.com/projects/anyxboxx?lang=zh&utm_source=github&utm_medium=readme) | Windows 10/11 x64 · AVX2 · DX12 Mesh Shaders · 推荐 32 GB 内存 · 30 GB 可用空间 |
| [Leonida](https://gtavi.111mod.com/projects/ProjectLeonidaL__leonida?lang=zh&utm_source=github&utm_medium=readme) | Windows 10/11 x64 · AVX2 · DX12 Mesh Shaders |
| [LNX-victory](https://gtavi.111mod.com/projects/Linox-IDK__LNX-victory?lang=zh&utm_source=github&utm_medium=readme) | Windows 10/11 x64 · AVX2 · DX12 Mesh Shaders |
| [flamingo](https://gtavi.111mod.com/projects/realblastex__flamingo?lang=zh&utm_source=github&utm_medium=readme) | Windows 11 x64 |

👉 不确定自己的显卡和 CPU 是否达标？直接打开 **[在线配置检测工具](https://gtavi.111mod.com/can-i-run?lang=zh&utm_source=github&utm_medium=readme)**，支持导入配置报告自动匹配相近机型实测帧率。

---

## 三、常见问题（FAQ）

1. **《GTA 6》官方 PC 版出了吗？**  
   Rockstar Games 尚未公布《GTA 6》官方 PC 版发售日期。本仓库追踪的均为社区民间技术实验与兼容层项目。
2. **现在能完整通关吗？**  
   目前领先项目已能进入游戏并加载部分地图，但仍普遍存在画面瑕疵、显存/内存开销大与随机崩溃问题，尚非稳定的完整通关版本。
3. **本仓库提供游戏本体或下载链接吗？**  
   **不提供。** 本仓库与 Vice Port Radar 仅做公开技术进度观测、实测数据整理与硬件兼容性说明，与 Rockstar Games、Take-Two Interactive 无任何隶属或合作关系。请支持官方正版发行。
