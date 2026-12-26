# PSP《女神异闻录4》汉化整合版

PSP 原生移植版《女神异闻录4》汉化说明与文档仓库。

作者：**伯约**

当前版本：**v1.0（2026-12-26）**

GitHub 说明文档仓库（不含游戏本体）：https://github.com/boyue08/p4-psp-cn

> **游玩前请先阅读 [0_游玩前务必观看说明.txt](./0_游玩前务必观看说明.txt) 与 [使用说明.txt](./使用说明.txt)。**

## 项目简介

本项目基于 GitHub 开源项目 [dreikk91/persona4-psp](https://github.com/dreikk91/persona4-psp)，在作者把 PS2 美版《女神异闻录4》（SLUS-21782）原生移植到 PSP 的构建 b830 基础上，完成中文化与 PS 按键本地化。

本仓库**仅包含说明文档与校验信息**，不包含游戏本体、EBOOT、游戏数据图片、音乐或视频文件。

## 汉化情况

- 翻译方式：**AI 辅助翻译（DeepSeek V4.1 Flash）**；伯约负责分页组织、推进翻译、统一术语、整理写回与整合验证。
- DATA.1：剧情、对话、菜单等可写文本模板全部译完，未译 0 条。
- DATA.0：代码页、对白、菜单提示、独立选项表等已完成；仅剩 12 条属于二进制误识别，不是实际文本。
- BTL.0：战斗文本表（阿尔卡纳、技能名、敌人名、人格面具名）以及战斗命令、战术、状态提示与战斗结算贴图已完成中文化；剩 162 条内部占位/调试字符串，不属于正常游戏文本。
- p4data.bin：未译 0 条；94 条地点与设施名称（客厅、自己的房间、存档点、冰箱、工作台等）已全部译为中文；攻击、技能、道具、战术、逃跑、防御、召唤、更换人格面具、总攻击、魔力、敏捷、幸运等 33 处战斗/属性标签也已中文化。
- 字体：重做中文点阵字库 P4CN.FNT（32×32 点阵，GBK 映射），并处理缺字与中文换行。
- 译名标准：人物、人格面具等专有名词以 PSV《女神异闻录4 黄金版》港版官方中文为准。
- 语音说明：源版本为 PS2 美版，游戏内语音为英文原声，不是日文配音；本整合包未替换语音。
- XMB 背景音乐：已在 EBOOT.PBP 的 SND0 段加入取自游戏自带开场动画音轨的《Pursuing My True Self》29.2 秒无缝循环片段（ATRAC3 132 kbps，483,600 字节）；在 PSP 实机 XMB 和 PPSSPP 的 XMB 界面选中图标时播放，普通游戏列表不播放；PSP 实机 XMB 与 PPSSPP XMB 界面均已实测可播放。
- 实机启动修复：已定位并修复 PSP 实机启动黑屏崩溃（DATA.1 的 help/datMsg.pak 内 datAccessoryHelp.bmd、datQuestHelp.bmd 文件名曾被翻译写回覆盖）；DATA.1 校验值同步更新，并已在 PSP-3000（6.61 PRO-C）实机复测可正常进入游戏。
- 角色姓名与界面贴图：补译 DATA.1 全局角色姓名表、脚本姓名池与 p4data.bin 姓名/姓氏/短名表（如 Yosuke→阳介、Chie→千枝、Teddie→小熊），并修正剧情对话姓名栏（阳介、千枝、另一个千枝、小熊、神秘小熊、伊戈尔、雪子、菜菜子、理世等）；中文化 INIT/CAMP.BIN 的野外 HUD 星期与时段贴图（fld_01/fld_03/fld_06）以及 SCHEDULER/DATE_CHANGE.BIN 的时段/日历贴图（time_change/day_shift）。
- 战斗与结算界面：向 BTL.0 的 BATTLE/MSG.TBL 写入中文阿尔卡纳、技能、敌人与人格面具名称（共改动 9587 字节）；重绘战斗命令/帮助/战术/状态提示与结算贴图（BTLPNLOP.BIN、BTLPANEL.BIN、SIMPLE_W/S、SHUFFLE_W/S、SF_TIME00.SPR）。

## 按键布局

已按亚洲 PS 习惯对调：

- 物理 **○**：确认 / 决定
- 物理 **×**：取消 / 返回 / 关闭
- **START**：菜单；过场动画中 START 或 × 跳过
- 商店、存档、天鹅绒房间、战斗面板等界面的 14 张按键图标纹理已同步重绘

## 安装

- PPSSPP：将整个 `P4` 文件夹放到 `PPSSPP\memstick\PSP\GAME\P4\`，或直接用 PPSSPP 打开 `P4\EBOOT.PBP`。
- PSP 实机：将整个 `P4` 文件夹复制到记忆棒 `ms0:/PSP/GAME/P4/`，在 XMB「游戏 → Memory Stick」中启动。
- 存档位于 `P4\saves\`，首次存档自动生成；请勿用旧版本即时存档直接读档。

## 已知限制与声明

- 原 GitHub 项目作者声明：项目尚未完整通关验证，**游玩时存在崩溃风险**，请及时使用游戏内存档保存进度。
- 本整合版已在 PSP 实机上测试并修复一处启动黑屏崩溃，尚未完成完整通关测试；XMB 背景音乐已在 PSP 实机 XMB 与 PPSSPP 的 XMB 界面实测可播放。
- 原项目要求支持自制程序（CFW）且拥有 64MB 内存的 PSP；PSP-1000 支持尚未确认，部分场景约 30 FPS。
- 本包为非官方爱好者汉化整合包，不含 PPSSPP 模拟器，仅供个人学习、备份与交流使用；禁止商业销售、二次收费或付费网盘传播。
- 原游戏及素材版权归 ATLUS / SEGA 等原权利人所有；请支持正版。
- 原项目原创贡献采用 MIT License，详见原仓库说明。

## 文档目录

- [0_游玩前务必观看说明.txt](./0_游玩前务必观看说明.txt)
- [使用说明.txt](./使用说明.txt)
- [汉化说明.txt](./汉化说明.txt)
- [VERSION.txt](./VERSION.txt)
- [校验值.txt](./校验值.txt)

## 原项目与致谢

- 原项目：[dreikk91/persona4-psp](https://github.com/dreikk91/persona4-psp)
- 上游工程：[Raikaru/Persona4-Decompilation](https://github.com/Raikaru/Persona4-Decompilation)
- 上游工程：[MeMeNT0xMoRii/persona4-portable](https://github.com/MeMeNT0xMoRii/persona4-portable)

原作者及上游贡献者不对本整合包的汉化、按键改动与整合内容负责。