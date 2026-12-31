> [!CAUTION]
> **BAD NEWS 悲报：**  
> It's found that the original repository was deleted or hidden in 29 Dec 2026, 21:36 (UTC). It was set to private around 29 Dec 2026, 4:00 (UTC), according to original author. The backup repository is now added and redirected.  
>   
> 原存储库在 2026 年 12 月 30 日 05:36 (UTC+8) 时被发现已删除或隐藏。根据作者自述，该仓库在 2026 年 12 月 29 日中午 (UTC+8) 被设为仅自己可见。备份版本链接已新增并重定向。

# 虚假开源字体事件之「Anthropic Sans CJK Extension」
## 简介
GitHub 项目 `Euphrosina/AnthropicSans-CJK-Extention` 疑似未经授权使用「OPPO Sans」并以 Apache 2.0 / SIL OFL 1.1 发布，经群众发现后，曾通过相关视频评论区、仓库 Issue 等途径揭露此问题，但均被删除，Issue 功能被关闭。

## 项目情况
~~GitHub 仓库：[https://github.com/Euphrosina/AnthropicSans-CJK-Extension]~~（12 月 29 日已删除） 

Fork 备份仓库：https://github.com/Scratchbin/AnthropicSans-CJK-Extension-Archive-261226-1

当前主分支 commit：`1a664afd556265579c9a2edc138ae8d974ae181f`（2026-12-21）  
仓库内直接包含涉事字体文件：
- `AnthropicSans-Regular-CJK.ttf`
- `AnthropicSans-Regular-CJK-TC.ttf`
- `AnthropicSans-Regular-CJK-JP.ttf`
- `AnthropicSans-Regular-CJK-KR.ttf`
- `AnthropicSans-Regular-CJK-Pan.ttf`

该仓库的 README、字段说明以 Apache-2.0 / SIL Open Font License 1.1 发布，并声明**只分发字体构建产物与说明文档，不重新授权上游字体**。

## 技术比对
### 对比对象
#### 上游母本

| 代号 | 文件 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| OPPO-SC | `/Users/dwn/Downloads/OPPO_Sans_4.0/OPPO Sans 4.0.ttf`（与官方 `sc.zip` 内 `OPPO_Sans_4.0/OPPO Sans 4.0.ttf` **逐字节相同**） | 22,775,460 | `4f58dbaeaea78ebe9dafaadd2bec60f50983ef15de31605beff55aac94420dd2` |
| OPPO-SC-LICENSE | `/Users/dwn/Downloads/OPPO_Sans_4.0/OPPO Sans 4.0 License Notice.txt`（与官方 `sc.zip` 内文件逐字节相同） | 3,304 | `b013f80fa2fa6f6db4a31b793676f787af78263b568088a2d896e9d9b3e5fde7` |
| OPPO-TC | 官方 `tc.zip` 内 `OPPO Sans 4.0 TC.ttf`（本报告从官方链接下载） | 10,980,148 | `92e5c57933758ff4f2c11c776d0433d6f58d888dc3ecf33812f1cff93219d256` |
| ANTH-Static | `anthropic-fonts/ttf/AnthropicSans-Regular.ttf`（第三方镜像导出的 wght=400 静态 TTF） | 64,912 | `7e133868926be95495bc31c9d4aaf13b6b441d0db011691a2b6d443239e5a3b7` |
| ANTH-WOFF2 | `anthropic-fonts/woff2-original/AnthropicSans-Romans.woff2`（Anthropic 原始可变字体，镜像副本） | 127,880 | `0a581c108b60eaa4de86e281fa4aab14b5f6ef3897b9a1cdf21471e51451d4b6` |

官方下载来源（2026-12-23 下载，HTTP 200）：

- OPPO 开放平台文档页：`https://open.oppomobile.com/documentation/page/info?id=13223`
- OPPO Sans 4.0（SC）安装包：`https://openfs.oppomobile.com/open/oop/202412/05/0f155015fff7700fbbcef7fa2aad78dc.zip`（16,117,842 字节，SHA-256 `4a314ad9446d0ba86fde57f18dbe8b7376c32dd5cdf6e3c8119a5d1ccf934ba8`）
- OPPO Sans 4.0 TC 安装包：`https://openfs.oppomobile.com/open/oop/202512/11/506ab56048ab6e2b193fb1cd15443d0f.zip`（7,760,563 字节，SHA-256 `ea87fe590a426b6e6c12338be4b1d33fd2cae1cb1cdf5d8d7355000713b35b99`；包内只有 TTF，没有单独的 License Notice，版权声明只在字体 `name` 表 ID 0 里）
- `sc.zip` 解压后包含 `OPPO Sans 4.0.ttf` 与 `OPPO Sans 4.0 License Notice.txt` 两个文件，与用户下载目录中的两枚文件哈希完全一致。

#### 待测涉事组字体文件
相关样本路径均在 `AnthropicSans-CJK-Extension/` 下（工作树文件与 `SHA256SUMS.txt` 一致）：

| 代号 | 文件 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| A0 | `AnthropicSans-Regular-CJK.ttf` | 15,501,120 | `42c6d2de351171de4bcfadd6eb7c52efeaf8b3a2e087fa11faa8ae1e7adc5a67` |
| A-TC | `AnthropicSans-Regular-CJK-TC.ttf` | 15,626,684 | `3ddff760c2c9d0aefe4da24b348677de9306e62d22e55084b0a303f8f44137a4` |
| A-Pan | `AnthropicSans-Regular-CJK-Pan.ttf` | 21,226,948 | `a26a1e4f02268774ef7bbf23d421d8ae319af55feebe60e9903ce3e219c18ff8` |
| A-JP | `AnthropicSans-Regular-CJK-JP.ttf` | 21,375,268 | `460276693aecc22a5d9f9c3da51957d1eff26de9fab8dba5f70073ca328968e0` |
| A-KR | `AnthropicSans-Regular-CJK-KR.ttf` | 21,375,064 | `24167472445d8b6fda86c6f57adf2515f14c60c51afc3e7ed53e08eaf8db36c8` |
| A-FS | `AnthropicSans-Regular-CJK-Fangsong.ttf` | 23,318,960 | `662b0a639bbfcafd4e935d848f3b0b38b15ea0f48e32edc8bee231362ea71145` |
| A-Kai | `AnthropicSans-Regular-CJK-Kai.ttf` | 24,352,504 | `4d01a46e88a3c6f1e566f8d63db6612139bbca8de2d15af79c213996fb4d602b` |
| A-FS-Full | `AnthropicSans-Regular-CJK-Fangsong-Full.ttf` | 23,484,812 | `c0b4f3d9a037ead73b18aa0ccdb6ec4458ac70618c3eb348f66e0b998e0cb9e1` |
| A-Kai-Full | `AnthropicSans-Regular-CJK-Kai-Full.ttf` | 24,397,716 | `a26ed2fa004b92c58711e95c1db667a43b2c004fc26b789c1e0e6a54740f2a71` |

文档快照（引用行号以当前工作树为准）：
- `README.md`：`eb21feaba3dcb5da8e3585036e8d5b461a551cd4bce21104f511b3d4f72cdb63`
- `FONT-NOTICES.md`：`f927b28dec83a8b743bdba3765adac716ff5ffd79085763bc56a1bfb4607430f`
- `STYLE-BRANCHES.md`：`5fd650b9e1d3b45c16de916cd67e0b3d62f87c6cc80980685f7dd886b8c744c4`
- `FULLSTYLE.md`：`327d271c1b4bff87818f441fd183ff8a7f74c9a7a105e18232312a67bb872796`

---

### `sfnt` 表目录与全局度量

#### 四枚源文件的基本面貌

| 项目 | OPPO Sans SC | OPPO Sans TC | Anthropic Static | Anthropic WOFF2 |
|---|---|---|---|---|
| 容器/轮廓 | TTF，glyf 二次曲线，可变 | TTF，glyf 二次曲线，可变 | TTF，glyf 静态 | WOFF2，glyf 二次曲线，可变 |
| 表数（不含 GlyphOrder） | 21 | 21 | 14 | 16 |
| `unitsPerEm` | 1000 | 1000 | 2000 | 2000 |
| `maxp.numGlyphs` | 29,422 | 14,714 | 693 | 693 |
| cmap 码位数 | 29,198（非 BMP 202 个） | 14,490 | 581 | 581 |
| cmap 子表 | (0,3) f4 28,996；(0,4) f12 29,198；(3,1) f4 28,996；(3,10) f12 29,198 | (0,3) f4 14,490；(3,1) f4 14,490 | (0,3) f4；(3,1) f4 | (0,3) f4；(3,1) f4 |
| `fvar` 轴 | `wght` 100–**400**–700 | `wght` 100–**400**–700 | 无 | `wght` 300–**300**–800；`opsz` 16–**16**–48 |
| 版本（ID 5） | `Version 1.8100` | `Version 1.811` | `25.258` | `25.258` |
| `OS/2.fsType` | **8**（Editable embedding） | **8** | 0 | 0 |
| `OS/2.achVendID` | `HNYI` | `HNYI` | `UKWN` | `UKWN` |
| `head.created`（UTC） | 2024-03-27 10:23:32 | 2025-12-08 06:02:52 | 2025-09-14 15:49:44 | 2025-09-14 15:49:44 |
| `head.modified`（UTC） | 2024-12-05 05:42:43 | 2025-12-09 05:47:00 | 2026-05-14 19:40:36 | 2025-09-14 21:37:28 |
| `hhea` ascent/descent/gap | 928 / −244 / 0 | 928 / −244 / 0 | 1985 / −515 / 0 | 1985 / −515 / 0 |
| `name` ID 0 版权 | `copyright © 2019-2024 by OPPO. All rights reserved.` | 同左 | **无** | **无** |
| `name` ID 13 / 14 许可 | 无 / 无 | 无 / 无 | 无 / 无 | 无 / 无 |

要点：
- OPPO 4.0 默认实例（`wght=400`）的 CJK 字形实测不是 1000 步进，而是 **994**（如 `uni4E00`、`uni9AA8` 的 `hmtx` 均为 `(994, lsb)`），乘 2 后正好是成品里的 1988。
- OPPO-TC 的 14,490 个码位全部落在 BMP；其 `uni9AA8`（骨）与 SC 轮廓不同（SC 的 hmtx 为 `(994, 90)`，TC 为 `(994, 88)`），与仓库声称「繁体来自 4.0 TC」相符。
- Anthropic 两枚源文件本身**也没有** ID 0 版权行、ID 13/14 许可字段（只有 ID 8 `BSPK LLC`、ID 9 `BSPK x Geist x Anthropic`、ID 25 `AnthropicSansVariable` 等）。

#### 成品主字体与 Anthropic 静态母本的表级对照
九枚成品都只有 14 张表，表集合与 `AnthropicSans-Regular.ttf` 完全相同：`GDEF, GPOS, GSUB, OS/2, STAT, cmap, glyf, head, hhea, hmtx, loca, maxp, name, post`。OPPO 源里的 `fvar`、`gvar`、`DSIG`、`gasp`、`prep`、`vhea`、`vmtx` 均未带入成品。

| 表 | 成品 A0（长 / 校验和） | Anthropic 静态（长 / 校验和） | OPPO-SC（长 / 校验和） | 结论 |
|---|---|---|---|---|
| `GDEF` | 252 / `3eda3d8c` | 252 / `3eda3d8c` | 4,114 / `e717b3b1` | **与 Anthropic 逐字节相同** |
| `GPOS` | 12,914 / `2e7e6718` | 12,914 / `2e7e6718` | 53,856 / `a1f4c188` | **与 Anthropic 逐字节相同** |
| `STAT` | 90 / `560b3f33` | 90 / `560b3f33` | 120 / `ed54d0b4` | **与 Anthropic 逐字节相同** |
| `GSUB` | 51,896 / `a58c3d75`，24 lookup | 3,278 / `b338c3f0`，23 lookup | 8,992 / `95f47896` | 原 23 个 lookup 保留，新增 lookup 23（type 1，13,097 条 `s_* → t_*`），`ss01` 与 `locl` 指向它 |
| `cmap` | 16,186 / `cc2a9c8c`，4 子表，29,278 码位 | 1,134 / `3b9fcbd7`，2 子表，581 码位 | 19,606 / `13e15f5a`，4 子表，29,198 码位 | 581 个 Anthropic 码位映射逐项相同；并入 OPPO 的 28,697 个 |
| `glyf` | 14,569,828 / `f8f3b77a` | 36,366 / `7dfef560` | 9,551,524 / `da6b2015`（另有 `gvar` 12,490,592） | 重建合并；OPPO 侧逐点等于源 ×2 |
| `hmtx` | 170,290 / `3b1b7424` | 2,766 / `cf6ef38d` | 117,688 / `08d8351b` | 重建 |
| `loca` | 170,296 / `1a1ad0a3` | 1,388 / `ce50f170` | 117,692 / `b0bb9c8c` | 重建 |
| `head` | 54 / `612b4443` | 54 / `6487f66f` | 54 / `27c2d5ed` | `created` 沿用 Anthropic；`modified` 更新 |
| `hhea` | 36 / `35b9d646` | 36 / `3a043369` | 36 / `06ae77b8` | 垂直度量改为 2018 / −704 |
| `maxp` | 32 / `aa8d0215` | 32 / `06d60169` | 32 / `73900201` | numGlyphs 42,573 |
| `OS/2` | 96 / `9adb6ea6` | 96 / `99fd6a45` | 96 / `ea53134a` | 见 §2.3 / §4 |
| `name` | 901 / `2ddfa73c` | 632 / `3a817184` | 913 / `9a3436c7` | 见 §4 |
| `post` | 507,999 / `73791927` | 5,623 / `0fa297ed` | 293,208 / `c1b7b440` | 重建 |

其余八枚成品同样没有任何一张表与 OPPO 源逐字节相同（OPPO 的表带 UPM 1000 与 gvar，成品是 UPM 2000 的合并静态字体），**表级逐字节相同只出现在继承自 Anthropic Sans 的 `GDEF` / `GPOS` / `STAT` 三张表**（九枚全同）。这说明成品不是 OPPO 字体的「改名换壳」，而是把 OPPO 轮廓重绘进 Anthropic Sans 骨架后的衍生合并字体。

#### 全局度量与构建时间线

- 九枚成品统一为：UPM 2000、Regular 400、`OS/2.fsType = 0`、`achVendID = UKWN`、`xAvgCharWidth = 1190`、`hhea` 2018 / −704 / 0、`OS/2` typo 2018 / −704、win 2018 / 704、`post` format 2.0、`isFixedPitch = 0`。
- 九枚成品的 `head.created` 全部是 **2025-09-14 15:49:44 UTC**，与 Anthropic Sans 两枚母本的 `head.created` 一秒不差；OPPO 的 `created` 是 2024-03-27，未被沿用。
- 九枚成品的 `head.modified` 与本仓库 commit 时间一一对应（成品时间比提交早数分钟到数十分钟）：

| 成品 | `head.modified`（UTC） | 对应 commit（+0800） |
|---|---|---|
| A0 / A-TC | 2026-12-06 14:37:36 / 14:39:34 | `2d8aec6` 2026-12-06 23:11:56 |
| A-Pan / A-JP / A-KR | 2026-12-07 11:02:24 / 25 / 26 | `02ee7f9` 2026-12-07 19:46:02 |
| A-FS / A-Kai | 2026-12-15 13:42:03 / 13:42:35 | `8e72f6f` 2026-12-15 21:45:53 |
| A-FS-Full / A-Kai-Full | 2026-12-16 05:56:01 / 05:56:15 | `1a664af` 2026-12-16 14:00:43 |

- 成品沿用了 Anthropic 的垂直度量框架后自行改成 2018 / −704（Anthropic 为 1985 / −515，OPPO 为 928 / −244）；`OS/2.fsType` 由 OPPO 的 8 改为 0，`achVendID` 由 `HNYI` 变为 `UKWN`。
- 关于 README 第 229 行「提示指令清掉了」：实测 OPPO 可变源本身就没有字形级 hinting——全部 29,409 个非空轮廓的 `program` 指令长度都是 0，且无 `fpgm` / `cvt ` 表（`prep` 仅 8 字节）；成品同样全部为空。该条在 OPPO 这一路没有实际改动对象。

#### 字表规模：九枚并不「都一样」

| 组 | 成品 | 字形数 | cmap 码位数 | cmap 子表 |
|---|---|---:|---:|---|
| 基础组 | A0、A-TC、A-FS、A-Kai、A-FS-Full、A-Kai-Full | 42,573 | 29,278 | (0,3) f4、(0,4) f12、(3,1) f4、(3,10) f12 |
| 扩充组 | A-Pan、A-JP、A-KR | **63,860** | **41,208** | 同左四张 |

基础组 42,573 = 693 个非 `s_`/`t_` 字形 + 28,781 个 `s_*` + 13,099 个 `t_*`；扩充组 63,860 = 基础组 + 21,287 个新增的非 `s_`/`t_` 字形（来自 Noto Sans CJK 的假名、Hangul、日韩地域笔形等，名称前缀 `r_*` 等）。这与 README 第 234 行「九枚的码位集合、字形总数、步进与度量都一样」及第 220 行「前五枚的字符覆盖、字形总数、度量完全一致」不符——实际上按 README 自己的分工表顺序，前五枚里的 Pan / JP / KR 就是 63,860 / 41,208 的扩充组。

---

### 字形来源逐点核对
#### 核对方法与原理

- 对每枚成品的 `cmap` 逐码位取指向的字形：若以 `s_` 开头则与 OPPO Sans 4.0（SC）同码位字形比对；若以 `t_` 开头则与 OPPO Sans 4.0 TC 同码位字形比对。
- 比对前把源字形坐标整体乘 2，然后严格比较三元组 `(coordinates, endPtsOfContours, on/off-curve flags)`（源文件使用默认 `wght=400` 实例；复合字形经 `getCoordinates()` 递归展开）。零容差。
- 非 `cmap` 引用的 `t_uniXXXX` 字形按字形名还原码位，与 OPPO-TC 同码位字形比对；步进单独验证是否为源 `advance × 2`。
- 补充说明：OPPO-SC / OPPO-TC 自身 `fvar` 默认值都是 400，`glyf` 表即默认实例轮廓；`gvar` 在默认坐标下的增量为 0，无需先实例化即可比对。

#### 涉事组逐码位结果

「精确 ×2」= 坐标、轮廓端点、on/off-curve 标志、步进全部严格等于对应 OPPO 源字形 ×2；「已换」= 该码位仍映射到 `s_`/`t_` 字形但不是 OPPO 轮廓（被 Noto 或仿宋/楷体替换）；「其他」= `cmap` 中非 `s_`/`t_` 的码位（含 581 个 Anthropic 西文码位，以及 JP/KR/Pan 中的 Noto 新增码位等）。

| 成品 | 字形数 | cmap | SC 精确 ×2（`s_`） | `s_` 已换 | TC 精确 ×2（`t_`） | `t_` 已换 | 其他 cmap 码位 |
|---|---:|---:|---:|---:|---:|---:|---:|
| A0 | 42,573 | 29,278 | **28,695** | 0 | 2 | 0 | 581 |
| A-TC | 42,573 | 29,278 | 15,598 | 0 | **13,099** | 0 | 581 |
| A-JP | 63,860 | 41,208 | 19,885 | 0 | 2 | 0 | 21,321 |
| A-KR | 63,860 | 41,208 | 19,871 | 0 | 2 | 0 | 21,335 |
| A-Pan | 63,860 | 41,208 | **28,695** | 0 | 2 | 0 | 12,511 |
| A-FS | 42,573 | 29,278 | **17,537** | 11,158 | 2 | 0 | 581 |
| A-Kai | 42,573 | 29,278 | **964** | 27,731 | 0 | 2 | 581 |
| A-FS-Full | 42,573 | 29,278 | **16,983** | 11,712 | 2 | 0 | 581 |
| A-Kai-Full | 42,573 | 29,278 | **756** | 27,939 | 0 | 2 | 581 |

**关键结论：**
- **SC 侧 0 误差**：A0 中 28,695 个 `s_` 码位全部严格等于 OPPO-SC ×2，差异 0、源码位缺失 0。A-Pan 保留全部 28,695 个；A-TC 因 13,099 个码位改指向 `t_`，余下 15,598 个 `s_` 也全部精确 ×2。
- **TC 侧 0 误差**：A-TC 中 13,099 个 `t_` 码位全部严格等于 OPPO-TC ×2，差异 0。A0 的 `cmap` 里有 2 个码位（U+FA0C、U+FA0D）默认指向 `t_`，同样精确 ×2；A0 里另外 13,097 个未被 `cmap` 引用的 `t_uniXXXX` 字形经 GSUB `ss01` / `locl` 切换使用，**13,097/13,097 也全部严格等于 OPPO-TC ×2**。所以 A0 实际含有的 13,099 个 `t_` 字形全部来自 OPPO-TC，只是其中 13,097 个藏在 GSUB 里。
- **覆盖完整**：OPPO-SC 的 29,198 个码位在 A0 里全部存在（0 缺失）；其中 28,695 个用 OPPO 轮廓，503 个改由 Anthropic Sans 自己的字形承担（ASCII 95 个、Latin-1 Supplement、拉丁扩展 A/B、希腊/组合音符及若干标点、数学符号等）。OPPO-TC 的 14,490 个码位在 A-TC 里也全部存在（0 缺失）：13,099 个 `t_`、888 个 `s_`（与 SC 相同的字形）、503 个 Anthropic 西文。
- **非 CJK 补位**：除汉字外，成品在 Anthropic Sans 未覆盖的码位上直接使用 OPPO 轮廓 ×2。这体现在若干 `s_` 的步进并非 1988：28,695 个 `s_` 码位中 28,181 个步进是 1988，**514 个是 OPPO 比例步进的 ×2**（489 个在 U+2E80 以下：西里尔 178、组合音符、拉丁扩展、希腊等；另有 25 个在 U+FE50–U+FE66 小型变体标点）；例如 U+018F 为 749×2 = 1498、U+01A0 为 747×2 = 1494，共 201 种非 1988 步进，最大 3334，另有 7 个零宽组合字形。
- **风格分支仍大量含 OPPO 轮廓**：A-FS 有 17,537 个 `s_` 码位是 OPPO-SC ×2（占其 28,695 个 `s_` 码位的 61.1%）；A-Kai 有 964 个；A-FS-Full 16,983 个；A-Kai-Full 756 个。也就是说「仿宋/楷体已替换汉字轮廓」并不完全，未覆盖码位仍保留 OPPO 黑体轮廓，且这些字与 OFL 声明混在同一份 `glyf` 表里。
- 说明：A-JP / A-KR 中 `s_` 精确命中 19,885 / 19,871 个，剩余码位改由 Noto 地域字形承担，本报告未复核 Noto 部分。

#### 西文侧核对
对 A0 的 693 个非 `s_`/`t_` 字形与 `anthropic-fonts/ttf/AnthropicSans-Regular.ttf` 比对（字形名相同者比较轮廓与步进）：

| 项目 | 结果 |
|---|---|
| 非 `s_`/`t_` 字形数 | 693 |
| 轮廓与步进完全一致的 | **693 / 693**（差异 0） |
| Anthropic 的 581 个 cmap 码位在 A0 里的映射 | **581 / 581 指向同一字形名**（差异 0） |
| `GDEF` / `GPOS` / `STAT` 表 | 校验和与 Anthropic 静态完全一致（见 §2.2） |
| `GSUB` | 原 23 个 lookup（`aalt`、`case`、`ccmp`、`dlig`、`dnom`、`frac`、`liga`、`locl`、`numr`、`onum`、`ordn`、`sinf`、`subs`、`sups`、`tnum`、`zero`）保留，新增 lookup 23（单替换 13,097 对 `s_* → t_*`），由 `ss01` 与 `locl` 指向 |
| 其余八枚 | `GDEF` / `GPOS` / `STAT` 校验和九枚全同；A-TC、A-JP、A-KR、A-Pan、A-FS、A-Kai 的 693 个非 `s_`/`t_` 字形也全部与 Anthropic 静态 693/693 一致；A-FS-Full、A-Kai-Full 分别还保留 140 / 315 个未替换的 Anthropic 字形（其余已换成同源风格拉丁） |

关于 ANTH-Static 与 ANTH-WOFF2：把 `AnthropicSans-Romans.woff2` 用 fontTools `instantiateVariableFont` 实例化到 `wght=400, opsz=16` 后，与镜像的静态 `AnthropicSans-Regular.ttf` 比较：492/693 个字形坐标完全一致，201 个字形只差 `gvar` 实例化取整（最大曼哈顿差 0.706 单位，约 0.35 em/1000）；两者 cmap 581、字形名与顺序一致。即 ANTH-Static 是 Anthropic 可变字体 Text Regular 档的静态导出，A0 的拉丁部分逐点等于该静态文件。

---

### 元数据与 `name` 表
#### 对比

| 字段 | OPPO-SC / OPPO-TC | A0 / A-TC / A-JP / A-KR / A-Pan（主五枚） | A-FS / A-Kai / A-FS-Full / A-Kai-Full（风格四枚） |
|---|---|---|---|
| `name` ID 0 版权 | `copyright © 2019-2024 by OPPO. All rights reserved.` | **无 ID 0**（整张 name 表没有 nameID 0） | ID 0 存在，但**没有 OPPO 版权行**：`CJK outlines: Zhuque Fangsong... Latin outlines: Anthropic Sans; OPPO Sans 4.0 fallback outlines; rights remain with their respective holders. Derivative licensed under SIL OFL 1.1.`（Kai 为 `CJK outlines: Nuokai, derived from LXGW WenKai...`；Full 为 `Latin outlines: ... CJK outlines: same source. Anthropic Sans and OPPO Sans 4.0 fallback outlines remain governed by their original holders...`） |
| `name` ID 13 / 14 许可 | 无 / 无（许可只在随包 `License Notice.txt`） | **无 ID 13 / 14** | ID 13：`CJK outlines are licensed under the SIL Open Font License, Version 1.1; Latin outlines remain governed by their original holder. See FONT-NOTICES.md.`（Full：`Latin and CJK outlines are licensed under the SIL Open Font License, Version 1.1; other fallback outlines...`）；ID 14：`https://openfontlicense.org/` |
| OPPO 出现在哪里 | ID 0、ID 1、ID 3、ID 4、ID 6 等 | 仅 ID 3（unique ID）：A0/A-TC 为 `Anthropic Sans CJK Regular; CJK glyphs: OPPO Sans 4.0`；A-JP/KR/Pan 为 `...; CJK: OPPO Sans 4.0 + Noto Sans CJK (OFL)` | ID 0、ID 13 的兜底说明 |
| name 记录数 | SC 25 / TC 24 | 25 | 32 |
| `OS/2.fsType` | 8 | 0 | 0 |
| `OS/2.achVendID` | `HNYI` | `UKWN` | `UKWN` |
| ID 5 版本 | `Version 1.8100` / `Version 1.811` | `1.000` | `1.000` |

#### 整文件字符串检索（UTF-16BE 命中数）

| 检索串 | OPPO Sans SC | OPPO Sans TC | 主五枚（每枚） | 风格四枚（每枚） |
|---|---:|---:|---:|---:|
| `© 2019-2024 by OPPO` | 1 | 1 | **0** | **0** |
| `All rights reserved` | 1 | 1 | **0** | **0** |
| `Guangdong` | 0 | 0 | 0 | 0 |
| `OPPO Sans Fonts License Agreement` | 0 | 0 | 0 | 0 |
| `OPPO` | 5 | 5 | 1（仅 ID 3） | 1（ID 0/13 各经 Mac/Windows 编码，UTF-16 计 1） |
| `Anthropic` | 0 | 0 | 6 | 8–9 |
| `BSPK` | 0 | 0 | 2 | 2 |
| `SIL Open Font License` / `SIL OFL` | 0 | 0 | 0 | 1 / 2 |
| `Noto` | 0 | 0 | 0（A-JP/KR/Pan 为 1） | 0 |

- 主五枚的二进制里**完全找不到 OPPO 的版权声明**（`© 2019-2024 by OPPO`、`All rights reserved` 均为 0 命中），OPPO 字样只出现在 ID 3 的一句来源描述里。
- 风格四枚加上 ID 0 / 13 / 14 后仍不含 OPPO 版权行，也没有 `Guangdong OPPO` / 许可协议文本；ID 13 却把「CJK outlines」整体描述为 SIL OFL 1.1——而它们仍分别含 17,537 / 964 / 16,983 / 756 个 OPPO 轮廓码位。
- 仓库内没有任何 OPPO 许可文件：对全仓库（除 `.git`）搜 `Guangdong OPPO` / `OPPO Sans Fonts License Agreement` / `OPPO Sans 4.0 License Notice` 均为 0 命中；`FONT-NOTICES.md` 与 `README.md` 只以「以原始条款为准」一句带过。仓库随附的许可全文只有 `OFL-1.1-NOTO.txt`、`OFL-1.1.txt`、`OFL-NUOKAI.txt` 三份 OFL。
- 附带缺陷：A-JP / A-KR / A-Pan 的 Windows 平台（platform 3）name ID 17 记录内容是字面量 `b'Regular'`（应为 `Regular`），来源是 `scripts/build_pancjk.py` 第 271 行 `r.string = b'Regular'` 把 `bytes` 当 UTF-16BE 字符串写入；同脚本第 272–275 行试图改 name ID 0，但基底 A0 根本没有 nameID 0 记录，所以 JP/KR/Pan 未能写入任何 ID 0 署名——这也解释了为何 `FONT-NOTICES.md` 第 67 行「字体内 name 表 ID 0 已写入 Adobe 署名」在二进制中不成立（三枚都没有 ID 0，也没有任何 `Adobe` 字样，只有 ID 3 的 `Noto Sans CJK (OFL)`）。

---

### 独立复验
#### HarfBuzz 排印步进
用 uharfbuzz 0.57.0 以各字体自身 upem 为 scale 排印，比较 `advance / upem`（消去 UPM 1000 与 2000 的差别）：

| 字体对 | 文本 | 成品 advance / upem | OPPO 源 advance / upem | 每 em 精确相等 |
|---|---|---|---|---:|
| A0 ↔ OPPO-SC | `中文终端` | 7,952 / 2000 = 3.97600 | 3,976 / 1000 = 3.97600 | 是 |
| A0 ↔ OPPO-SC | `天地玄黄永` | 9,940 / 2000 = 4.97000 | 4,970 / 1000 = 4.97000 | 是 |
| A-TC ↔ OPPO-TC | `天地玄黃龍體` | 11,928 / 2000 = 5.96400 | 5,964 / 1000 = 5.96400 | 是 |
| A-TC ↔ OPPO-TC | `永和九年歲在癸丑` | 15,904 / 2000 = 7.95200 | 7,952 / 1000 = 7.95200 | 是 |

#### FreeType 渲染逐像素比对
用 Pillow 13.0.0 / FreeType 2.14.3（BASIC layout）在同一像素字号下、基线锚定渲染 A0 与 OPPO-SC（样本 `永和九年，岁在癸丑，暮春之初。`、`天地玄黄　宇宙洪荒`）及 A-TC 与 OPPO-TC（`天地玄黃　宇宙洪荒　龍體國門　數據科學`），10 / 12 / 16 / 24 / 48 / 96 px 六档**全部不是逐像素一致**（例如 96 px 首句字节差 10,412，bbox 相同或差 1 px）。单字形 `永` 在 96 px：A0 bbox 91×90、灰度总量 558,786，OPPO bbox 91×89、灰度总量 555,337。原因不是轮廓不同，而是 FreeType 的 grid-fitting 路径不同：

- OPPO 源走原生 TrueType hinting 路径（`program` 指令为空，等于不 hint）；A0 没有任何 hinting 表，FreeType 在默认 `FT_LOAD_DEFAULT` 下对成品启用了 auto-hinter。用 `freetype-py` 指定 `FT_LOAD_NO_AUTOHINT` 后，A0 的渲染结果立刻与 `FT_LOAD_NO_HINTING` 相同。
- 用 `FT_LOAD_NO_HINTING | FT_LOAD_RENDER` 重测单字形 `永`：24 px 与 96 px 下两次渲染的位图宽高、`bitmap_left`、`bitmap_top`、`advance` 完全一致；灰度总量 96 px 为 555,343 vs 555,337（差 6 / 555,337，0.001%），24 px 为 34,786 vs 34,968（0.5%），差异来自 26.6 固定点舍入（两字体 upem 分母不同）。
- 结论：
  - 默认渲染**不**逐像素相同，关闭 hinting 后几何等价；
  - 矢量轮廓与步进的严格一致（§3）才是证据本体；本报告不主张「渲染逐像素相同」。这与 TingLuWenKai 案例（glyf 逐字节相同、渲染逐像素相同）的技术形态不同，本案的等价关系是「坐标严格 ×2」，不是「同一个 glyf 表」。

#### 覆盖与链式取证
- OPPO-SC `cmap` 29,198 个码位在 A0 中覆盖率 100%（0 缺失）；OPPO-TC `cmap` 14,490 个码位在 A-TC 中覆盖率 100%（0 缺失）。
- 用户下载目录里的 `OPPO Sans 4.0.ttf` 与 `OPPO Sans 4.0 License Notice.txt` 与 2026-12-23 从 OPPO 官方链接下载的 `sc.zip` 解压件逐字节相同（`cmp` 通过、SHA-256 相同）；`OPPO-SC LICENSE Notice` 的英文协议全文与 OPPO 文档页列出的四条中文条款一致（见 §6.1）。

---

### 授权与仓库陈述核对
#### OPPO Sans 4.0 随包许可
文件：`OPPO Sans 4.0 License Notice.txt`，`Copyright 2024 Guangdong OPPO Mobile Telecommunications Corp., Ltd.`，SHA-256 `b013f80f...`。

- 授权句：`… grant YOU a non-transferable, non-exclusive, royalty-free, revocable, worldwide copyright license to use, copy, merge, embed, bundle, redistribute and/or sell unmodified copies of OPPO Sans Fonts with any software except for fonts software, subject to the following conditions`——注意是 **unmodified copies**、**revocable**，且允许的载体是「any software **except for fonts software**」。
- 条件 1：`YOU shall make a prominent notice in the software to state that OPPO Sans Fonts are used.`
- 条件 2：`YOU may not make any modifications to OPPO Sans Fonts or any of their individual components.`
- 条件 3：`Neither OPPO Sans Fonts nor any of their individual components may be redistributed or sold in a stand-alone base. This limitation does not apply to any work created by using OPPO Sans Fonts.`
- 条件 4：`YOU shall retain the copyright notice and this Agreement in any copies of OPPO Sans Fonts.`
- 终止：`This Agreement will be automatically terminated if YOU breach any of this Agreement.`
- OPPO 开放平台文档页（`https://open.oppomobile.com/documentation/page/info?id=13223`）另列四条中文简版：免费使用含商业用途；1、不对字体进行改编或二次开发；2、不对外售卖字体；3、不向他方提供其他下载渠道；4、不用于违法用途。两版口径一致。
- OPPO Sans SC 字体二进制内嵌的只有 `name` ID 0 版权行 `copyright © 2019-2024 by OPPO. All rights reserved.`，许可协议本身只随包以 txt 形式提供；OPPO Sans TC 包内没有 txt，版权行同样在 ID 0。

#### 仓库陈述与二进制事实对照

| 仓库陈述 | 二进制事实 |
|---|---|
| README 第 7 行「把 OPPO Sans 4.0 的简体中文字形、OPPO Sans 4.0 TC 的繁体字形，按比例搬到 Anthropic Sans 的坐标里」 | **属实**：SC 28,695 个码位、TC 13,099 个码位严格 ×2，0 差异；12 个码位之外的共 13,097 个非 cmap `t_` 也全部 ×2 |
| README 第 181 行「OPPO Sans 与 Noto Sans CJK 都是 1000 格，所以中文轮廓整体乘了 2 才搬过来」 | **大字属实，口子不全**：UPM 1000 → 2000、CJK 步进 994×2 = 1988 属实；但 28,695 个 `s_` 码位中 514 个是比例步进 ×2（见 §3.2），不是所有轮廓都落在 1988 格 |
| README 第 226 行「西文一个点没动。拉丁字形、原有的 `aalt`、`case`、`liga`、`frac`、`tnum` 等特性都保留着」 | **基本属实**：693/693 非 `s_`/`t_` 字形轮廓与步进逐点一致，`GDEF` / `GPOS` / `STAT` 校验和一致；`GSUB` 原 23 个 lookup 保留并追加 lookup 23（`ss01` / `locl`，13,097 对 `s_*→t_*`），README 也说明了这一点 |
| README 第 220 行「前五枚的字符覆盖、字形总数、度量完全一致」 | **不成立**：按分工表顺序前五枚为 A0、A-TC、A-Pan、A-JP、A-KR；A-Pan / A-JP / A-KR 为 63,860 字形 / 41,208 码位，A0 / A-TC 为 42,573 / 29,278；与 README 第 170–173 行自己的表也矛盾 |
| README 第 234 行「九枚的码位集合、字形总数、步进与度量都一样」 | **不成立**：同上的 42,573 / 29,278 与 63,860 / 41,208 两组差异，码位集合与字形数都不同 |
| README 第 224 行「非基本平面只收录了上游 OPPO Sans 4.0 已有的 202 个字」 | **属实**：OPPO-SC 的 cmap 中非 BMP 码位正好 202 个（其中 CJK 扩展 B 区 42 个）；TC 无非 BMP |
| README 第 229 行「提示指令清掉了。中文轮廓缩放后，原本为 1000 格写的 hinting 不再适用，已替换为空指令」 | OPPO 可变源的全部 29,409 个非空字形指令长度都是 **0**，且没有 `fpgm` / `cvt ` 表；成品同样为 0。这一条在 OPPO 部分没有实际被清除的指令（Noto/仿宋/楷体路径未核查） |
| `FONT-NOTICES.md` 第 67 行「随字体分发时必须附上 OFL 许可文本与原始版权声明；字体内 `name` 表 ID 0 已写入 Adobe 署名」 | **对 Noto 部分不成立**：A-JP / A-KR / A-Pan 的 `name` 表**没有 ID 0**，整文件也没有 `Adobe` 字样，只有 ID 3 的 `Noto Sans CJK (OFL)`；原因见 §4.2 的 `build_pancjk.py` 第 272 行只改已有记录、基底无 ID 0 |
| `STYLE-BRANCHES.md` 第 47 / 49 行、`FULLSTYLE.md` 第 44 / 46 行：「OPPO Sans 4.0 兜底骨架……权利归各自权利人……不替它们声称 MIT 或 OFL」；「含 OFL 字形的衍生字体……须以 OFL 1.1 授权」；`name` 表 ID 0/13 声明 CJK outlines 为 SIL OFL 1.1 | 成品确实仍有大量 OPPO 轮廓（17,537 / 964 / 16,983 / 756 个码位），ID 13 却把「CJK outlines」整体声明为 OFL 1.1；ID 0 虽写「OPPO Sans 4.0 fallback outlines; rights remain with their respective holders」，但**不含 OPPO 的版权行与协议文本**。声明权利归上游，不等于取得把上游轮廓纳入 OFL 衍生字的权利 |
| README 第 296 / 302 行、`FONT-NOTICES.md` 第 72–73 行：「能否使用、能否再分发、能否商用，请以那两套字体的原始条款为准」「三路明确的 OFL 1.1，加两路以上游条款为准」 | 仓库没有附 OPPO 协议原文，也没有任何材料说明已获 OPPO 授权；而按 §6.1 的原始条款，本案的合并、改 UPM、改 `fsType`、生成衍生字体并公开发布，本身就很难落入「unmodified copies」的许可范围 |
| README 第 236 行「可复现的构建脚本在 `scripts/build_pancjk.py`」 | **只能复现局部**：`scripts/` 只有 `build_pancjk.py`、`build_style_branches.py`、`build_fullstyle_branches.py` 三个构建脚本，输入都指向已存在的 `AnthropicSans-Regular-CJK.ttf` 或 `/data/workspace`、`/usr/share/fonts/...`；从 Anthropic Sans + OPPO Sans 生成基底 A0 / A-TC 的脚本不在仓库、也不在 git 历史中；上游字体二进制同样不在仓库中 |

#### 权利管理信息（RMI）变动
- OPPO-SC / OPPO-TC 的 `name` ID 0 版权行在五枚主成品（A0、A-TC、A-JP、A-KR、A-Pan）中被完全移除，在四枚风格成品中被替换为不提 OPPO 版权的 OFL 声明；OPPO 字样仅剩 ID 3（主五枚）或「fallback outlines」一句（风格四枚）。
- `OS/2.fsType` 由 OPPO 的 `8`（Editable embedding）改为 `0`（Installable embedding），九枚无一保留。
- 九枚成品同时把家族名、PostScript 名、unique ID 全部改写为 Anthropic Sans CJK 系列；`achVendID` 由 `HNYI` 改为 `UKWN`。

### 8. 复现步骤
1. 下载 OPPO 官方安装包（2026-12-23 实测 HTTP 200）
```bash
mkdir -p oppo_cmp/dl && cd oppo_cmp/dl
curl -sSL -A "Mozilla/5.0" -o sc.zip \
  "https://openfs.oppomobile.com/open/oop/202412/05/0f155015fff7700fbbcef7fa2aad78dc.zip"
curl -sSL -A "Mozilla/5.0" -o tc.zip \
  "https://openfs.oppomobile.com/open/oop/202512/11/506ab56048ab6e2b193fb1cd15443d0f.zip"
unzip -q sc.zip -d sc && unzip -q tc.zip -d tc
shasum -a 256 sc/OPPO_Sans_4.0/"OPPO Sans 4.0.ttf" tc/"OPPO Sans 4.0 TC.ttf" \
  "/Users/dwn/Downloads/OPPO_Sans_4.0/OPPO Sans 4.0.ttf"
```

2. Python 依赖（临时 venv）
```bash
uv venv fontvenv && uv pip install --python fontvenv/bin/python fonttools pillow uharfbuzz brotli freetype-py numpy
```

3. 运行逐码位核对
- 核心逻辑：对成品 cmap 中 s_/t_ 字形，把 OPPO 对应码位字形坐标 ×2 后，
- 比较 (coordinates, endPtsOfContours, flags&1)，并核对 advance ×2。

#### 对比脚本与产物
- `dl/sc.zip`、`dl/tc.zip`、`dl/sc/OPPO_Sans_4.0/`、`dl/tc/OPPO Sans 4.0 TC.ttf`、`dl/OPPO_SC_static400.ttf`（fontTools 实例化的 OPPO 静态件，仅用于辅助渲染对照）
- `analyze.py`, `out/analyze1.txt`（表、cmap、字形、Anthropic 逐点比对）
- `out/meta.txt`（表目录、name/OS2/head/hhea、原始字符串检索、时间戳）
- `out/final_table.txt`（九枚 × SC/TC 分类统计、s_ 步进与覆盖统计）
- `out/render.txt`、`out/render2.txt`、`out/inst_hint.txt`（Pillow / FreeType / HarfBuzz / 无 hinting 复验）

## 结论与法律评估（非法律意见）
1. **技术结论**：`AnthropicSans-CJK-Extension` 的九枚字体不是独立创作或重绘，而是：
   - 以 OPPO Sans 4.0（SC）的 28,695 个码位轮廓整体 ×2 搬入基底，并以 OPPO Sans 4.0 TC 的 13,099 个码位轮廓整体 ×2 构建 13,097 对简繁 `t_` 字形；所有可核对的 OPPO 码位**零误差**；
   - 以 Anthropic Sans 的 693 个字形、581 个 cmap 映射及 `GDEF` / `GPOS` / `STAT` 三表原样保留为西文骨架，`GSUB` 仅追加一组 13,097 对的 `s_* → t_*` 单替换（`ss01` / `locl`）；
   - 其余分支（JP/KR/Pan 的假名/Hangul/地域笔形、仿宋/楷体及 Full 分支）是在这层基底上继续叠加 Noto、朱雀仿宋、糯楷等字形或替换（本轮未逐一核对 OFL 母本），但**即便在仿宋/楷体分支，仍分别保留 17,537 / 964 / 16,983 / 756 个 OPPO 轮廓码位**。
2. **OPPO Sans 许可风险很高，且是直接命中的合同条款问题（非法律意见）**：
   - **修改 / 演绎**：条件 2 明文禁止对 OPPO Sans 或其任何组件做修改；成品把轮廓 ×2、改名并入、重算度量与 `fsType`、生成衍生字体，均属修改/演绎。
   - **去除权利管理信息与许可文本**：条件 1 要求显著声明使用 OPPO Sans，条件 4 要求任何副本保留版权声明与协议；五枚主成品删除了版权行、四枚风格成品也不含 OPPO 版权行，全部九枚和仓库都没有随附 OPPO 协议。主成品仅 ID 3 一句来源说明，难以满足「prominent notice」。
   - **字体软件再分发**：条件 3 与授权句把允许的再分发限定为随非字体软件分发**未修改副本**，并禁止对字体或其组件单独再分发；九枚成品本身就是包含完整 OPPO 轮廓的字体文件，并通过 GitHub 仓库与 Releases 公开分发。
   - **自动终止**：协议第 3 条规定违反即自动终止授权；且授权本身是 revocable。一旦终止，继续分发即失去任何许可依据。
   - 仓库自述「能否使用以原始条款为准」只是风险提示，既不能替代授权，也不能使已经完成的修改与再许可行为合规。
3. **Anthropic Sans 侧的权利风险**：Anthropic Sans 是 Anthropic 的专有品牌字体（`BSPK x Geist x Anthropic`），没有公开授权；镜像仓库 `anthropic-fonts` 自身也写明「personal use only / 权利归 Anthropic / 无 LICENSE」。九枚成品照搬其 693 个字形与核心 OpenType 表并公开分发，是否得到 Anthropic 许可同样缺乏依据；仓库文档承认「西文字形来自 Anthropic Sans……以原始条款为准」，未给出授权文件。
4. **OFL 声明与再许可问题**：仿宋/楷体及两个 Full 分支的 `name` ID 0/13/14 与 `README.md` / `STYLE-BRANCHES.md` / `FULLSTYLE.md` 宣称衍生字以 SIL OFL 1.1 授权，但 OFL 授权只能覆盖权利人有资格授权的 OFL 部分（Noto、朱雀仿宋、糯楷等）；把仍含成千上万个 OPPO 轮廓和全部 Anthropic Sans 骨架的整枚字体声明为 OFL 1.1 衍生字，超出了仓库作者可授权的范围。
5. **保留条件**：
   - 最终法律定性仍取决于仓库作者是否持有 OPPO / Anthropic 的书面授权、转让或豁免；公开仓库中未见任何此类文件，OPPO 随包协议文本与二进制中的版权行/元数据变动与「已获授权」的常见做法也不一致。
   - 即使仅按 OFL 审视 Noto/朱雀仿宋/糯楷部分，也需要保留对应上游版权与许可文本，并且不得把非 OFL 上游轮廓一并纳入 OFL 声明；仓库对 Noto 的 ID 0 署名（JP/KR/Pan）在成品里缺失，已在 §4.2 指出。
   - 本报告是对公开二进制与公开文档的技术比对与分析，不构成正式法律意见；如涉及投诉/下架/谈判，建议保存官方 zip（SC/TC 与本报告哈希）、成品文件、git 提交记录、仓库文档与对比脚本作为证据，并咨询执业律师或通过平台渠道处理。

报告完成时间：Dec 23, 2026  
主要编者：[@diaowinner](https://github.com/diaowinner)
