> [!CAUTION]
> **BAD NEWS 悲报：**  
> It's found that the original repository was deleted or hidden in 29 Dec 2026, 16:50 (UTC). (Probably) it was deleted around 4:00 (UTC), according to original author. The backup repository is now added and redirected.  
>   
> 原存储库在 2026 年 12 月 30 日 00:50 (UTC+8) 时被发现已删除或隐藏。根据作者自述，删除于 2026 年 12 月 29 日中午 (UTC+8) 。备份版本链接已新增并重定向。

> [!NOTE]
> **FAST NEWS 速报：**（更新于 2026-12-30）  
> It's found that the sections for [*danmaku*s](https://en.wikipedia.org/wiki/Danmaku_subtitling) and comments of related video(s) have been closed since 29 Dec 2026, 00:54 (UTC) or earlier.  
> To avoid that the related videos being deleted or hidden, we are taking measures to archive videos with related informations, retaining evidence genuinely exists/-ed in this incident.
> 
> 据部分网友反馈，自 2026 年 12 月 29 日 08:54 (UTC+8) 起，该项目所涉相关视频弹幕及评论区已被关闭。  
> 为防止涉事视频在后续被删除或隐藏，我们将存档涉事视频及其相关信息以保留证据真实存在于此事件。

# 虚假开源字体事件之「汀鹭文楷」
## 简介
GitHub 项目 `Euphrosina/TingLuWenKai` 疑似未经授权使用「仓耳今楷 05 W03」「仓耳今楷 05 W04」并以 SIL OFL 1.1 发布，经群众发现后，曾通过相关视频评论区、仓库 Issue 等途径揭露此问题，但均被删除，Issue 功能被关闭。 

## 项目情况
~~原始 GitHub 仓库：[https://github.com/Euphrosina/TingLuWenKai]~~（12 月 30 日已被删除或隐藏）  

Fork 备份仓库：https://github.com/Scratchbin/TingLuWenKai-archive-261226-1

当前主分支 commit：`30104b69b47d11255fc0b2c025a37ba046244baa`（2026-12-23）

仓库内直接包含涉事字体文件：
- `fonts/TingLuWenKai-Regular.ttf`
- `fonts/TingLuWenKai-Light.ttf`

该仓库的 README、字段说明及 OFL.txt 将字体作者写为「穗穗念」，以 SIL Open Font License 1.1 发布，并声明保留字体名「汀鹭文楷」「TingLuWenKai」。仓库的 GitHub 许可标识也被识别为 OFL-1.1。

## 技术比对
使用工具：FontTools 4.69.1、Pillow 13.0.0（FreeType 2.14.3）、Python 3.13 / 3.15

### 对比对象
为便于表述，后续表述中将涉事组相关文件记作 A，对照组相对应的文件记作 B.

| 代号 | 文件 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| A-Regular | `TingLuWenKai/fonts/TingLuWenKai-Regular.ttf` | 27,768,344 | `7389c2be321adc761d37f335ad00223dbc7747728530cab9d19adf62e62b0c7b` |
| B-W04 | `仓耳今楷05-W04.ttf` | 27,759,728 | `ef34724937baf938fb35a079d3b7f8f175cf56070870e60b90e02a96a633d27f` |
| A-Light | `TingLuWenKai/fonts/TingLuWenKai-Light.ttf` | 26,994,204 | `c1e268c623ee35ff29e7026bcf5ecd97c37741b0ccab028ad1464ff4d694d730` |
| B-W03 | `仓耳今楷05-W03.ttf` | 26,984,844 | `081e62245437a959b5ef31bd899a5d55a172aeb33f92cd5c89c3d8e155ad7c89` |

仓耳原文件下载自官网（2026-12-23 下载，HTTP 200）：

- `https://www.tsanger.cn/download/%E4%BB%93%E8%80%B3%E4%BB%8A%E6%A5%B705-W04.ttf`
- `https://www.tsanger.cn/download/%E4%BB%93%E8%80%B3%E4%BB%8A%E6%A5%B705-W03.ttf`
- 产品页：`https://tsanger.cn/product/48`（05-W04）、`https://tsanger.cn/product/47`（05-W03）

---

### `sfnt` 表目录对照
#### 涉事组 Regular 与「仓耳今楷05-W04」对照

两者均为 TrueType（sfnt 版本 `0x00010000`）。A 有 16 张表，B 有 17 张表（B 多 `DSIG`）。

| 表 | A 长度 | B 长度 | A 校验和 | B 校验和 | 结果 |
|---|---:|---:|---|---|---|
| `GDEF` | 28 | 28 | `725f7249` | `725f7249` | **逐字节相同** |
| `GSUB` | 276 | 276 | `17a088cf` | `17a088cf` | **逐字节相同** |
| `OS/2` | 96 | 96 | `67916c68` | `67996c68` | DIFF（1 字节） |
| `cmap` | 3,582 | 3,600 | `40ec6476` | `a64a73b7` | DIFF（语义相同） |
| `cvt ` | 168 | 168 | `28041009` | `28041009` | **逐字节相同** |
| `fpgm` | 3,596 | 3,596 | `622f037f` | `622f037f` | **逐字节相同** |
| `gasp` | 8 | 8 | `00000010` | `00000010` | **逐字节相同** |
| `glyf` | 27,228,000 | 27,228,000 | `63d5d489` | `63d5d489` | **逐字节相同** |
| `head` | 54 | 54 | `2820c791` | `23553b60` | DIFF（8 字节） |
| `hhea` | 36 | 36 | `079e7239` | `079e7239` | **逐字节相同** |
| `hmtx` | 116,094 | 116,094 | `62d01d35` | `62d01d35` | **逐字节相同** |
| `loca` | 116,256 | 116,256 | `8294c368` | `8294c368` | **逐字节相同** |
| `maxp` | 32 | 32 | `754e1a4a` | `754e1a4a` | **逐字节相同** |
| `name` | 10,856 | 2,199 | `13ed2bee` | `313c47cd` | DIFF（整表重写） |
| `post` | 288,770 | 288,770 | `f89f08a2` | `f89f08a2` | **逐字节相同** |
| `prep` | 214 | 214 | `8acd9c1e` | `8acd9c1e` | **逐字节相同** |
| `DSIG` | — | 8 | — | — | A 删除（B 为 8 字节空签名占位 `00000001 00000000`） |

- 逐字节相同的表合计 **27,753,478 字节**，占 A 全部表数据（27,768,076 字节）约 **99.95%**。
- `glyf` 表 SHA-256：两边均为 `225da4237aaa533836a1aa631ca84a9b9cba0d6c481e8be257cbb9182a8b433e`。
- 文件大小差：A − B = +8,616 字节（主要是 `name` +8,657、`cmap` +18、`DSIG` −8，其余为表重排 padding）。

#### 2.2 涉事组 Light 与「仓耳今楷05-W03」对照
差异模式与 Regular 完全一致：

| 表 | A 长度 | B 长度 | 结果 |
|---|---:|---:|---|
| `glyf` | 26,453,880 | 26,453,880 | **逐字节相同**（校验和 `774df49f`；SHA-256 `ca93e4a74d75030e9dad467df614d08f5b305751af39b0f3920744d94391b05a`） |
| `loca` / `hmtx` / `hhea` / `maxp` / `post` / `GSUB` / `GDEF` / `cvt ` / `fpgm` / `prep` / `gasp` | — | — | **逐字节相同** |
| `OS/2` | 96 | 96 | DIFF：仅 `fsType`（8→0） |
| `cmap` | 3,582 | 3,600 | DIFF：重编码，映射完全一致（段数 282 vs 292） |
| `head` | 54 | 54 | DIFF：仅 `checkSumAdjustment` 与 `modified` |
| `name` | 10,836 | 1,433 | DIFF：整表重写 |
| `DSIG` | — | 8 | A 删除 |

文件大小差：A − B = +9,360 字节。

#### 2.3 基本度量（两对均一致）

| 字段 | 值 |
|---|---|
| `maxp.numGlyphs` | 29,063（glyph 顺序完全相同） |
| cmap 码位数 | 29,093（逐码位映射到的 glyph name 完全相同） |
| `unitsPerEm` | 1000 |
| `hhea` | ascent 984 / descent −269 / lineGap 0 |
| `head` bbox | xMin −55, yMin −263, xMax 1018, yMax 884 |
| `post` | format 2.0，italicAngle 0，underline −100/50，字形名表相同 |
| `OS/2` | usWeightClass 400、usWidthClass 5、fsSelection `0x00c0`、achVendID `UKWN`、PANOSE 全 0 |

---
### 差异表
#### `name`
**Regular 对比（05-W04）：**

| 字段 | 仓耳原版 05-W04 | TingLuWenKai Regular |
|---|---|---|
| ID 0 英文版权 | `Copyright © Beijing Tsanger Character Technology Co., Ltd.. All rights reserved.` | `Copyright (c) 2026, 穗穗念 (QQ: 3633190269), with Reserved Font Name '汀鹭文楷', 'TingLuWenKai'.` |
| ID 0 中文版权 | `©北京仓耳文字技术有限公司。保留所有权利。` | `版权所有 (c) 2026 穗穗念（QQ：3633190269），保留字名「汀鹭文楷」「TingLuWenKai」。` |
| ID 1 family | `仓耳今楷05 W04` | `汀鹭文楷` |
| ID 4 full name | `仓耳今楷05 W04` | `汀鹭文楷 常规` |
| ID 5 version | `Version 0.001` | `Version 1.000` |
| ID 6 PostScript | `TsangerJinKai05-W04` | `TingLuWenKai-Regular` |
| ID 8/9 制造商/设计者 | `Beijing Tsanger Character Technology Co., Ltd.` / `北京仓耳文字技术有限公司` | `穗穗念` |
| ID 11 厂商 URL | `http://tsanger.cn/` | `QQ: 3633190269` |
| ID 13 许可描述 | `Before using this font, you must be authorized by Beijing Tsanger Character Technology Co., Ltd.`；中文：`无论您以何种方式使用该字体，您必须事先获得北京仓耳文字技术有限公司的正式书面许可。` | 整段 **SIL Open Font License 1.1** 全文 + `Copyright (c) 2026, 穗穗念 ... with Reserved Font Name ...` |
| ID 14 许可 URL | 无 | `https://openfontlicense.org/` |
| ID 16/17 | `TsangerJinKai05` / `W04` | `汀鹭文楷`/`TingLuWenKai`、`常`/`Regular` |
| name 记录数 | 40（Mac + Windows 多语言） | 32（仅 Windows 平台 3 记录，无 Mac 记录） |
| ID 10 / 12 / 7 | 无 | 新增简介、Designer URL、商标声明 |

**Light 对比（05-W03）** 同构：对照组的：
- Family（字体家族） `仓耳今楷05 W03`
- PostScript `TsangerJinKai05-W03`
- 版本 `Version 1.000`
- ID 13 中文为 `无论您以何种方式使用该字体，您必须事先获得北京仓耳文字技术有限公司的正式书面许可。`

其中，涉事组的 Family, PostScript, Vendor/Designer, License Agreement 字段被改写为 `汀鹭文楷 轻` / `TingLuWenKai-Light` + 穗穗念 + OFL 全文。

**字符串检索**：TingLuWenKai 两个 TTF 的整个二进制中，`Tsanger`、`tsanger`、`仓耳`、`TsangerJinKai`、`Beijing Tsanger`、`Before using this font` 的 UTF-8 / UTF-16BE 命中数均为 0；仓耳原文件中则大量存在（UTF-16BE：`Tsanger` 11 处、`仓耳` 10 处、`TsangerJinKai` 4 处、`Beijing Tsanger` 7 处）。

#### `OS/2`
两对均仅相差 1 字节（偏移 9）：`fsType`
- 仓耳原版 B = `8`（Editable embedding）
- 汀鹭 A = `0`（Installable embedding，不设嵌入限制）

`字段说明.txt` 称「OS/2 fsType = 0 不设嵌入限制（OFL 要求）」——即这一字节是为了套用 OFL 主动改的。

#### `head`
两对均仅相差 8 字节：`checkSumAdjustment`（偏移 8–11）与 `modified` 时间戳（偏移 32–35 变化的低 4 字节）。

| 项目 | TingLuWenKai Regular | 仓耳 05-W04 | TingLuWenKai Light | 仓耳 05-W03 |
|---|---|---|---|---|
| `head.created` | 2021-12-31 19:23:41 UTC | 2021-12-31 19:23:41 UTC | 2024-03-07 05:21:59 UTC | 2024-03-07 05:21:59 UTC |
| `head.modified` | 2026-12-21 06:42:09 UTC | 2024-06-03 03:52:48 UTC | 2026-12-21 06:42:08 UTC | 2024-03-07 06:07:45 UTC |
| `checkSumAdjustment` | `e6a7ac0c` | `9b1bd534` | `a395c4f5` | `8871c446` |

`created` 保留原值；`modified` 被改成 2026-12-21 06:42（与 TingLu 仓库 commit 时间 `2026-12-21 06:42 UTC` 吻合，说明字体被重新保存），并重算全文件校验和。

#### `cmap`
- 涉事组与对照组两对文件结构相同：3 个编码记录 —— `(0,3) format 4`、`(0,5) format 14`、`(3,1) format 4`，均覆盖 29,093 个码位。
- `format 4` 子表：TingLu A 为 **282** 段（长度 3,484），仓耳 B 为 **292** 段（长度 3,502）——B 比 A 多 10 段/18 字节。
- **29,093 个码位的 cmap 映射逐项比对完全一致**（同一码位 → 同一 glyph name），无缺字、无多字、无重映射。属于重新编译序列化差异，而非内容改动。

#### `DSIG`
- 对照组（W04 / W03）有一张 8 字节 `DSIG` 表：`0000000100000000`（version=1, numSignatures=0, flags=0），只是空占位、并非有效数字签名。
- 涉事组（TingLu）已无 `DSIG` 表（重存时被丢弃）。

---
### 独立复验
#### 渲染逐像素比对
用 Pillow 13.0.0 + FreeType 2.14.3（layout_engine = BASIC；Raqm 未安装，自动回退 BASIC）渲染以下样本文本：

1. 中文样张：`鱼翻藻鉴，鹭点烟汀。永和九年，岁在癸丑，暮春之初。`
2. 中英混排：`汉字排版 Anthropic 2026，永 文 骨 直 A l O 0 1 ilL10Oo => != ->`
3. 英文：`The quick brown fox jumps over the lazy dog 0123456789`

在 10 / 12 / 16 / 24 / 48 / 96 px 六档字号下：

- Regular vs 05-W04：6/6 档 **输出位图逐像素完全相同**
- Light vs 05-W03：6/6 档 **输出位图逐像素完全相同**

#### 字形与映射
| 项目 | Regular ↔ W04 | Light ↔ W03 |
|---|---|---|
| `glyf` 字节/校验和 | 完全一致 / `63d5d489` | 完全一致 / `774df49f` |
| `glyf` SHA-256 | 两边同 `225da423…8b433e` | 两边同 `ca93e4a7…391b05a` |
| `loca` / `hmtx` / `hhea` / `maxp` / `post` | 逐字节相同 | 逐字节相同 |
| `GSUB` / `GDEF` / hinting 表（`cvt `/`fpgm`/`prep`/`gasp`） | 逐字节相同 | 逐字节相同 |
| glyph 数 / glyph 顺序 | 29,063 / 完全相同 | 29,063 / 完全相同 |
| cmap 码位映射 | 29,093 / 完全一致 | 29,093 / 完全一致 |


## 复现步骤
```bash
# 1) 下载官方字体
curl -sSL -A "Mozilla/5.0" -o canger-jinkai05-W04.ttf \
  "https://www.tsanger.cn/download/%E4%BB%93%E8%80%B3%E4%BB%8A%E6%A5%B705-W04.ttf"
curl -sSL -A "Mozilla/5.0" -o canger-05-W03.ttf \
  "https://www.tsanger.cn/download/%E4%BB%93%E8%80%B3%E4%BB%8A%E6%A5%B705-W03.ttf"

# 2) 安装依赖
uv pip install --target ./pylib fonttools pillow

# 3) 逐表对比核心逻辑（示意）
PYTHONPATH=./pylib python3 - <<'PY'
import struct, hashlib
def tables(p):
    d=open(p,'rb').read(); n=struct.unpack('>H',d[4:6])[0]; t={}
    for i in range(n):
        tag,cs,o,l=struct.unpack('>4sIII',d[12+i*16:12+i*16+16])
        t[tag.decode()]=(cs,o,l,d[o:o+l])
    return t
T='/Users/dwn/euph/euphrosina/TingLuWenKai/fonts/'
for a,b in [(T+'TingLuWenKai-Regular.ttf','canger-jinkai05-W04.ttf'),
            (T+'TingLuWenKai-Light.ttf','canger-05-W03.ttf')]:
    ta,tb=tables(a),tables(b)
    same=[k for k in ta if k in tb and ta[k][3]==tb[k][3]]
    diff=[k for k in ta if k in tb and ta[k][3]!=tb[k][3]]
    print(a.split('/')[-1], 'SAME:', sorted(same), 'DIFF:', sorted(diff), 'B-only:', sorted(set(tb)-set(ta)))
    print('glyf sha256:', hashlib.sha256(ta['glyf'][3]).hexdigest(), '==', hashlib.sha256(tb['glyf'][3]).hexdigest())
PY
```

## 许可核对
### 仓耳官方授权信息
- 官网产品页两款产品均显示 **授权费用：¥16000 元**
  - 仓耳今楷05-W04：`https://tsanger.cn/product/48`
  - 仓耳今楷05-W03：`https://tsanger.cn/product/47`
- 页面声明：「本站所有字体均可免费下载，**允许个人非商业免费使用**」。
- 仓耳原字体 `name` 表 ID 13（W04）：
  - 英文：`Before using this font, you must be authorized by Beijing Tsanger Character Technology Co., Ltd.`
  - 中文：`无论您以何种方式使用该字体，您必须事先获得北京仓耳文字技术有限公司的正式书面许可。`
- W03 原字体的 ID 13 中文同样是：`无论您以何种方式使用该字体，您必须事先获得北京仓耳文字技术有限公司的正式书面许可。`

### 5.2 `TingLuWenKai` 仓库的陈述与事实差异
| 仓库陈述 | 实际 |
|---|---|
| README.md 第 18 行：「这是一份原样分发的……作者是穗穗念……采用 **SIL Open Font License 1.1**……**没有改动任何字形轮廓或字体元数据**」 | 字形轮廓确未改（`glyf` 逐字节相同），但 `name`、`OS/2.fsType`、`head`、`cmap` 均改动，且已无 `DSIG`；「没有改动任何字体元数据」不成立 |
| README.md 第 188–190 行：「保留字名……原样分发没问题……若这枚字库是在第三方 OFL 字库（霞鹜文楷、Noto / 思源、更纱黑体等）基础上增修而来……」 | 真实来源并非上述 OFL 字库，而是商业字体仓耳今楷05-W03/W04；原文件明确要求事先获得仓耳书面许可 |
| README.md 第 218–220 行：「字体由穗穗念制作，Copyright (c) 2026 穗穗念……SIL OFL 1.1……字体内 `name` 表也写入了署名与许可描述」 | `name` 表由穗穗念侧写入，覆盖了原仓耳的版权、设计者、厂商 URL 与许可文本；该 OFL 授权由非版权方作出 |
| README.md 第 177–184 行：附「作者穗穗念提供的微信支付赞助图」（`assets/sponsor-wechat.png`），引导扫码赞助 | 公开仓库同时提供字体下载、Release 与收款码，已超出「个人非商业免费使用」的情境 |
| `字段说明.txt` 第 6–32 行：授权 SIL OFL 1.1；「ID 1/2/4/5/6/16/17 保留原有家族名……未改动」；「OS/2 fsType = 0 不设嵌入限制（OFL 要求）」；「本文件未改动原有字形与 head 创建时间，仅新增元数据字段」 | 字形与 `head.created` 确实未改；但家族名/样式名/PostScript 名/版本已全部改名，`fsType` 由 8 改为 0，`head.modified` 被更新，`name` 是整表替换而非「新增字段」 |
| README.md 第 3 行、`OFL.txt`、字体 badge 标注 `SIL OFL 1.1` | 仓耳官方为商业授权（个人非商业免费使用），文件内许可要求事先书面许可 |

### 涉事仓库的其余相关部分
- `TingLuZhenKai-Mono-NF` 系列（`TingLuZhenKai-Mono-NF-*.ttf`、`TingLuZhenKai-Mono-NF-Lig-*.ttf`）由 TingLuWenKai 改造而来，来源同属仓耳今楷05。
- `TingLuWenKai-Light.ttf` 本身也对应仓耳今楷05-W03，并非只有 Regular 有问题。

### v1.3.0 新增字体（2026-12-23 更新，commit 先后分别为 `2a32c84`, `9b0a6b2`, `30104b6`）
远端在报告初版之后新增 3 个 commit（`origin/main = 30104b6`），新增 8 枚 TTF：Hangul 两枚、Revised 两枚、Revised-Hangul 两枚（另有 WOFF2）以及生成/验证脚本（`scripts/font_patch.py` 等）与 `REVISED.md`、`REVISED-HANGUL.md`、`验证日志.txt` 等文档。**原两枚 `TingLuWenKai-Regular.ttf` / `TingLuWenKai-Light.ttf` 未改动**（SHA-256 与 §1 一致，仍与仓耳 05-W04 / 05-W03 的 `glyf` 逐字节相同）。

#### 修复版 Revised（v2.000）与仓耳/旧版 diff 的表层结果
| 项目 | Revised-Regular | Revised-Light |
|---|---|---|
| `glyf` 长度 | 18,587,354（旧版 27,228,000） | 18,528,808（旧版 26,453,880） |
| `glyf` SHA-256（前 32 位） | `8d0c99c7613a73ef051bd9d30fd58560` | `b512ccca94e341f59f18dab71f7760e8` |
| 表数量 | 19（旧版 16 / 仓耳 17） | 19 |
| 相对旧版删除 | `cvt `、`fpgm`、`prep`（全部 hinting 指令剥离） | 同 Regular |
| 相对旧版新增 | `DSIG`、`GPOS`、`STAT`、`VORG`、`vhea`、`vmtx` | 同 Regular |
| 与旧版逐字节相同的表 | `GSUB`（276 字节，校验和 `17a088cf`）、`gasp` | 同 Regular |

`REVISED.md` 列出的改动包括：重写 `name`（`Copyright 2026 TingLuWenKai Project`、仍声明 SIL OFL 1.1）、`OS/2` 字重/字段、`cmap`（新增 `(3,10) format 12`、删除空 UVS 子表、移除 U+0001–U+001F、新建 `space`/`uniFFFD`）、`hmtx`（advanceWidth × 0.955，全角 1000 → 955）、`hhea`/OS2 度量、新增 1,197 组 GPOS kern、`vhea`/`vmtx`/`VORG`、扩展 `GDEF`、新增 `STAT`/`DSIG`；并剥离 hinting。

#### 关键验证：Revised 字形是旧/仓耳字形的逐点确定性变换
用仓库自带的 `scripts/font_patch.py` 参数及其中 `hash2()` / `transform_point()` 公式，从旧 TingLu 字形的坐标出发重算，再与 Revised 比对：

| 检验项 | Regular | Light |
|---|---|---|
| 旧版字形逐点重算后与 Revised 坐标**完全一致** | **29,062 / 29,063 字形，0 个坐标不一致** | 同 Regular |
| 轮廓数 / 点数 / `endPtsOfContours` / on-off-curve `flags` | 全部逐字形完全一致 | 全部一致 |
| glyph 顺序 / GID | 保持原顺序，仅 `uni0001`→`space`、末尾追加 `uniFFFD`（29,064） | 同 Regular |
| `post` 字形名 | 沿用原 29,063 个名字 + `uniFFFD` | 同 Regular |
| `cmap` | 原 29,063 码位映射不变，仅删控制码并新增 `space` / U+FFFD | 同 Regular |
| `GSUB`（`vert`/`vrt2`）与 `gasp` | 与旧版/仓耳**逐字节相同** | 同 Regular |

旧版字形逐点重算后与 Revised 坐标的唯一不同点：`.notdef` 由空轮廓改画为可见方框 2 轮廓/8 点。

`scripts/font_patch.py` 的注释自称「TingLuWenKai 全量修复 + **风格差异化改造**」，参数区标题为「**风格差异化参数**」；`REVISED.md` 原文：「程序化几何变换改变的是字面、重心、姿态与布白，不改变笔形细节；当前结果明显拉开整体气质，**但不构成重新设计**。」 `验证日志.txt` 亦列出了变换前与变换后的 bbox 样例。

> `scripts/font_patch.py` 相关参数：`CX=490, CY=380, RX=500, RY=520, MIDK=0.09, SLOPE=0.038, SHEAR=0.018, SX=0.955, SY=1.020, ORGANIC=3.0`

由此可知，Revised 版只是对对照组原字形坐标统一使用**可逆、确定、逐点**的几何变换（径向中宫收缩 + 上斜 + 右倾 + 横纵缩放 + 对 off-curve 控制点注入基于哈希的微扰）并删掉因此失配的 hinting。它让 `glyf` 哈希不再相等，但字形拓扑、点数、点号、flags、轮廓端点、glyph 名、GID、GSUB 全部继承自仓耳基底，**不构成新的独立创作**。

#### 韩文分支（Hangul / Revised-Hangul）
- `TingLuWenKai-Hangul-{Regular,Light}.ttf`（v1.201，40,329 字形 / 40,359 码位）与 `TingLuWenKai-Revised-Hangul-{Regular,Light}.ttf`（v2.000，40,330 字形 / 40,329 码位）的 `name` 表 ID 0 均写明：「Copyright (c) 2026, 穗穗念 ... Hangul portions: Copyright 2025-2026 LXGW (LXGW WenKai KR)」；ID 13 仍声明 SIL OFL 1.1 并保留字名「汀鹭文楷」「TingLuWenKai」（Revised 版改为 `TingLuWenKai Project`）。
- 根据 `HANGUL-BRANCH.md` / `README-HANGUL.md` 说明，韩文（谚文）部分取自 [LXGW WenKai KR](https://github.com/lxgw/LxgwWenKaiKR)（OFL），汉字主体仍是上述仓耳衍生基底，因此整枚字体仍建立在未经授权的仓耳字形之上。

### 技术结论
1. `TingLuWenKai` 两枚字重不是独立创作，也不是从任何 OFL 字库派生，而是对仓耳今楷05-W04（Regular）与05-W03（Light）的直接**二进制复用**：字体程序的核心表（`glyf`、`loca`、`hmtx`、`hhea`、`maxp`、`post`、`GSUB`、`GDEF`、hinting 表）逐字节相同，仅重写了元数据（`name`/`OS2`/`head`/`cmap`/`DSIG`）。
2. 此字体未经仓耳书面授权，有极大构成侵权/违规的风险，其行为包括但不限于：
   - **复制与公开分发**：未经许可复制、通过 GitHub 公开发布与原版逐字节相同的字体程序；
   - **去除/篡改权利管理信息**：删除原版权、公司名、Tsanger 商标及许可提示，替换为穗穗念署名；
   - **无权再许可**：以 SIL OFL 1.1 对他人商业字体再授权；该 OFL 授权缺乏权利基础；
   - **违反原许可**：仓耳官网限「个人非商业免费使用」，原字体 `name` 表要求任何使用方式须事先取得书面许可；
   - **商业化因素**：仓库公开提供下载并展示微信支付赞助收款码，难以主张纯个人非商业使用；
   - **衍生字体**：Mono NF 分支、Hangul/Revised-Hangul 分支及 Light/Regular 全部落在同一权利瑕疵下。
3. 补充说明：v1.3.0 修复版（Revised）不改变定性：涉事组相关文件是对仓耳字形坐标的确定性几何变换 + 剥离 hinting + 增补 OpenType 表，仓库自带脚本可逐点复算（29,062/29,063 字形 0 误差），且 `REVISED.md` 自认「不构成重新设计」；这在法律上属于未经许可的修改/演绎，并继续以 SIL OFL 1.1 名义发行。同时原两枚逐字节复制的字体仍留在仓库中继续分发，侵权状态未解除。
3. **保留条件**：
   - 最终法律定性取决于穗穗念是否持有北京仓耳文字技术有限公司的书面授权/转让/代理文件。公开仓库中未见到任何此类文件，原字体许可字段也与「已获授权」相矛盾。
   - 即使退一步假设仓耳今楷本身基于某开源字库（此对比未发现任何 OFL 上游痕迹），按 OFL 也必须保留上游版权行；改名后的 `name` 表已完全删除仓耳版权信息，仍不符合 OFL。

## 公开传播情况
哔哩哔哩（下称「B 站」）上另有一条该字体的宣传短片：
- 链接：https://www.bilibili.com/video/BV1YcUfz4ESj
- UP 主：与我短暂相爱；发布时间：2026-12-21 17:54（UTC+8）；时长约 1 分 37 秒
- 视频简介提及：
  > 「汀鹭文楷」是一支开源中文手写楷体，由穗穗念制作……许可：SIL OFL 1.1，保留字名「汀鹭文楷」「TingLuWenKai」，可免费使用、修改与原样分发……  
  > 作者：穗穗念；  
  > 开源仓库：https://github.com/Euphrosina/TingLuWenKai
- UP 主置顶评论：
  > 字体仓库放在这里啦：……采用 SIL OFL 1.1 许可，可以免费使用和原样分发但是要遵守开源许可协议哦。喜欢的小伙伴可以给我点点 Star……

该视频不直接托管字体文件，但在公开宣传这一未经仓耳字库核实的 OFL 授权，并通过置顶评论和简介把观众引向上述 GitHub 仓库，是典型的侵权行为。

## 行为性质评价（个人观点，仅供参考）
- 该博主将商业需授权的字体稍作修改，调整字体信息，即当作开源字体，并以 OFL 协议发布，此举不仅违反 OFL 协议相关内容，更是侵犯了原版权方的著作权。此专栏的编者对此行为表示强烈抵制！
- 在字体爱好者曾通过相关视频评论区、仓库 Issue 等途径揭露此问题后，评论均被删除，Issue 功能被关闭。尽管在 Issue 功能关闭前收到回复，亦有邮箱记录留痕，但其回复语言有明显 AI 风格，态度不端，明显敷衍。由此可见，该博主对此问题不仅毫不关心，甚至用 AI 接管大脑，试图让使用者在收到版权方的律师函后售后无门，其心可诛！

完成时间：Dec 23, 2026  
最近更新：Dec 30, 2026  
共同编者：[@Haresora](https://github.com/Haresora)、[@diaowinner](https://github.com/diaowinner)
