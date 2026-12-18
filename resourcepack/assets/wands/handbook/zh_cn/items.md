# 物品与存储 {#items}

- [调色板](#palette)用于混合多种方块或制作垂直渐变。
- [蓝图](#blueprints)用于保存、分享建筑或更换材料。
- [魔法袋与潜影盒](#magic-bags)用于随身携带大量材料。

---

## 调色板 {#palette}

```spotlight
item: wands:palette
title: 调色板
subtitle: 随机、顺序或渐变混合多种方块。
```

副手拿着 {item:wands:palette}，按 {key:palette_menu} 打开并放入方块。按 {key:wand_palette_mode} 切换模式。

![调色板模式对比](palette_modes.webp)

- **随机**：随机抽取方块，重复放入同种方块可提高出现概率。
- **顺序**：按槽位顺序循环取用。
- **渐变**：按高度依次使用各行材料，适合填充、球体、长方体、岩石和竖直线。
- 按 {key:cycle_palette} 快速切换快捷栏或潜影盒中的调色板。

```recipe
id: wands:palette
title: 调色板合成配方
```

---

## 蓝图 {#blueprints}

```spotlight
item: wands:blueprint
title: 蓝图
subtitle: 保存建筑，重复使用并随时替换材料。
```

![蓝图用法](blueprint_workflow.webp)

1. 使用[复制模式](modes#copy)复制建筑。
2. 右键使用 {item:wands:blueprint} 或按 Shift + {key:blueprint}，命名后点击“保存副本”。
3. 在蓝图菜单中查看方块数量，将替换方块放入对应行，即可在粘贴前更换材料。

### 快捷操作
- 轻按 {key:blueprint} 切换当前蓝图，包括潜影盒内的蓝图。
- 长按 {key:blueprint} 打开蓝图轮选界面。
- 按 Shift + {key:blueprint} 打开蓝图选择器。

> 蓝图超过方块上限时，按 {key:pin} 固定后反复点击。粘贴时会自动跳过已放置的方块。

```recipe
id: wands:blueprint
title: 蓝图合成配方
```

---

## 魔法袋与潜影盒 {#magic-bags}

- 建造时自动从物品栏中的魔法袋和潜影盒取用匹配的方块。
- 挖掘时优先将掉落物存入魔法袋和潜影盒，节省物品栏空间。
- 优先检查副手的魔法袋或潜影盒。

| 魔法袋 | 容量 | 核心材料 |
|---|---|---|
| 一级 | 约 17,280 | 末影珍珠 |
| 二级 | 约 172,800 | 末影之眼 |
| 三级 | 无限 | 下界之星 |

```recipe
id: wands:magic_bag_1
title: 一级魔法袋合成配方
```

```recipe
id: wands:magic_bag_2
title: 二级魔法袋合成配方
```

```recipe
id: wands:magic_bag_3
title: 三级魔法袋合成配方
```
