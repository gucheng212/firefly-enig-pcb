# 流萤 × 萨姆 · Firefly ENIG PCB

《崩坏：星穹铁道》主题双面装饰 PCB。正面是流萤与匹诺康尼的夜景，背面是萨姆和由电路走线构成的机械翼。黑色阻焊表现暗部，白色丝印与局部沉金组成亮部。无需焊接或供电。

[全部发行版](https://github.com/gucheng212/firefly-enig-pcb/releases) · [下载 V4 工程](https://github.com/gucheng212/firefly-enig-pcb/releases/download/v4.0.0/Firefly_V4.epro) · [下载 V4S 工程](https://github.com/gucheng212/firefly-enig-pcb/releases/download/v4.0.1/Firefly_V4S.epro) · [V2 概念图](流萤_正反面概念图_V2.png)

## 四版正反面对比

每张图左侧是流萤正面，右侧是萨姆背面。点击图片查看原图，点击版本名下载工程和分层资料。

| [V4 · 金色人像与战甲](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v4.0.0) | [V4S · 低沉金人像版](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v4.0.1) |
| :---: | :---: |
| [![V4 正反面，金色主发束、脸部和战甲](Firefly_V4/Firefly_V4_preview.png)](Firefly_V4/Firefly_V4_preview.png) | [![V4S 正反面，金色脸部和电路翼，白色后发与背甲](Firefly_V4S/Firefly_V4S_preview.png)](Firefly_V4S/Firefly_V4S_preview.png) |
| 金色突出主发束、脸部与战甲 · **37.62%** | 保留金色脸部，后发和大部分背甲改白 · **18.79%** |

| [V2 · 大面积沉金初版](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v2.0.0) | [V3 · 白发与金色夜景](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v3.0.0) |
| :---: | :---: |
| [![V2 正反面，大面积金色人物与边框](Firefly_V2/Firefly_V2_preview.png)](Firefly_V2/Firefly_V2_preview.png) | [![V3 正反面，白发流萤、金色夜景与机械翼](Firefly_V3/Firefly_V3_preview.png)](Firefly_V3/Firefly_V3_preview.png) |
| 人物、边框和标题大面积沉金 · **43.94%** | 人像改白，金色集中在夜景和机械翼 · **18.10%** |

四版板形、孔槽和图案轮廓相同。配图由工程矢量轮廓合成，金属反光与油墨颜色以实物为准。图下百分比为双面沉金总面积占单面净板面积的估算值。

## 沉金面积与分层资料

| 版本 | 正面 | 背面 | 合计 ÷ 单面净面积 | 资料 |
| --- | ---: | ---: | ---: | --- |
| [V4](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v4.0.0) | 19.26% | 18.36% | 37.62% | [图层与说明](Firefly_V4/) |
| [V4S](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v4.0.1) | 14.20% | 4.60% | 18.79% | [图层与说明](Firefly_V4S/) |
| [V2](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v2.0.0) | 31.35% | 12.59% | 43.94% | [图层与说明](Firefly_V2/) |
| [V3](https://github.com/gucheng212/firefly-enig-pcb/releases/tag/v3.0.0) | 9.50% | 8.60% | 18.10% | [图层与说明](Firefly_V3/) |

净板面积约 4934.47 mm²，已扣除切角和孔槽。合计使用未舍入的正反面面积计算。若希望双面沉金之和低于单面净板面积的 20%，可选 V4S 或 V3。优惠券资格以[嘉立创活动规则](https://www.jlc.com/portal/server_guide_65083.html)及下单系统实际核价为准。

## 查看与编辑

1. 下载所需版本的 `.epro`，在[嘉立创 EDA 专业版开始页](https://prodocs.lceda.cn/cn/import-export/import-easyeda-pro/)选择「导入嘉立创 EDA（专业版）」，打开 Board1 下的 PCB。工程内已嵌入图形，原理图仅含图框。
2. 想单独查看金色和白色图层，下载对应版本目录后在本地浏览器打开 `分层预览.html`。背面生产文件使用共同顶视坐标，底视阅读时仅翻转一次。
3. 每面各有铜、阻焊开窗、丝印三个图形对象。编辑沉金图形时同步调整铜和开窗。文字均已转换成轮廓。

| 内容 | 顶面 | 底面 |
| --- | --- | --- |
| 铜图形 | F_Cu · 1 | B_Cu · 2 |
| 阻焊开窗 | F_Mask · 5 | B_Mask · 6 |
| 白色丝印 | F_Silkscreen · 3 | B_Silkscreen · 4 |

各版本的 `layers/` 含全板尺寸 SVG 和 PNG，黑色表示该层的有效区域。`mechanical/` 含板框 DXF 和实体板掩膜，`checks/` 提供离线校验数据。根目录的 [V1](流萤_正反面概念图_V1.png) 和 [V2](流萤_正反面概念图_V2.png) 是设计概念图。

## 板形与打样

- 板外尺寸 50 × 100 mm，四角各切 1.5 mm。顶部两个 Ø2.8 mm 圆孔和一个 18 × 2.8 mm 长圆槽。
- 目标工艺为双层 FR-4，板厚 1.6 mm，外铜 1 oz，黑色阻焊、白色丝印、沉金。
- 四版均已离线检查工程文件关联、轮廓、铜与开窗重合情况、丝印避让和板外越界。V4 另在嘉立创 EDA 专业版网页版 4.1.148 中导出了 Gerber 并核对孔槽。尚未完成原生 DRC 或工厂 DFM 验证。打样前须核对板框、孔槽、背面方向、眼睛和发丝细节、文字及金白交界处。

### 顶部长圆槽在哪里？

![按 V4 导出的板框与钻孔数据绘制的尺寸图](V4_制板文件孔槽核对.png)

白色或金色的轮廓是装饰环。V4 在 EDA 原生 3D 视图中可见槽和两孔的内壁。核对孔槽时需要同时查看板框和非金属化钻孔层。以下是 V4 实际导出的数据，其余三版在源工程中使用相同的板框与挖槽对象。

| 文件 | 孔槽 | 尺寸与位置（mm，左上角为原点，向下为负） |
| --- | --- | --- |
| `Gerber_BoardOutlineLayer.GKO` | 中间挂绳槽 | 两条直线和两个 R1.4 半圆构成闭合轮廓，X 为 16 至 34，Y 为 −4.8 至 −2，成品名义尺寸 18 × 2.8 |
| `Drill_NPTH_Through.DRL` | 左右圆孔 | 两处 Ø2.8，圆心为 (4.1, −3.4) 和 (45.9, −3.4) |

如果在下单预览里只看到装饰环，请用本次提交的生产文件核实以上两层，并请工厂确认生产稿。无需沿装饰环重复挖槽。[嘉立创 EDA 挖槽说明](https://prodocs.lceda.cn/cn/pcb/place-slot-region/index.html)

## 参考与署名

分层方法与工程结构参考 [observer0703 的 Kurisu ENIG PCB](https://github.com/observer0703/-kurisu-enig-pcb/tree/a30c9e0fd4e2115419fcc081df3f0cb87568e0f7/kurisu-enig-pcb)。项目以其嘉立创 EDA 专业版模板为基础，重新制作了流萤与萨姆的图形、板框和孔槽。概念图使用 AI 辅助生成。

本项目为个人同人设计。角色、台词及相关作品权利归原权利人。参考项目未声明统一许可，本仓库未另行授予第三方素材的使用许可。
