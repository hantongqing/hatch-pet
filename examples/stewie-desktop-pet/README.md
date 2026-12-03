# Stewie 桌面宠物

这是我利用仓库内的 [hatch-pet 工作流](../../skills/.curated/hatch-pet/) 制作并整理的桌面宠物实践成果。本目录保留了可使用的宠物包、离线预览页、各动作动画和格式验证记录。

成品包含 **9 种动作、57 帧**，使用透明背景；动画图集尺寸为 **1536 × 1872**。

## 查看作品

**[打开在线 Demo](https://hantongqing.github.io/hatch-pet/)**，可直接切换九种动作并拖动预览角色。

下载仓库并解压后，在本目录双击 [预览.html](预览.html)，即可离线切换九种动作并拖动预览角色。查看预览不需要启动桌面宠物或连接模型服务。

GitHub 的文件页面显示 HTML 源码；离线预览需要同时保留本目录的动画文件。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| [pet.json](pet.json) | 宠物名称、描述和动画图集路径 |
| [spritesheet.webp](spritesheet.webp) | 宠物运行使用的完整透明动画图集 |
| [预览.html](预览.html) | 离线动作预览与拖动交互 |
| [animations/](animations/) | 九种动作的独立 GIF |
| [动作预览-造型修正版.gif](动作预览-造型修正版.gif) | 整体动作预览 |
| [全部动作.png](全部动作.png) | 全部动作展示 |
| [形象修正预览.png](形象修正预览.png) | 角色造型修正记录 |
| [格式验证.json](格式验证.json) | 制作时的结构验证记录，记录结果为通过 |
| [使用说明.md](使用说明.md) | 原始制作与使用说明 |

九种动作分别为：待机、向右跑、向左跑、挥手、跳跃、失落、等待、思考和检查。

使用时将 pet.json 与 spritesheet.webp 放在同一宠物目录中。附带说明与验证记录中的绝对路径属于制作时的环境记录，成品文件已完整提供在本目录。

## 制作与素材来源

此版以已确认的 Stewie 角色素材制作切片与骨骼动画，并对表情、袖口和关节连接处进行修整。

- 工作流来源：[OpenAI hatch-pet](https://github.com/openai/skills/tree/main/skills/.curated/hatch-pet)。官方技能代码的许可证保留在原技能目录中。
- 角色：Stewie Griffin / Family Guy，本作品为个人同人制作实践。
- 参考素材：[PNGitem](https://www.pngitem.com/middle/imxbomi_transparent-happy-guy-png-family-guy-stewie-happy/)，原说明记录其页面标注为 **Personal Use Only**。

角色与原始素材保留其原有权利和使用限制；本目录的成品不自动适用官方技能代码的 Apache-2.0 许可证。
