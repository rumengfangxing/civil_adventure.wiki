# Welcome to Civil Adventure Wiki (文礼·地缘对抗生态引擎官方文档)

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-brightgreen.svg)](https://minecraft.net/)
[![Forge](https://img.shields.io/badge/Forge-47.1.0+-blue.svg)](https://files.minecraftforge.net/)
[![Version](https://img.shields.io/badge/Version-1.4.0-success.svg)](https://github.com/rumengfangxing/civil_adventure/releases)

欢迎查阅 **Civil Adventure (文礼·地缘对抗生态引擎)** 官方文档与深度配置指南！  
Welcome to the official documentation and in-depth configuration guide for **Civil Adventure**!

---

## 📖 可用文档导航 / Documentation Index

请在右侧侧边栏或下方链接中选择你需要查阅的手册：

### 🇨🇳 [中文版深度配置手册 (Configuration Guide ZH)](Configuration-Guide-ZH)
适合整合包作者、服务器管理员、数据包作者与 KubeJS 脚本编写者：
- **Forge 主配置文件 (`civil_adventure-common.toml`)**：检测范围、威胁除数、压制波前、Xaero 雷达配色、战争迷雾 CoreShader；
- **派系数据包规格 (`adventure_factions/*.json`)**：完整 Schema 规范、真菌与灾厄范例、属性修饰符 Operation 操作符说明；
- **独立实体数值数据包 (`adventure_entities/*.json`)**：针对特定 Boss / 精英怪的阶梯式强化；
- **压制核心燃料数据包 (`adventure_suppressor_fuel/*.json`)**：自定义燃料与燃烧时间；
- **战术大地图 CoreShader 覆层预设 (`OverlayProfile`)**；
- **KubeJS 与开发者 API 联动**：监听统治权更替事件 (`FactionDominanceChangeEvent`) 与运行时查询。

---

### 🇬🇧 [In-Depth Configuration Guide (English)](Configuration-Guide-EN)
Comprehensive guide for modpack authors, server admins, datapack creators, and KubeJS developers:
- **Forge Main Configuration (`civil_adventure-common.toml`)**: Detection radii, normalization divisors, suppressor wavefronts, Xaero radar palettes, and OpenGL CoreShader war fog;
- **Faction Datapack Specification (`adventure_factions/*.json`)**: Complete schema, production JSON examples (Spore/Illager), and attribute modifier operations;
- **Independent Entity Attribute Datapack (`adventure_entities/*.json`)**: Targeted stat overrides for bosses and elite mobs;
- **Suppressor Fuel Datapack (`adventure_suppressor_fuel/*.json`)**: Data-driven fuels and burn durations;
- **Tactical Map CoreShader Overlay Profiles (`OverlayProfile`)**;
- **KubeJS & Developer API Integration**: Listening to `FactionDominanceChangeEvent` and runtime state queries.

---

## 📜 许可证协议 (License Terms)
* **模组核心代码与二进制 (Mod Core, Source & Binaries)**：采用 **All Rights Reserved (ARR / 保留所有权利)**。核心归一化算法与区域架构涉及对文礼 (Civillis) 底层逻辑的适配重构，受原作者与知识产权保护，严禁未经授权的逆向、修改或二次分发。
* **数据包配置与资产 (Datapack Assets & Configurations)**：采用 **[MIT License](https://opensource.org/licenses/MIT)** 开源。整合包作者可自由引用、修改、定制与再分发所有派系规格 (`adventure_factions`)、实体配置 (`adventure_entities`)、压制燃料 (`adventure_suppressor_fuel`) 及 KubeJS 联动脚本。

---

## 🔗 相关链接 / Links
* 📦 **[GitHub 源码仓库 (Source Repository)](https://github.com/rumengfangxing/civil_adventure)**
* 🚀 **[版本发布日志 (Releases & Changelogs)](https://github.com/rumengfangxing/civil_adventure/releases)**
