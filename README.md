# Codex Skills

用于重建科研图和制作可编辑图稿的 Codex 技能。

## 科研机制图 SVG 重建

`scientific-svg-reconstruction` 从已有图稿重建细胞与生物机制示意图。先逐个验收细胞、受体、膜带、箭头和标签，再检查遮挡关系与交界，最后合成整图。

默认交付两份文件：

- **独立 SVG**。保留活文字及可用的矢量结构，并说明局部位图的范围。
- **可编辑 PPTX**。使用原生文本框和形状，打开即可改字、移动图形。

### 安装

在 Codex 中使用 `$skill-installer` 从本仓库安装 `skills/scientific-svg-reconstruction`。

安装后可说：

> 用 $scientific-svg-reconstruction 重建这张细胞机制图，先验收膜带、受体和虚线交界，再交付 SVG 和可编辑 PPTX。

[技能说明](skills/scientific-svg-reconstruction/SKILL.md) · [重建与验收流程](skills/scientific-svg-reconstruction/references/reconstruction-workflow.md) · [技能与工具映射](skills/scientific-svg-reconstruction/references/skill-map.md)
