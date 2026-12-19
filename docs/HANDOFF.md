# 迷乱奇境攻略站 · HANDOFF

> 交接时间：2026-12-18  
> 用途：换新会话继续开发时，先读这份文档。

## 1. 一句话

Dota 2「暗黑狂欢」第二幕 **迷乱奇境** 的静态攻略站，两个页面：**装备合成速查** + **英雄 BD 速查**，部署在 GitHub Pages。

- 线上：**https://clnaga.github.io/miluan/**
- 仓库：**https://github.com/clnaga/miluan**（分支 `main`，Pages 源：main / root）
- 本地：`D:\Project\miluan`（`dist/` 是 Git 仓库；本目录已从 `test-project` 独立出来）

## 2. 页面

| 路径 | 文件 | 内容 |
|---|---|---|
| `/` | `index.html` | 门户：两张卡片（装备 / BD） |
| `/items.html` | `items.html` | 装备合成速查（186 条：183 件可浏览 + 3 张图纸；英雄限定 + 英雄可合成标识 + 效果筛选 + 拼音搜索 + 合成树 + 新物品标记） |
| `/builds.html` | `builds.html` | 英雄 BD（31 英雄 / 69 套难 5+ 流派，玩法 / 核心 / 强化 / 纪念品 / 装备） |

文档：

- [英雄BD.md](英雄BD.md)：31 英雄 69 套流派的完整文字版（与页面同源）
- [装备合成.md](装备合成.md)：装备页的数据、交互、生成方式

## 3. 目录与文件

### 部署目录 `dist/`

```
dist/
├─ index.html        门户
├─ items.html        装备速查（约 627 KB，图标内嵌）
├─ builds.html       BD 页（约 740 KB，图标内嵌）
├─ .nojekyll         关闭 Jekyll
├─ README.md
└─ docs/
   ├─ HANDOFF.md
   ├─ 英雄BD.md
   └─ 装备合成.md
```

### 本地脚本（不部署）

| 文件 | 作用 |
|---|---|
| `fetch_items.py` | 拉取图鉴 `data.js` + `atlas.js`（带缓存绕过），解码为 `data/site_data.json` / `data/site_atlas.json` |
| `build_items_bundle.py` | 从快照生成 `items_bundle.json`：价格/合成/图标(webp base64)/拼音/标签/多配方/新物品标记/英雄装备池与配方材料 |
| `audit_heroes.py` | 核对 31 位英雄的装备池/配方材料/奇遇装备与官方快照，检查 `item.heroes` 与英雄池是否一致 |
| `build_bd_n5.py` | **当前 BD 页生成器**：内置 31 英雄 / 69 套流派数据 + 强化实测聚合，输出 `dist/builds.html` |
| `build_items_page.py` | 装备页生成器，读 `items_bundle.json`，输出 `迷乱奇境_装备合成.html` |
| `build_site.py` | 生成 `dist/index.html`，并把装备页复制为 `items.html`（**不再生成 builds.html**，避免覆盖） |
| `build_app.py` | 旧版 90 套 BD 数据（历史参考，已不用于页面） |

### 数据文件

| 文件 | 内容 |
|---|---|
| `items_bundle.json` | 装备全量：名称/价格/子件/图标/拼音/标签/说明/属性/备注；`kr` 多可选配方，`new` 最新新增标记；顶层 `heroes` 含英雄装备池+配方材料+古董池，顶层 `antiques` 为古董名，顶层 `npc` 为奇遇装备 |
| `data/site_data.json` | 图鉴快照（2026-12-17，gameVersion 7038）；`fetch_items.py` 输出 |
| `data/site_atlas.json` | 图集图标索引快照；`fetch_items.py` 输出 |
| `data/souvenirs.json` | 186 件纪念品 id → 说明 |
| `data/hero_ids.json` | 英雄中文名 → id |
| `data/plaza_all.json` | 广场 410 套原始帖子 |
| `data/matches_n5.json` | 210 套难 5+ 对局的玩家数据（装备强化 + 技能等级） |
| `data/hero_augments.json` | 强化聚合：英雄/流派 → 技能×次数、属性×次数 |
| `data/hero_archetypes_n5.txt` | 210 套按英雄分组的可读明细 |
| `data/n5_summary.txt` | 31 英雄的纪念品/装备汇总 |
| `data/lb.json` | 排行榜 301 条 |
| `data/plaza_summary_all.txt` | 410 套标题/装备摘要 |
| `data/hero_archetypes.txt` | 全难度（410）聚类，旧参考 |

## 4. 数据源与接口

### 4.1 图鉴（主来源）

- `https://miluantujian.com/data/data.js?v=...` → `window.MM_DATA`：`heroes / items / genericAugments / blessings / run / meta`
- `https://miluantujian.com/data/atlas.js?v=...` → `window.MM_ATLAS`：`base: assets/i/`，`icons[key] = [hash, w, h]`，图片 `assets/i/<hash>.webp`
- 英雄装备池：`heroes[].pools.items`（商店装备）+ `heroes[].pools.antiques`（古董）；配方材料按官方 `heroItems(h).mats` 递归算法（排除池内装备与图纸），奇遇装备取 `item.npc`。页面「英雄限定」= 装备池 + 配方材料 + 奇遇装备

### 4.2 广场（BD 帖）

- `GET https://miluantujian.com/api/plaza?offset=N`
- **每页 30 条**，用 `offset` 翻页（0/30/60…），直到返回不足 30 条
- 帖子字段：`id, ts, hero, title, body, nick, build, mid, slot, ms`
- `build` 是 base64 JSON：`{n:流派名, h:英雄, l:等级, i:[[装备id,…]], s:[纪念品id,…]}`

### 4.3 对局（强化数据）

- `GET https://miluantujian.com/api/plaza/match/{mid}`
- `m.p[slot].it` 是 6 个装备槽：`[slot, itemId, [[affixId, tier, …], …]]`
- affixId 形如 `item_dark_carnival_affix_<英雄>_<技能id>_<属性>`，例如
  `item_dark_carnival_affix_mirana_solar_flare_AbilityCooldown_AbilityDuration`
- 解析方式：去掉前缀后，用该英雄的技能 id 列表做最长前缀匹配；剩余部分映射属性（冷却/魔耗/持续/范围/攻速/伤害…）
- 另有通用强化 `eldritch_*`、纪念品强化 `relic_*`、`support_all`、`item_*`

### 4.4 难度

**`ms.asc` 从 0 开始，UI 难度 = asc + 1**：

- 难 1 = 0，难 5（木偶王）= 4，难 6（疯魔）= 5，难 19 = 18
- 站内「难 5+」= `asc >= 4`（410 套里 210 套）

### 4.5 排行榜

- `GET https://miluantujian.com/api/lb` → `{e:[{h, ti, it[], sv[], b(首领伤害), d(总伤害), …}]}`

## 5. 生成流程

```powershell
cd D:\Project\miluan
# 1) 拉取图鉴最新数据（务必带 v= 请求绕过 CDN 旧缓存）
python fetch_items.py
# 2) 生成装备数据 + 下载缺失图标
python build_items_bundle.py
# 3) 生成装备页源文件（先于 build_site，index 会读取装备数量）
python build_items_page.py
# 4) 首页 + 复制 items.html（不会覆盖 builds.html）
python build_site.py
# 5) BD 页
python build_bd_n5.py
# 6) 校验 + 导出英雄BD.md
python make_docs.py
```

> 装备更新顺序必须是：`fetch_items → build_items_bundle → build_items_page → build_site`。  
> `build_items_bundle.py` 会复用旧 bundle 里已有的图标，只下载新增 hash。

> `build_app.py` 是旧数据源，不要再用它重建页面。

## 6. 部署

`dist/` 是 Git 仓库，已配置 SSH（`~/.ssh/id_ed25519_miluan`，`~/.ssh/config` 走 `ssh.github.com:443`）。

```powershell
cd D:\Project\miluan\dist
git add -A
git commit -m "说明"
git push origin main
```

GitHub Pages 会在 1–2 分钟内自动构建，访问 https://clnaga.github.io/miluan/ 验证。

## 7. 校验结果（2026-12-18）

- 图鉴快照 built=2026-12-17，gameVersion=7038
- 装备 **186 条**：183 件可浏览 + 3 张图纸；**184 个唯一图标**，0 件缺图标
- 本次新增 7 件：`坚毅之件`、`极`、`秘术师铠甲`、`朱红长袍`、`正义之斧`、`陨星锤`、`锻星炉`（页面带「新」标记）
- 多可选配方 4 件：`极`、`三叉戟`、`臂甲`、`动力鞋`（详情页逐项显示「可选配方 N」）
- 英雄限定：31 位英雄，每人装备池 24–35 件，加上配方材料与奇遇装备后每人 95–128 件
- 例：`光之守卫` 26 件装备池 + 85 件配方材料 + 1 件奇遇 = 112 件，包含 `以太透镜`（材料标记）；`军团指挥官` 101 件
- **31 位英雄重新核对**：`audit_heroes.py` 检查装备池/古董池/配方材料/奇遇装备与 `item.heroes`，0 差异；并与本地 Dota 2 客户端 7037 的 `dark_carnival_game_mode_item_pool.vdata` 逐项比对，31 个英雄块完全一致
- **祈求者/秘术师铠甲**：`祈求者` 的 29 件池内装备 + 82 件材料 + 1 件奇遇 = 112 件，其中没有 `秘术师铠甲`；该古董兼容 15 位英雄，不含祈求者，且 `圣化护服`、`洞察烟斗`、`玄冥盾牌` 也不在祈求者的池子/材料里，属于正常数据而非漏抓
- 左栏恢复第一版布局：顶部英雄下拉框 + 效果标签单列；已压缩标签间距，1366×768 和 1280×720 下筛选栏不出现内部滚动条
- 英雄限定与效果标签 AND、重置、搜索均已在无头 Chrome 中验证
- 英雄可合成标识：选英雄后，「能合成」每行显示可合成/不可合成，详情头部显示该英雄可合成/不可合成；`祈求者` 看 `掠夺者之斧` 时 `极`=可合成、`巨人之戒`=不可合成；`光之守卫` 看 `以太透镜` 时 `原力鞋`/`望远镜`=可合成；未选英雄时不显示标识
- 31 英雄 / 69 套流派，全部有纪念品说明与装备
- 0 个错误，0 条警告
- 210 套难 5+ 对局全部抓到 match 数据（0 失败）

## 8. 已知限制

1. **强化建议不是每套都精确**：同流派样本 ≥3 且英雄样本 >8 时才用流派实测；否则用全英雄分布或手写方向（页面已标注「全英雄 / 同流派」）。
2. **部分英雄样本很少**：凯、朗戈、神谕者各 2 套，飞机/玛西/工程师/剧毒/戴泽各 3 套，结论仅供参照。
3. **技能加点顺序拿不到**：match 数据只有最终技能等级（26 级时基本都满），没有升级顺序。
4. 帖子正文里的“骚套路”细节（改键、买打折装）没有全部吸收，只提取了结构化数据。
5. 英雄限定按官方英雄页口径显示「装备池 + 配方材料 + 奇遇装备」，所以选中英雄后列表较大；材料行带「材料」标记，奇遇行带「奇遇」标记。

## 9. 下一步建议

- 给样本少的英雄补手工流派（参考 `build_app.py` 旧数据）
- 把「最高首领伤害配置」做成每个英雄的参考条（`data/lb_boss_top.txt`）
- 给 BD 页加英雄头像（atlas 有 `heroes/...` 图标）
- 首页加「隐藏 Boss 阿哈利姆」攻略卡（资料已有，见本会话记录）
- 装备数据更新时，可顺手把数据快照的 `meta.updates` 也展示到页面（当前未接入）

## 10. 关键提交

| commit | 内容 |
|---|---|
| `63cc5b3` | 首次部署：装备 + BD + 更新速报 |
| `fc9a460` | 精简为两页（首页 + 装备 + BD） |
| `35e0c86` | BD 重构：31 英雄 69 套难 5+ |
| `765b5e1` | 强化符文改为实测数据（按技能统计） |
| `2577c62` | 新增 docs/HANDOFF、英雄BD、装备合成文档 |
| `7bf9f56` | 更新装备数据：新增 7 件装备，支持多可选配方与新物品标记 |
| `4bc308a` | 装备页新增英雄限定筛选（按官方英雄装备池） |
| `910df39` | 左栏筛选改为两列布局：英雄按钮 + 效果标签，移除英雄下拉 |
| `7d814c0` | 英雄限定补充配方材料与奇遇装备（光之守卫可看到以太透镜） |
| `ba96aee` | 英雄选择恢复下拉框，压缩筛选栏避免内部滚动条 |
| `83b1744` | 重新核对 31 位英雄装备池与古董池（确认祈求者不含秘术师铠甲） |
| `30e5f73` | 装备详情新增英雄可合成标识（能合成列表 + 详情头部） |
| `92090f2` | 项目目录迁移到 `D:\Project\miluan`，更新文档与脚本路径 |
