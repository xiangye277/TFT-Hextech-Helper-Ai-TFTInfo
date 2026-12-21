<div align="center">

<img src="https://raw.githubusercontent.com/xiangye277/TFT-Hextech-Helper-Ai/main/public/icon.png" alt="TFT Hextech Helper" width="96" height="96" />

# TFT Hextech Helper · TFTInfo

**各赛季棋子 / 装备 / 羁绊原始数据 · 主仓库 `public/TFTInfo` 子模块**

![%E6%95%B0%E6%8D%AE%E6%96%87%E4%BB%B6-28-f5c518](https://img.shields.io/badge/%E6%95%B0%E6%8D%AE%E6%96%87%E4%BB%B6-28-f5c518?style=for-the-badge&logo=json&logoColor=white) ![%E8%B5%9B%E5%AD%A3-6_%E4%B8%AA_%C2%B7_S4_~_S19-2f81f7](https://img.shields.io/badge/%E8%B5%9B%E5%AD%A3-6_%E4%B8%AA_%C2%B7_S4_~_S19-2f81f7?style=for-the-badge) ![%E6%A0%BC%E5%BC%8F-.ts_%E5%8E%9F%E5%A7%8B%E5%AF%BC%E5%87%BA-3178C6](https://img.shields.io/badge/%E6%A0%BC%E5%BC%8F-.ts_%E5%8E%9F%E5%A7%8B%E5%AF%BC%E5%87%BA-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![%E6%9D%A5%E6%BA%90-%E5%AE%98%E6%96%B9%E4%BA%91%E9%A1%B6%E6%95%B0%E6%8D%AE-8957e5](https://img.shields.io/badge/%E6%9D%A5%E6%BA%90-%E5%AE%98%E6%96%B9%E4%BA%91%E9%A1%B6%E6%95%B0%E6%8D%AE-8957e5?style=for-the-badge)

[![%E4%B8%BB%E4%BB%93%E5%BA%93-TFT--Hextech--Helper--Ai-3fb950](https://img.shields.io/badge/%E4%B8%BB%E4%BB%93%E5%BA%93-TFT--Hextech--Helper--Ai-3fb950?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiangye277/TFT-Hextech-Helper-Ai) [![%E5%9F%BA%E7%BA%BF-377d6ae-6e7781](https://img.shields.io/badge/%E5%9F%BA%E7%BA%BF-377d6ae-6e7781?style=for-the-badge&logo=git&logoColor=white)](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/commit/377d6ae490438a280468a1fcb5b1f9642e4677ad) ![%E8%AE%B8%E5%8F%AF-%E6%9C%AA%E5%8D%95%E7%8B%AC%E5%A3%B0%E6%98%8E-9e9e9e](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF-%E6%9C%AA%E5%8D%95%E7%8B%AC%E5%A3%B0%E6%98%8E-9e9e9e?style=for-the-badge) ![%E5%AD%90%E6%A8%A1%E5%9D%97%E8%B7%AF%E5%BE%84-public%2FTFTInfo-db61a2](https://img.shields.io/badge/%E5%AD%90%E6%A8%A1%E5%9D%97%E8%B7%AF%E5%BE%84-public%2FTFTInfo-db61a2?style=for-the-badge&logo=git&logoColor=white)

<br>

[**🧭 概览**](#overview) · [**📁 目录结构**](#tree) · [**📊 赛季矩阵**](#matrix) · [**🧩 文件说明**](#fields) · [**🌐 数据来源**](#source) · [**🔗 挂载关系**](#submodule) · [**⚖️ 许可**](#license) · [**🔗 关联仓库**](#related)

</div>

---

## <a id="overview"></a>🧭 概览

| | |
|:--|:--|
| 📦 **内容** | 6 个赛季（S4、S15、S16、S17、S18、S19）的云顶之弈原始数据，共 **28** 个 TypeScript 文件 |
| 🗜️ **体积** | 约 **3.51 MB**（3,508,298 字节） |
| 🧾 **导出形式** | 每个文件导出一个常量数组/对象（如 `TEST_TFT_S19_CHESS`、`TFT_4_CHESS`） |
| 🧷 **来源** | 官方云顶数据站（`game.gtimg.cn/.../tft/js/{chess,equip,job,race}.js`）导出，由主仓库 `scripts/generate_s*` 生成 |
| 🔗 **在主仓库中** | git submodule，挂载路径 `public/TFTInfo` |

> [!NOTE]
> 本仓库是 [xiangye277/TFT-Hextech-Helper-Ai](https://github.com/xiangye277/TFT-Hextech-Helper-Ai) 的 `public/TFTInfo` 目录独立版本化仓库，在主仓库中以 git submodule 固定到具体提交。
> 文件内容为官方数据站**原样导出**，与主仓库 `src-backend/TFTInfo/*.ts` 中供后端使用的生成映射（`TFT_19_CHESS_DATA` 等）不是同一套命名。

---

## <a id="tree"></a>📁 目录结构

```
public/TFTInfo/                     # 主仓库中的挂载路径
├── S4/   chess.ts  equip.ts  hex.ts  job.ts  race.ts
├── S15/  chess.ts  equip.ts  hex.ts  job.ts  race.ts
├── S16/  chess.ts  equip.ts  hex.ts  job.ts  race.ts
├── S17/  chess.ts  equip.ts  hex.ts  job.ts  race.ts
├── S18/  chess.ts  equip.ts  job.ts  race.ts          # 无 hex.ts
└── S19/  chess.ts  equip.ts  job.ts  race.ts          # 无 hex.ts
```

---

## <a id="matrix"></a>📊 赛季矩阵

记录数按文件内 `*_ID` 字段统计（原样导出，含召唤物/特殊条目）：

| 赛季 | 导出前缀 | 🧍 chess | 🛡️ equip | 🎭 job | 🧬 race | ✨ hex | 文件数 |
|:--:|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| **S4** | `TFT_4_*` | 82 | 295 | 12 | 15 | 332 | 5 |
| **S15** | `TEST_TFT_S15_*` | 71 | 265 | 12 | 15 | 351 | 5 |
| **S16** | `TEST_TFT_S16_*` | 116 | 308 | 12 | 39 | 278 | 5 |
| **S17** | `TEST_TFT_S17_*` | 82 | 667 | 12 | 30 | 268 | 5 |
| **S18** | `TEST_TFT_S18_*` | 82 | 502 | 12 | 24 | — | 4 |
| **S19** | `TEST_TFT_S19_*` | 102 | 172 | 14 | 35 | — | 4 |
| **合计** | — | — | — | — | — | — | **28** |

- ⚠️ **S18 / S19 没有 `hex.ts`**：海克斯强化数据只在 S4、S15、S16、S17 中提供。
- 文件首行注释注明生成脚本（例如 `由 scripts/generate_s19_chess_data.cjs 生成，请勿手改`），更新请通过主仓库脚本重新生成。

---

## <a id="fields"></a>🧩 文件说明

| 文件 | 导出内容 | 关键字段 |
|:--|:--|:--|
| 🧍 `chess.ts` | 棋子列表 | `chessId`、`name`、`displayName`、`raceIds`、`jobIds`、`price` 等 |
| 🛡️ `equip.ts` | 装备列表 | `equipId`、`name`、`type`、`effect`、`formula` 等 |
| 🎭 `job.ts` | 职业羁绊 | `jobId`、`name`、`traitId`、`introduce` |
| 🧬 `race.ts` | 种族羁绊 | `raceId`、`name`、`traitId`、`introduce` |
| ✨ `hex.ts` | 海克斯强化（仅 S4–S17） | `hexId`、`name`、`type`、`imgUrl`、`fetterId` 等 |

---

## <a id="source"></a>🌐 数据来源

文件头部注释记录了官方来源 URL、赛季与导出版本，例如 S19：

```text
// 来源: https://game.gtimg.cn/images/lol/act/img/tft/js/chess.js
// season=2026.S19 version=16.23 数据时间=2026-12-03 10:50:20
export const TEST_TFT_S19_CHESS = [
```

- 上游接口：`chess.js`、`equip.js`、`job.js`、`race.js`（`https://game.gtimg.cn/images/lol/act/img/tft/js/`）。
- 生成脚本（主仓库 `scripts/`）：`generate_s19_chess_data.cjs`、`generate_s19_equip_data.cjs`、`generate_s18_*.cjs`、`generate_s4_*.cjs` 等；`generate_s19_chess_data.cjs` 同时写出 `public/TFTInfo/S19/{chess,race,job}.ts`。
- 下游使用：主仓库 `src-backend/TFTInfo/`、`LineupLoader` 与阵容转换脚本按 `chessId` / 装备名做映射与校验；S19 起 `scripts/convert-tencent-lineup.cjs` 以官方资料站数据生成 `public/lineups/`。

---

## <a id="submodule"></a>🔗 挂载关系

### 🧪 M1.1 · 核对数据版本

在主仓根目录执行以下命令。`git ls-tree` 显示主仓要求的提交，`rev-parse` 显示本地正在使用的提交。两者的完整 SHA 应一致。

```bash
git ls-tree HEAD public/TFTInfo
git -C public/TFTInfo rev-parse HEAD
git -C public/TFTInfo status --short
node scripts/verify-project.mjs source
```

首次检出时运行 `git submodule update --init --recursive`。已有本地修改时，先检查差异再更新。维护者应在子仓分支上单独提交数据变更，再由主仓更新锁定的提交。

> [!NOTE]
> [主仓校验脚本](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/blob/736c109eba67131211e80c560b21789ce624a7b7/scripts/verify-project.mjs) 检查子模块版本和已跟踪文件，不检查每条赛季数据的语义。[S19 生成脚本](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/blob/736c109eba67131211e80c560b21789ce624a7b7/scripts/generate_s19_chess_data.cjs) 会同时涉及原始数据与主仓映射。M1.1 没有改动这 28 份数据，也未补齐缺失的 `hex.ts`。

- 主仓库打包时（`electron-builder.yml`）会把 `public/TFTInfo` 复制为应用资源中的 `TFTInfo/`。
- GitHub 网页的 **Download ZIP 不包含子模块内容**。

---

## <a id="license"></a>⚖️ 许可与权利

> [!CAUTION]
> 本仓库**未单独声明许可证**（GitHub 上 license 字段为空）。
> 内容来自游戏公开数据接口，原始权利归原权利人所有；**不因主仓库 `TFT-Hextech-Helper-Ai` 的 MIT 许可而改变**。对外再分发或商业使用前请自行核实授权与游戏条款。

---

## <a id="related"></a>🔗 关联仓库

| 仓库 | 角色 |
|:--|:--|
| 🧩 [TFT-Hextech-Helper-Ai](https://github.com/xiangye277/TFT-Hextech-Helper-Ai) | 主项目（Electron 应用，MIT） |
| 🗃️ **TFT-Hextech-Helper-Ai-TFTInfo** | 本仓库：`public/TFTInfo` 原始数据子模块 |
| 🎨 [TFT-Hextech-Helper-Ai-Resources](https://github.com/xiangye277/TFT-Hextech-Helper-Ai-Resources) | `public/resources` 识别模板、tessdata、阵容素材 |
| ⚙️ [TFT-Hextech-Helper-Ai-GameConfig](https://github.com/xiangye277/TFT-Hextech-Helper-Ai-GameConfig) | `public/GameConfig` 客户端配置参考预设 |
| 🧪 [主仓开发与验收](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/blob/main/docs/DEVELOPMENT.md) | 子模块检出、构建与离线回归 |

---

<div align="center">

**[⬆ 回到顶部](#tft-hextech-helper--tftinfo)**

<sub>原始数据 · 原样导出 · 仅为独立版本管理与子模块引用</sub>

</div>
