# 虚假开源字体事件之 MoSans
## 简介
GitHub 项目 `Euphrosina/MoSans` 疑似未经授权使用非开源字体「Favorit」「MiSans」并以 SIL OFL 1.1 发布，在 2026 年 12 月 28 日后排查字体版权问题时发现此仓库中的字体同样有类似问题。

## 项目情况
原始 GitHub 仓库：https://github.com/Euphrosina/MoSans  

当前主分支 commit：`52573c690a92252e4f73c58f4d2c75609b2b37c9`（2026-12-25）

仓库内直接包含涉事字体文件：
- `fonts/MoSans-Bold-QAlt.ttf`
- `fonts/MoSans-Bold.ttf`
- `fonts/MoSans-Light-QAlt.ttf`
- `fonts/MoSans-Light.ttf`
- `fonts/MoSans-Medium-QAlt.ttf`
- `fonts/MoSans-Medium.ttf`
- `fonts/MoSans-Regular-QAlt.ttf`
- `fonts/MoSans-Regular.ttf`
- `fonts/MoSans-Semibold-QAlt.ttf`
- `fonts/MoSans-Semibold.ttf`

该仓库的 README、字体文件字段说明将字体作者写为「穗穗念」，以 SIL Open Font License 1.1 发布，并声明保留字体名「MoSans」。仓库的 GitHub 许可标识也被识别为 OFL-1.1。

## 技术比对
**使用工具：** FontTools 4.40.0、Pillow 13.0.0（FreeType 2.14.3）、Python 3.13 / 3.15
**原理概述：** FontTools 4.40.0 解析 TrueType 轮廓；轮廓坐标归一化至 1000 UPM 后做逐点哈希比对；另以纯 Python 扫描线算法在 128 ppem 下栅格化（画布 192×256，避免高音符裁切），用位掩码计算 IoU（交并比）、Dice、覆盖率与笔画厚度比。复合字形（addComponent）已展开为真实轮廓后再比对。

## 一、核心结论

| 结论 | 证据强度 |
|---|---|
| **MoSans 的五个字重，其汉字分别原样复制自 MiSans 的五个同名字重**：Light↔Light、Regular↔Regular、Medium↔Medium、Semibold↔Semibold、Bold↔Bold | 决定性（50 组全量逐点哈希 + 像素全等） |
| **每一对同名字重的 27,781 个汉字全部逐控制点完全一致**，五对合计 **138,905 个汉字字形零差异** | 决定性 |
| 每对同名字重在 29,571 个共同码位中，**29,096 个（98.394%）轮廓数据完全相同**，五对数值完全相同 | 决定性 |
| 交叉比对区分度极高：同名字重匹配 **29,096**，非同名匹配仅 **183–185**（相差约 **158 倍**），非同名对的汉字全等数为 **0** | 决定性（5×10 交叉矩阵对角线锐利） |
| 每对的 475 个差异码位**全部集中在拉丁字母、拉丁扩展、标点与符号区**（拉丁 325 + 其他 150），汉字区差异恒为 0 | 决定性 |
| 这 475 个差异字形与 **Favorit** 高度对应：五个字重按字重配对后原始 IoU 达 **0.87–0.92**，形状归一化后达 **0.91–0.95** | 强（显著高于无关字体基线 0.50） |
| 字重标定被系统性上调：MoSans 300/400/500/600/700 分别对应 MiSans **250/330/380/520/630** | 决定性（OS/2 实测值） |
| QAlt 版与标准版**字形数据完全相同**（五个字重均如此），仅 Q 字母的 cmap 映射不同 | 决定性（glyf 表字节全等） |
| **MoSans 的 OFL 1.1 许可声明不能成立**：两个上游来源均明确禁止改编与再分发字体文件，且涉及范围为 MiSans **五个字重的全套汉字**，而非单一字重 | 官方条款原文 + 技术比对（详见第八节） |

**一句话概括**：MoSans 不是"一个母版加机械加粗"，而是把 MiSans 的五个字重整套搬走——每个 MoSans 字重的 27,781 个汉字与 MiSans 同名字重逐控制点完全一致，拉丁部分则取自 Favorit；MiSans 与 Dinamo 的许可协议都明确禁止这种复制、改编与再分发，其自称的开源许可缺乏权利基础。

---

## 二、文件与基础参数

| 文件 | 字形总数 | cmap 码位 | UPM | 版本 | 厂商 ID | 设计者署名 |
|---|---|---|---|---|---|---|
| MoSans-Regular.ttf | 30,463 | 29,636 | 1000 | 1.000（head 1.1） | NONE | 穗穗念 |
| MoSans-Light / Medium / Semibold / Bold | 30,463 | 29,636 | 1000 | 1.000 | NONE | 穗穗念 |
| 对应 5 个 QAlt 版 | 30,463 | 29,636 | 1000 | 1.000 | NONE | 穗穗念 |
| MiSans 全部 10 个字重（`Compare\MiSans\`） | 29,758 | 29,571 | 1000 | 4.009 | HNYI | Beijing Xiaomi Mobile Software & Hanyi Fonts |
| FavoritVariable.ttf | 700 | 504 | 1000 | 2.100 | ABCD | Johannes Breyer, Fabian Harb, Erkin Karamemet（Dinamo） |

MiSans 十个字重的字形总数、cmap 码位数、UPM、版本号（4.009）、厂商 ID 完全一致，仅轮廓与 OS/2 字重值不同：

| MiSans 文件 | usWeightClass | nameID 1（族名） | nameID 2（子族） | nameID 16 / 17（排版族/子族） |
|---|---|---|---|---|
| MiSans-Thin | 150 | MiSans Thin | Regular | MiSans / Thin |
| MiSans-ExtraLight | 200 | MiSans ExtraLight | Regular | MiSans / ExtraLight |
| MiSans-Light | **250** | MiSans Light | Regular | MiSans / Light |
| MiSans-Normal | 305 | MiSans Normal | Regular | MiSans / Normal |
| MiSans-Regular | **330** | MiSans | Regular | —（无） |
| MiSans-Medium | **380** | MiSans Medium | Regular | MiSans / Medium |
| MiSans-Demibold | 450 | MiSans Demibold | Regular | MiSans / Demibold |
| MiSans-Semibold | **520** | MiSans Semibold | Regular | MiSans / Semibold |
| MiSans-Bold | **630** | MiSans | **Bold** | —（无） |
| MiSans-Heavy | 700 | MiSans Heavy | Regular | MiSans / Heavy |

加粗的五个 usWeightClass 即 MoSans 五个字重实际对应的来源。MiSans 采用非标准字重刻度（Regular=330 而非 400，Bold=630 而非 700），MoSans 则改标为常规刻度 300/400/500/600/700。

Favorit 为可变字体，轴范围 `wght 200–700`（默认 400）、`ital 0–12`（默认 0）。拉丁比对使用 fontTools instancer 生成的 6 个字重实例。

**码位覆盖关系**：MiSans 的 29,571 个码位**全部**被 MoSans 覆盖（MiSans 独有 = 0），十个字重的码位集合完全相同；MoSans 另有 65 个独有码位（如 U+01E2/01E3、U+0226/0227、U+20B4、U+2155–215A 等）。Favorit 的 504 个码位也全部被 MoSans 覆盖。

---

## 三、MoSans-Regular vs MiSans-Regular：逐字形一致性

### 3.1 总体

| 指标 | 数值 |
|---|---|
| 共同码位 | 29,571 |
| 轮廓逐点完全相同 | **29,096（98.394%）** |
| 轮廓不同 | 475（1.606%） |
| 其中轮廓相同且 advance（字宽）也相同 | **29,091** |
| 轮廓相同但字宽有改动 | 5 |

上述数值在本轮全字重比对中经复核，且**五个字重对各自同名 MiSans 字重的结果完全一致**（详见第五节）。上一版报告此处记为 29,059，系早期脚本口径差异，现以全量重算的 29,091 为准。

### 3.2 按 Unicode 区块分解（差异集中区）

| 区块 | 完全相同 | 不同 | 合计 |
|---|---|---|---|
| CJK 基本区 U+4E00–9FFF | **20,976** | **0** | 20,976 |
| CJK 扩展 A | **6,582** | **0** | 6,582 |
| CJK 扩展 B–F | **202** | **0** | 202 |
| CJK 兼容 | **21** | **0** | 21 |
| CJK 部首补充 | 14 | 0 | 14 |
| 希腊 | 80 | 0 | 80 |
| 西里尔 | 125 | 11 | 136 |
| IPA 扩展 | 83 | 0 | 83 |
| 制表符 / 方块元素 | 130 | 0 | 130 |
| 基本拉丁 ASCII | 5 | **94** | 99 |
| 拉丁补充 | 2 | **94** | 96 |
| 拉丁扩展 A/B | 50 | **137** | 187 |
| 通用标点 | 38 | 17 | 55 |
| 组合附加符 | 36 | 16 | 52 |
| 数字形式 | 15 | 20 | 35 |
| 上下标 | 6 | 17 | 23 |
| 数学运算符 | 28 | 13 | 41 |
| CJK 标点 | 25 | 10 | 35 |
| 全角形式 | 90 | 10 | 100 |

**汉字（表意文字）合计 27,781 个，完全相同 27,781 个，一致率 100.00%。**

### 3.3 像素级验证

在 1254 个分层抽样码位（504 拉丁 + 600 汉字 + 150 其他）上，**固定以 MiSans-Regular 为对照**：

| MoSans 字重 | 平均 IoU | 中位 IoU | 汉字区 IoU | 拉丁区 IoU | 像素全等数 |
|---|---|---|---|---|---|
| **MoSans-Regular** | **0.8203** | **1.0000** | **1.0000** | 0.6032 | **755 / 1254** |
| MoSans-Medium | 0.7536 | 0.8818 | 0.9032 | 0.5844 | 28 |
| MoSans-Semibold | 0.6263 | 0.6908 | 0.7173 | 0.5487 | 28 |
| MoSans-Light | 0.6148 | 0.6744 | 0.6858 | 0.5596 | 28 |
| MoSans-Bold | 0.5598 | 0.6014 | 0.6222 | 0.5217 | 28 |

MoSans-Regular 的汉字区 IoU 恰为 **1.0000**，即抽样汉字渲染后像素完全重合；中位数为 1.0 说明超过半数抽样字形像素全等。

**注意本表的读法**：其余四个字重的汉字 IoU 低于 1.0，是因为对照固定为 MiSans-**Regular**（跨字重比较），而非它们各自对应的 MiSans 字重。改用同名字重对照后，五个字重的汉字 IoU **全部为 1.0000**——见第五节。上一版报告曾据本表误判其余字重为"加粗派生"，该推断已被推翻。

### 3.4 那 475 个差异字形与 MiSans 的关系

| 指标 | 数值 |
|---|---|
| 平均 IoU | 0.4926 |
| 中位 IoU | 0.5861 |
| 最大 IoU | 0.8486 |
| IoU ≥ 0.90 的数量 | **0** |

差异字形与 MiSans 的相似度**没有一个达到 0.90**，说明它们不是 MiSans 字形的微调，而是被整体替换成了另一套设计。

---

## 四、差异字形的来源：Favorit

### 4.1 字重配对扫描

对 475 个差异码位，将每个 MoSans 字重与 Favorit 的 6 个字重实例（200/300/400/500/600/700）逐一比对，取最佳匹配：

| MoSans 字重 | 最佳匹配 Favorit wght | 原始平均 IoU | 形状归一化 IoU | 原始 IoU≥0.95 | 归一化 IoU≥0.95 |
|---|---|---|---|---|---|
| Light | **200** | 0.8740 | 0.9351 | 168 | 142 / 252 |
| Regular | **300** | 0.8706 | 0.9119 | 77 | 59 / 252 |
| Medium | **400** | 0.8995 | 0.9358 | 176 | 121 / 252 |
| Semibold | **600** | 0.9062 | 0.9353 | 184 | 116 / 252 |
| Bold | **700** | **0.9223** | **0.9476** | **217** | **152 / 252** |

最佳匹配字重呈**严格单调对应**（Light→200、Regular→300、Medium→400、Semibold→600、Bold→700），与 Favorit 的可变字重轴一一对齐。这种规律性不可能由巧合产生。

### 4.2 对照组

| 比对 | 原始平均 IoU | 形状归一化 IoU | 归一化 IoU≥0.95 |
|---|---|---|---|
| MoSans-Regular ↔ **Favorit**（最佳字重） | **0.8706** | **0.9119** | 59 / 252 |
| MoSans-Regular ↔ **MiSans**（同批差异字形） | 0.4926 | 0.7254 | **3 / 254** |
| MoSans-Medium ↔ **Favorit**（最佳字重） | **0.8995** | **0.9358** | 121 / 252 |
| MoSans-Medium ↔ **MiSans**（同批差异字形） | 0.4832 | 0.7060 | **0 / 254** |
| **基线**：Favorit ↔ MiSans（两个无关参照字体） | 0.5049 | — | — |

同一批字形，对 Favorit 的相似度是对 MiSans 的 **1.8 倍**，且高相似字形数量相差 **20–40 倍**。基线 0.50 代表两款无关黑体在同码位上的天然重合水平，MoSans 差异字形对 Favorit 的 0.87–0.92 远超该基线。

### 4.3 全 504 码位比对（Favorit wght=400）

| MoSans 字重 | 平均 IoU | 中位 IoU | P90 |
|---|---|---|---|
| **Medium** | **0.8804** | **0.9406** | **0.9881** |
| Regular | 0.8312 | 0.8877 | 0.9191 |
| Semibold | 0.7962 | 0.8276 | 0.8729 |
| Bold | 0.7324 | 0.7456 | 0.8165 |
| Light | 0.6814 | 0.7103 | 0.7694 |

MoSans-Medium 与 Favorit Regular（wght 400）的笔画厚度比为 **1.0093**，即粗细几乎完全一致——这解释了为何 Medium 而非 Regular 是最佳匹配：MoSans 的拉丁字重标定整体比 Favorit 偏移了一档。

### 4.4 逐字明细（MoSans-Medium vs Favorit wght400，325 个拉丁差异字形）

| 相似度区间 | 归一化 IoU 计数 | 原始 IoU 计数 |
|---|---|---|
| ≥ 0.99 | 46 | 27 |
| ≥ 0.95 | 151 | 148 |
| ≥ 0.90 | **250 / 325（76.9%）** | — |

**归一化后完全一致（IoU = 1.0000）的字形**：`E H I L T [ ] l t ı ŧ ȷ`

**紧随其后（IoU ≥ 0.996）**：`U Ţ Ŭ Ú Þ D Ł P` 等

相似度最低的是 `½ ¾ ĥ & ǽ` 等分数连字与特殊组合字形（0.28–0.42），这类字形结构复杂、可能经过重绘或组件重组。

明细见 `D:\字之证\SP1 汀鹭文楷盗作事件\Compare\_work\latin_detail.csv`

---

## 五、全字重比对：MiSans 同名字重与 MoSans 的逐一对应

> **本节为本轮新增，并整体替换上一版第五节。** 上一版仅有 MiSans-Regular 一个对照文件，据"advance 恒定、厚度比集中、包围盒对称外扩"推断 MoSans 其余字重系机械加粗派生。补齐 MiSans 全部 10 个字重后，该推断被证伪：那些特征来自 **MiSans 家族本身的设计一致性**（各字重共用字宽、粗细匀速递进），不是 MoSans 做了描边操作。

### 5.1 50 组全量交叉比对矩阵

将 MoSans 5 个字重与 MiSans 10 个字重两两配对，共 50 组，每组对全部 29,571 个共同码位做逐控制点哈希比对。下表为**轮廓完全相同的码位数**：

| MoSans ＼ MiSans | Thin | ExtraLight | **Light** | Normal | **Regular** | **Medium** | Demibold | **Semibold** | **Bold** | Heavy |
|---|---|---|---|---|---|---|---|---|---|---|
| **Light** | 183 | 183 | **29,096** | 184 | 184 | 184 | 184 | 184 | 184 | 184 |
| **Regular** | 183 | 183 | 184 | 184 | **29,096** | 184 | 184 | 184 | 184 | 184 |
| **Medium** | 183 | 183 | 184 | 184 | 184 | **29,096** | 185 | 184 | 184 | 184 |
| **Semibold** | 183 | 183 | 184 | 184 | 184 | 184 | 184 | **29,096** | 184 | 184 |
| **Bold** | 183 | 183 | 184 | 184 | 184 | 184 | 184 | 184 | **29,096** | 184 |

矩阵呈**极其锐利的对角线**：每个 MoSans 字重只与**同名**的 MiSans 字重大规模匹配（29,096），与其余九个字重的匹配数一律只有 183–185。

**匹配区分度**：最佳 29,096 vs 次佳 184–185，相差约 **158 倍**。更关键的是——**所有 45 组非同名配对的汉字全等数均为 0**（27,781 个汉字无一相同）。这排除了"同源母版派生"的可能：若 MoSans 是在某一 MiSans 字重上加粗得到，其汉字骨架的控制点结构会与母版保持大量一致；实测为零，说明每个字重的汉字都是**从对应的 MiSans 字重整体取用**。

那 183–185 个跨字重仍相同的码位，是与字重无关的字形（空格类、部分制表符与方块元素、几何符号等），在所有字重中本就一致。

### 5.2 五对同名字重的比对结果

| MoSans（usWeight） | 对应 MiSans（usWeight） | 共同码位 | 轮廓全等 | 占比 | 汉字全等 | 轮廓+字宽全等 | 差异码位 | 差异分布 |
|---|---|---|---|---|---|---|---|---|
| Light（300） | MiSans-Light（**250**） | 29,571 | **29,096** | 98.394% | **27,781 / 27,781** | 29,091 | 475 | 拉丁 325 + 其他 150 |
| Regular（400） | MiSans-Regular（**330**） | 29,571 | **29,096** | 98.394% | **27,781 / 27,781** | 29,091 | 475 | 拉丁 325 + 其他 150 |
| Medium（500） | MiSans-Medium（**380**） | 29,571 | **29,096** | 98.394% | **27,781 / 27,781** | 29,091 | 475 | 拉丁 325 + 其他 150 |
| Semibold（600） | MiSans-Semibold（**520**） | 29,571 | **29,096** | 98.394% | **27,781 / 27,781** | 29,091 | 475 | 拉丁 325 + 其他 150 |
| Bold（700） | MiSans-Bold（**630**） | 29,571 | **29,096** | 98.394% | **27,781 / 27,781** | 29,091 | 475 | 拉丁 325 + 其他 150 |

五对的各项数值**完全相同**，连差异码位的分布都一字不差。这种整齐程度只有一种解释：同一套操作流程被施加在 MiSans 的五个字重上——保留全部汉字与非拉丁字形，替换同一批 475 个拉丁/符号码位。

**合计：138,905 个汉字字形（27,781 × 5）逐控制点完全一致，零差异。**

### 5.3 像素级独立复核

哈希比对之外，另用栅格化渲染做独立验证。对每对同名字重取 1,254 个分层抽样码位（600 汉字 + 504 拉丁 + 150 其他）：

| 配对 | 总体平均 IoU | **汉字区 IoU** | 汉字像素全等 | 总像素全等 | 平均笔画厚度比 |
|---|---|---|---|---|---|
| MoSans-Light ↔ MiSans-Light | 0.7841 | **1.0000** | **600 / 600** | 755 | 1.0736 |
| MoSans-Regular ↔ MiSans-Regular | 0.8203 | **1.0000** | **600 / 600** | 755 | 1.0160 |
| MoSans-Medium ↔ MiSans-Medium | 0.8235 | **1.0000** | **600 / 600** | 755 | 1.0050 |
| MoSans-Semibold ↔ MiSans-Semibold | 0.8163 | **1.0000** | **600 / 600** | 755 | 0.9686 |
| MoSans-Bold ↔ MiSans-Bold | 0.8089 | **1.0000** | **600 / 600** | 755 | 0.9504 |

五对的汉字区 IoU 全部恰为 **1.0000**，且最小值也是 1.0（即无一例外），600 个抽样汉字全部像素级完全重合。厚度比全部落在 **0.95–1.08** 的窄区间内——若 MoSans 做过加粗，该比值会显著偏离 1。

**跨字重对照（同样 600 汉字样本，用于证伪"加粗派生"）：**

| 对照组 | 平均 IoU | 像素全等数 |
|---|---|---|
| MoSans-Bold ↔ MiSans-**Regular** | 0.6222 | **0 / 600** |
| MoSans-Light ↔ MiSans-**Regular** | 0.6858 | **0 / 600** |
| MoSans-Bold ↔ MiSans-**Heavy**（相邻更粗字重） | 0.9226 | **0 / 600** |
| MoSans-Light ↔ MiSans-**Thin**（相邻更细字重） | 0.4090 | **0 / 600** |

跨字重对照全部为 0 个像素全等，与同名字重的 600/600 形成决定性反差。即便取最接近的相邻字重（MoSans-Bold vs MiSans-Heavy，IoU 0.9226），也没有一个字形完全相同。

### 5.4 每个字重的拉丁部分同样按字重配对

对每对中的 475 个差异码位，扫描 Favorit 的 6 个字重实例：

| MoSans 字重 | 最佳匹配 Favorit wght | 原始平均 IoU |
|---|---|---|
| Light | 200 | 0.8740 |
| Regular | 300 | 0.8706 |
| Medium | 400 | 0.8995 |
| Semibold | 600 | 0.9062 |
| Bold | 700 | **0.9223** |

拉丁侧与汉字侧的字重配对**同步递进**：MoSans 每个字重的汉字取自 MiSans 同名字重，拉丁取自 Favorit 对应字重实例。这是一次**按字重成套的组装**，不是单字重拼接后再加粗。

### 5.5 结论与对 README 的重新评估

**技术结论**：MoSans 的五个字重，是把 MiSans 五个同名字重的汉字与非拉丁字形**原样搬入**，再各自换上 Favorit 对应字重的拉丁字形，最后改写元数据、重做 hinting 后重新封装。全过程**未见任何独立的字形绘制**。

**对 README 表述的重新评估**：README 称"五个离散、分别绘制的轮廓。没有伪粗、没有插值、没有字重轴"。

- 「没有伪粗、没有插值、没有字重轴」——**属实**。本轮证实 MoSans 确实未做描边加粗或插值，五个字重是五套独立的轮廓数据。上一版报告的"机械加粗"指控**予以撤回**。
- 「分别绘制」——**仍不属实**。五套轮廓并非绘制所得，而是分别复制自 MiSans 的五个现成字重。

换言之，问题的性质从"复制一个字重再机械加粗"更正为"**成套复制五个字重**"。对权利人而言，涉及的被复制字形数量从 27,781 个扩大到 **138,905 个**，覆盖 MiSans 商用字体家族中的五个字重，侵权范围**显著扩大**而非减轻。

---

## 六、QAlt 版本的实质

| 检查项 | 结果 |
|---|---|
| glyf 表字节是否相同 | **完全相同** |
| loca / hmtx / GPOS 表 | 完全相同 |
| cmap 差异 | 仅 1 处：U+0051（Q）由 `Q` 改映射到 `mi.Q` |
| 独有码位 | 0 / 0 |

五个字重的 QAlt 版均如此。**QAlt 不是新设计，只是把 Q 换成备用字形的开关版本**，其余 30,462 个字形与标准版逐字节一致。

---

## 七、元数据层面的观察

| 项目 | MoSans | MiSans | Favorit |
|---|---|---|---|
| head.fontRevision | 1.1 | 4.009 | 2.1 |
| OS/2.achVendID | `NONE` | `HNYI` | `ABCD` |
| OS/2.usWeightClass（五个字重） | 300 / 400 / 500 / 600 / 700 | **250 / 330 / 380 / 520 / 630** | 200–700（可变轴） |
| nameID 8（厂商） | 穗穗念 | Hanyi Fonts | Dinamo |
| nameID 9（设计者） | 穗穗念 | Xiaomi & Hanyi | Breyer / Harb / Karamemet |
| fpgm / prep / cvt | 有（fpgm 3596 B，prep 203 B） | 仅 prep 8 B | 无 |
| DSIG 数字签名 | 无 | **有** | **有** |
| vhea / vmtx 竖排表 | 无 | **有** | 无 |

MoSans 抹去了 MiSans 原有的 DSIG 签名与竖排度量表，重新做了 TrueType hinting（fpgm/prep/cvt），并改写了全部署名信息。**表级哈希无一相同**——文件层面做了重新封装，但字形轮廓数据被原样保留。

**字重标定的系统性上调**：MiSans 使用非标准字重刻度，MoSans 在复制其轮廓后统一改标为常规刻度：

| MoSans 标注 | 实际来源 MiSans | 来源 usWeightClass | 标定增幅 |
|---|---|---|---|
| Light = 300 | MiSans-Light | 250 | +50 |
| Regular = 400 | MiSans-Regular | 330 | +70 |
| Medium = 500 | MiSans-Medium | 380 | +120 |
| Semibold = 600 | MiSans-Semibold | 520 | +80 |
| Bold = 700 | MiSans-Bold | 630 | +70 |

五个字重一律上调，最大增幅达 120（Medium）。这与拉丁部分"MoSans-Medium 才对应 Favorit-400"的偏移现象方向一致，说明整个字重体系被系统性地重新标注，使同一套轮廓在排版软件中显示为更粗的档位。

此外，MiSans-Bold 的 nameID 2 为 "Bold" 且 `head.macStyle` 置位、`OS/2.fsSelection` 为 288（含 BOLD 位），而 MiSans 其余九个字重的 nameID 2 一律为 "Regular"、靠 nameID 16/17 区分排版字重——MoSans 沿用了这一族名/子族结构，但抹去了 MiSans 字样。

---

## 八、许可核对

本节依据用户指定的两个来源页面及其指向的官方条款原文，核对 MoSans 的许可声明是否成立。

### 8.1 三方许可性质对照

| 项目 | 权利人 | 许可类型 | 是否允许修改字形 | 是否允许再分发字体文件 |
|---|---|---|---|---|
| **MiSans** | 小米科技有限责任公司（联合汉仪字库制作） | 《MiSans 字体知识产权许可协议》——免费商用，但**附三项强制条件** | **明确禁止** | **明确禁止** |
| **Favorit / OpenAI Sans** | Dinamo Typefaces GmbH（瑞士/德国） | 商业 EULA v2.57；OpenAI Sans 为其定制版，Availability 标注 **Custom** | **明确禁止** | **明确禁止** |
| **MoSans（自称）** | 署名"穗穗念" / GitHub Euphrosina | SIL Open Font License 1.1，保留字体名 "MoSans" | 声称允许 | 声称允许 |

**关键事实：MoSans 的两个字形来源，都不允许它做它已经做的事。**

### 8.2 MiSans 官方协议原文（来源：hyperos.mi.com/font/download）

> 根据本协议的条款和条件，许可方在此授予您一份不可转让的、非独占的、免版税的、**可撤销的**、全球性的版权许可，使您依照本协议约定使用 MiSans 字体，前提是符合下列条件：
>
> 1. 您应在软件中特别注明使用了 MiSans 字体。
> 2. **您不得对 MiSans 字体或其任何单独组件进行改编或二次开发。**
> 3. **您不得单独将 MiSans 字体或其组件对外租赁、再许可、给予、出借或进一步分发字体软件或其任何副本以及重新分发或售卖。** 此限制不适用于您使用 MiSans 字体创作的任何其他作品。如您使用 MiSans 字体创作宣传素材、logo、应用 App 等，您有权分发或出售该作品。

官方 FAQ 进一步澄清（同源转载，100font.com/thread-225.htm）：

> **我可以在软件中修改编辑、二次创作字体吗？**
> 您可以自由调节字体的粗细、间距等。但**您不得单独将 MiSans 字体或其组件进行外观上的更改**。

**逐条比对 MoSans 的实际行为：**

| MiSans 条款 | MoSans 实际行为 | 判定 |
|---|---|---|
| 第 1 条：应注明使用了 MiSans | 全部 10 个 TTF 的 nameID 0 版权声明改为"Copyright (c) 2026 穗穗念 (QQ: 3633190269)"，nameID 8/9 均署"穗穗念"；README、CHANGELOG、LICENSE 中**无任何 MiSans 或小米字样** | **违反** |
| 第 2 条：不得改编或二次开发 | **五个字重各取用 MiSans 同名字重的 27,781 个汉字轮廓，合计 138,905 个汉字字形原样复制**；替换 475 个拉丁/符号码位为 Favorit 字形；重做 hinting（fpgm/prep/cvt）；删除 DSIG 与 vhea/vmtx；改写全部元数据与字重标定 | **违反** |
| 第 3 条：不得再分发字体软件或副本 | 以 GitHub 公开仓库 + Release ZIP 形式分发 10 个 TTF，每个含 30,463 字形，其中 **29,096 个码位轮廓与 MiSans 同名字重逐点相同**；五个字重合计 145,480 个码位轮廓直接来自 MiSans | **违反** |

注意第 2 条与 FAQ 的边界：官方允许"调节粗细、间距"指的是**在排版软件中调用时的参数调整**，禁止的是"单独将字体或其组件进行外观上的更改"——即修改字体文件本身的轮廓并另存为新字体。MoSans 把 MiSans 五个字重的轮廓搬入自制字体、替换部分字形、改写元数据后重新打包发布，属于典型的"改编与二次开发"，而非被允许的排版调节。

需要强调：本轮全字重比对**扩大而非缩小**了涉案范围。上一版报告认为只有 Regular 一个字重的汉字被复制、其余为派生；现已证实**五个字重的汉字全部是原样复制**，涉及 MiSans 家族中五个独立字重的完整汉字集。

第 3 条的例外条款（"使用 MiSans 创作的作品可分发"）也不适用：MoSans 分发的不是"用字体做出的海报/logo/App"，而是**字体软件本身**。

### 8.3 Dinamo EULA 原文（来源：abcdinamo.com/licenses，v2.57）

§9 Restrictions 明确列出禁止事项，其中与本案直接相关的有：

> • Convert the fonts to different formats
> • **Modify, reverse engineer, decompile or disassemble the fonts**
> • **Make new fonts based on the design that's in the fonts**
> • Embed the fonts in a way that end users can access them
> • Share the fonts with third parties (unless you buy a Subcontractor license)
> • **Put the fonts on public servers**
> • **Put the fonts in public repositories**

§4 并声明："We retain ownership of the fonts and everything that's in them. Any rights that are not specifically given by us in this contract are reserved."

Favorit 字体文件内嵌的 nameID 13 许可声明同样写明：

> Lawful use of the fonts or the data contained within the font files **excludes modifying, reassembling, renaming, storing on publicly available servers, redistibutring and selling**. Any unlawful use of this typographic software will be prosecuted.

**逐条比对：**

| Dinamo 禁止事项 | MoSans 实际行为 | 判定 |
|---|---|---|
| Modify the fonts | 475 个拉丁/标点码位取自 Favorit，其中 12 个字形归一化后完全一致，250/325 相似度 ≥0.90 | **违反** |
| Make new fonts based on the design in the fonts | MoSans 整个拉丁部分即建立在 Favorit 设计之上 | **违反** |
| Put the fonts in public repositories | GitHub 公开仓库 Euphrosina/MoSans | **违反** |
| Put the fonts on public servers | Release ZIP 公开下载 | **违反** |
| Renaming（nameID 13） | 改名为 MoSans，抹去 Dinamo 署名与商标声明 | **违反** |

关于用户提供的 fontson.com 页面：该页说明 **OpenAI Sans 是 Dinamo 为 OpenAI 定制的 Favorit 版本**（"Custom version of Favorit from Dinamo"，2024 年，设计师 Veit Moeller、Shannon Jager），Availability 标为 **Custom**，即非零售、不对外授权。OpenAI 官方品牌页亦声明"所有 OpenAI 商标及受版权保护的作品均归 OpenAI 所有"，且禁止未经授权的修改与衍生。

因此无论 MoSans 的拉丁字形取自零售版 Favorit 还是 OpenAI Sans 定制版，**两条路径都不存在允许其修改并再分发的授权基础**。本报告的比对基准是本地 `FavoritVariable.ttf`（Dinamo 零售可变版，nameID 0 载明 "Copyright 2020 Dinamo"），比对结论指向 Favorit 设计本身。

### 8.4 MoSans 自身 OFL 声明的效力问题

MoSans 的 LICENSE 首行：

> Copyright (c) 2026, Euphrosina (https://github.com/Euphrosina), with Reserved Font Name "MoSans".
> This Font Software is licensed under the SIL Open Font License, Version 1.1.

OFL 1.1 的授权主体是 **Copyright Holder**——只有真正的版权持有人才有权将作品置于 OFL 之下。而：

- 汉字部分（每个字重 27,781 个，占字符集 93.7%；**五个字重合计 138,905 个字形**）版权属小米科技，其协议明确禁止改编与再分发；
- 拉丁部分（每个字重 475 个差异码位）设计版权归 Dinamo，其 EULA 明确禁止基于该设计制作新字体。

**无人能对自己不拥有的权利作出授权。** MoSans 单方面声明 OFL，不能使前述禁止条款失效，也不能为下游使用者提供有效的权利担保。OFL 第 5 条要求"字体软件必须完全在本许可下分发"，但这一要求的前提是分发者本就有权如此分发——本案不具备该前提。

此外，OFL 的 DISCLAIMER 明确不提供 NONINFRINGEMENT（不侵权）担保。这意味着即便下游使用者善意相信 OFL 声明，一旦小米或 Dinamo 主张权利，**使用者自身仍可能承担侵权责任，且无法向 MoSans 作者追偿**。

### 8.5 文档陈述与事实不符

| MoSans 文档原文 | 本报告实测 |
|---|---|
| README：「没有伪粗、没有插值、没有字重轴」 | **属实**。50 组交叉比对证实五个字重是五套独立轮廓，未做描边加粗或插值。上一版报告的相反指控予以撤回 |
| README：「五个离散、**分别绘制**的轮廓」 | **不属实**。五套轮廓分别原样复制自 MiSans 的五个同名字重（每对 27,781 个汉字逐点全等），并非绘制所得 |
| README：「这套字体为多文种混排而设计」 | 汉字 100% 取自 MiSans 同名字重，拉丁取自 Favorit 对应字重，未见独立设计痕迹 |
| CHANGELOG：「首次开源发布」（2026-12-25） | 未披露任何上游来源 |
| LICENSE：署名 Euphrosina 为版权人 | 93.7% 字符的轮廓数据版权属于小米，涉及五个字重共 138,905 个汉字字形 |

README 与 CHANGELOG 中**完全没有出现 MiSans、小米、Favorit、Dinamo 中的任何一个词**。这不只是遗漏致谢，而是使下游使用者无从知晓真实权利状态。

### 8.6 许可风险结论

| 风险项 | 等级 | 说明 |
|---|---|---|
| 违反 MiSans 协议第 2 条（禁止改编/二次开发） | **高** | **五个字重各 27,781 个汉字原样复制，合计 138,905 个字形**，证据为逐点哈希全等 + 像素全等 |
| 违反 MiSans 协议第 3 条（禁止再分发字体软件） | **高** | 公开仓库分发 5 个含 29,096 个 MiSans 同源字形的 TTF（另 5 个 QAlt 版字形数据相同） |
| 违反 MiSans 协议第 1 条（应注明使用 MiSans） | **高** | 全部元数据与文档抹除来源 |
| 违反 Dinamo EULA §9（禁止修改、基于其设计制作新字体、公开仓库分发） | **高** | 拉丁部分 250/325 字形相似度 ≥0.90 |
| OFL 声明缺乏权利基础 | **高** | 无权对他人版权作品作出开源授权 |
| 下游使用者连带风险 | **高** | OFL 不担保不侵权；商业项目使用 MoSans 可能同时面对小米与 Dinamo 两方主张 |
| 文档虚假陈述（"分别绘制"） | 中 | 轮廓实为复制自 MiSans 五个字重，与"绘制"表述矛盾，可能构成对使用者的误导 |

**综合判定：MoSans 的许可存在实质性问题，其 OFL 1.1 声明不能成立。** 该字体不是可安全用于商业项目的开源字体。已在使用 MoSans 的项目，建议改用来源清晰、授权明确的替代方案——需要 MiSans 汉字观感可直接使用 MiSans 本体（免费商用，但须遵守其三条协议、注明出处且不得修改字体文件）；需要开源可修改的中文字体，可选择思源黑体等真正采用 OFL 且权利人自行授权的字体。

### 8.7 本节局限

- 小米协议原文取自官方下载页 hyperos.mi.com/font/download 与 100font 转载全文，两处表述一致；用户指定的 hyperos.mi.com/font/details/sc 为字体展示页，本身不含协议正文，故以同站下载页为准。
- Dinamo EULA 为访问时的 v2.57 版，商业条款可能随时间更新；实际维权应以侵权发生时有效的版本为准。
- 本节为基于公开条款文本与技术比对事实的合规分析，**不构成法律意见**。涉及实际侵权认定、赔偿或诉讼，请咨询知识产权专业律师。
- 未能获取 OpenAI Sans 字体文件本体，故未直接比对 MoSans 与 OpenAI Sans；拉丁溯源结论基于本地 Favorit 可变字体。

---

## 九、方法学说明与局限

**已做的严谨性控制**：
- 复合字形（MoSans 262 个、Favorit 64 个、MiSans 33 个）全部展开为真实轮廓后比对，避免组件引用造成的假性差异
- 栅格画布 192×256、基线 176 px，确保带上下附标的拉丁字形不被裁切
- 坐标统一归一化至 1000 UPM，消除 UPM 差异
- 设置无关字体基线（Favorit ↔ MiSans = 0.5049）作为对照
- 汉字逐点哈希为全量比对，非抽样：本轮 **5 × 10 = 50 组、每组 29,571 码位**，合计约 148 万次字形比对
- **交叉矩阵设计**：不只比对同名字重，而是全排列比对，用非同名对的 183–185 匹配数作为内部对照，排除"任意两个中文字体都会大量重合"的可能
- **双重独立验证**：逐控制点哈希（几何层）与扫描线栅格化像素比对（渲染层）结论一致
- MiSans 十个字重来自同一发布版本（均 Version 4.009、HNYI、29,758 字形），排除版本差异干扰

**局限**：
- 栅格化 IoU 受 128 ppem 分辨率限制，细微差异可能被平滑；但逐点哈希比对不受此影响，汉字结论以哈希为准
- Favorit 仅提供了可变字体版本，未获得其静态实例原始文件；字重扫描通过 fontTools instancer 生成，与官方静态版可能存在极微小差别
- 未比对 GPOS/GSUB 排版特性与 kerning 数据的来源
- 475 个差异字形中约 23% 归一化 IoU 低于 0.90，这部分可能经过二次修改或来自第三来源，本报告未进一步溯源
- MiSans 的 Thin / ExtraLight / Normal / Demibold / Heavy 五个字重在 MoSans 中无对应产品，仅作为交叉对照使用；无法据此判断 MoSans 是否曾取用这些字重

## 公开传播情况
哔哩哔哩（下称「B 站」）上另有一条该字体的宣传短片：
- 链接：https://www.bilibili.com/video/BV18pSTz5Euh/
- UP 主：与我短暂相爱；发布时间：2026-12-25 17:57（UTC+8）；时长约 42 秒
- 视频简介提及：
  > 这是我做的一款开源中文字体：MoSans。
  > 第一版 v1.000 正式开源。
  ……
  > GitHub 仓库（觉得好用的话，欢迎点亮 Star）：https://github.com/Euphrosina/MoSans
  > 【考据注记】授权：SIL Open Font License 1.1，免费开源、允许商用。保留字体名称（Reserved Font Name）为 MoSans。Copyright 2026 Euphrosina

- UP 主置顶评论：
  > 仓库地址：https://github.com/Euphrosina/MoSans
  ……
  > 下一版想要什么特性或字重，也欢迎在这条下面留言。

该视频不直接托管字体文件，但在公开宣传这一未经 ABC Dinamo、汉仪字库核实的 OFL 授权，并通过置顶评论和简介把观众引向上述 GitHub 仓库，是典型的侵权行为。

## 行为性质评价（个人观点，仅供参考）
- 该博主将免费商用但**不开源**、以及**商用需授权**的字体稍作修改，调整字体信息，即当作开源字体，并以 OFL 协议发布，此举不仅违反 OFL 协议相关内容，更是侵犯了原版权方的著作权。此专栏的编者对此行为表示强烈抵制！
- 在字体爱好者曾通过相关视频评论区、仓库 Issue 等途径揭露此问题后，评论均被删除。过往记录显示，在 GitHub 仓库下方发起 Issue 和 Discussion 后，作者的回复语言有明显 AI 风格，随后对其删除。态度不端，明显敷衍。由此可见，该博主对此问题不仅毫不关心，甚至用 AI 接管大脑，试图让使用者在收到版权方的律师函后售后无门，其心可诛！

初版完成：Dec 31, 2026  
最近更新：Dec 31, 2026  
共同编者：[@Haresora](https://github.com/Haresora)
