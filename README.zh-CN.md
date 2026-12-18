# Muse Image 2 精选提示词与实战工作流

[English](README.md) | [简体中文](README.zh-CN.md)

Plykit 平台上的 Muse Image 2（/muse-image）支持写实摄影生图、清晰海报排版、超宽横幅及多参考图融合编辑，运行前透明报价。

- **Plykit 对应页面**：https://plykit.ai/zh/muse-image?utm_source=github&utm_medium=readme&utm_campaign=option_a_model_repo
- **状态 / 模式**：`text-to-image, image-editing`
- **积分与计费说明**：每次生成前在 Plykit 工作台实时展示预估积分；技术或安全拦截失败 100% 自动退还积分。

> 提示：在 iOS 应用内浏览器（WebView）中打开时，请切换至 Safari / Chrome 或使用邮箱验证码登录。

## 已验证提示词索引（共 4 条）

| ID | 提示词标题 | 模式 | 文件 |
|---|---|---|---|
| `mi2-architectural-cafe-t2i` | 建筑光影咖啡馆实拍 | `text-to-image` | [查看提示词](prompts/mi2-architectural-cafe-t2i.md) |
| `mi2-swiss-typography-poster` | 瑞士网格展演排版海报 | `text-to-image` | [查看提示词](prompts/mi2-swiss-typography-poster.md) |
| `mi2-ultrawide-fjord-3x1` | 超宽 3:1 北欧峡湾横幅 | `text-to-image` | [查看提示词](prompts/mi2-ultrawide-fjord-3x1.md) |
| `mi2-multi-ref-terrace-edit` | 多参考图露台场景融合编辑 | `image-editing` | [查看提示词](prompts/mi2-multi-ref-terrace-edit.md) |

## Agent Skill

面向 AI 助手的精简规格与边界说明见 [`skills/muse-image/SKILL.md`](skills/muse-image/SKILL.md)。

## 能力边界与独立声明

Muse Image 家族统一挂载于 Plykit 的 /muse-image 路由；提交前请在工作台核对实时参考图上限与分辨率选项。

Plykit 为独立多模型在线平台，与 Meta 无隶属或官方背书关系。署名或反馈请联系 `hello@plykit.ai`。
