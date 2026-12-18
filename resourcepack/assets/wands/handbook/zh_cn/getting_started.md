# 建筑之杖 {#welcome}

建筑之杖能一次放置、替换或破坏数百个方块，也能批量使用工具。操作前可实时预览效果。

- 14 种模式涵盖墙面、地板、几何造型、地形、复制粘贴和采矿。
- 支持生存与创造模式，可从物品栏、潜影盒和[魔法袋](items#magic-bags)取材。
- 生存模式可指定物品栏中的工具槽用于挖掘。

> 持杖按 {key:wand_menu} 打开菜单。轻按 {key:wand_mode} 切换模式，长按打开模式网格。

---

## 快速上手 {#quick-start}

1. 合成一把建筑之杖，例如石质或铁质建筑之杖。
2. 瞄准方块表面，查看半透明预览。
3. 点击右键执行操作。[填充](modes#fill)和[圆形](modes#circle)等模式需要点击两次，第一次设置起点，第二次完成建造。
4. 默认使用瞄准的方块。要指定材料，可在副手拿着方块或[调色板](items#palette)。

```recipe
id: wands:stone_wand
title: 石质建筑之杖合成配方
```

---

## 建筑之杖等级 {#tiers}

等级越高，通常可操作的方块越多，耐久度也越高。木质至钻石建筑之杖用两根木棍和一份对应材料沿对角线合成。将钻石建筑之杖、下界合金升级锻造模板和下界合金锭放入锻造台即可升级。

| 材质 | 上限 | 耐久度 |
|---|---|---|
| 木质 | {config:wooden_wand_limit} | {config:wooden_wand_durability} |
| 石质 | {config:stone_wand_limit} | {config:stone_wand_durability} |
| 铜质 | {config:copper_wand_limit} | {config:copper_wand_durability} |
| 铁质 | {config:iron_wand_limit} | {config:iron_wand_durability} |
| 金质 | {config:gold_wand_limit} | {config:gold_wand_durability} |
| 钻石 | {config:diamond_wand_limit} | {config:diamond_wand_durability} |
| 下界合金 | {config:netherite_wand_limit} | {config:netherite_wand_durability} |
| 创造 | {config:creative_wand_limit} | 无限 |

- 清除水：金质、钻石、下界合金、创造。
- 清除熔岩：下界合金、创造。
- 爆破：金质、下界合金、创造。

```recipe
id: wands:diamond_wand
title: 钻石建筑之杖合成配方
```

---

## 固定位置与微调 {#pin}

固定目标后，可以退后查看整体效果，再精确调整放置位置。

![固定与微调](pin_nudge.webp)

- 按 {key:pin} 固定或取消固定目标。
- 固定后按 {key:m_dec} {key:m_inc} {key:n_inc} {key:n_dec} 水平微调，按住 Shift 再按 {key:n_inc} {key:n_dec} 上下移动。
- 反复点击可分批完成大型结构。

---

## 工具槽与撤销 {#tools-undo}

### 选择工具槽
按 Shift + {key:wand_menu} 或进入“工具 → 选择杖内工具”，选中放有镐、斧、锹、锄或剪刀的槽位。生存模式下，[破坏](actions#destroy)、[替换](actions#place)和[使用](actions#use)操作会调用这些工具。

### 创造模式撤销与重做
按 {key:wand_undo} 撤销上次操作，按 Shift + {key:wand_undo} 重做。在同一维度中，历史记录还能恢复方块实体内的物品和门的上下两部分。

> 随时按 {key:clear} 清除 P1/P2 选区并取消固定。
