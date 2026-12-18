# 配置与技巧 {#config}

按 {key:wand_menu}，进入“工具 → 配置”，或从模组菜单或模组列表打开客户端设置。

## 使用光影 {#shaders}

> 使用 Iris 或 Oculus 时若看不到预览，请在客户端配置中开启“最后渲染预览”（"render_last": true）。

## 信息显示与预览 {#client-config}

- **建筑之杖信息显示**：关闭、精简（按键提示）或完整（尺寸、数量和 P1/P2 坐标）。
- **精细预览**：开启后显示半透明方块，关闭后仅绘制轮廓以提升性能。
- **颜色与不透明度**：可调整放置、破坏、替换、使用、粘贴及轮廓的颜色和线宽。

---

## 服务器配置（wands.json） {#server-config}

服务器管理员和单人游戏玩家可在 config/wands.json 中调整规则。

- 设置各级建筑之杖的方块上限和耐久度。
- 经验消耗（blocks_per_xp）当前为 {config:blocks_per_xp}，设为 0 可禁用。
- 在 str_denied 中指定禁止放置或破坏的方块。
- 注册其他模组的镐、斧、锹、锄和剪刀。
- 开关矿脉、爆破模式以及破坏、替换操作。

---

## 领地保护兼容性 {#claims}

建筑之杖会检查以下模组的区块保护和领地权限。

- FTB Chunks、Flan、Open Parties & Claims（OPAC）支持 Fabric、Forge 和 NeoForge。
- Get Off My Lawn（GOML）支持 Fabric。
- 还支持 Cadmus、YAWP 和 Fabric Factions。

放置、破坏、替换、爆破以及创造模式的撤销和重做都会检查权限。

> 修改手册资源包后按 F3 + T，可重新加载 Markdown 页面和 .webp 媒体。
