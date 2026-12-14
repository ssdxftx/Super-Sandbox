# Super-Sandbox

A unciv mod as a sandbox for mods makers to test their mods.
(Upgrading Irregularly）

> 本分支在原版基础上修复了加载警告、失效 unique 与互锁的开关链，并补充了简体中文文案与建造列表收纳。详见下文。


Unciv 沙盒 / 调试模组。基于原仓库 https://github.com/ssdxftx/Super-Sandbox 修复，适用当前 Unciv 主版本（4.19.x），加载时不再出现被弃用 unique 的警告。

## 安装

把本文件夹整体放进 Unciv 的 mods 目录（安卓：`Android/data/com.unciv.app/files/mods/`），或从「模组 → 从压缩包安装」选这个 zip。启用后与任意基本规则集（如「文明5 - 众神与国王」）一起开局。

## 激活流程（顺序不能错）

1. 在**首都**造 `Sandbox Mode Key`。
2. 首都出现 `Sandbox Mode Admission`，造它。
3. 在首都**卖掉 `Sandbox Mode Key`**。
   → 此时 `Admission` 资源变成 1024，沙盒开启，所有控制器建筑在任何城市都可以 0 食物买下。
4. 想让某个城市能造单位，就在该城造 `Sandbox Entity Admission`（消耗 1 点 Admission，同时返还 1 点，等于只占一个名额）。
5. 想用 100 倍以外的档位（归零、0.01 / 0.1 / 10 / 1000 倍），先在该城买下 `Sandbox Advanced Console`（0 食物），其余 34 个档位才会出现在建造列表里。

关闭沙盒：在首都卖掉 `Sandbox Mode Admission`，资源归零，回到第 1 步。

## 能做什么

- 单城产出独立控制在 0.01x / 0.1x / 10x / 100x / 1000x，以及直接归零（金、锤、粮、瓶、琴、信、快乐）；常用档位默认只显示 100x，其余需先造控制台。
- 单城补给在 −50 到 +100 之间按档位增减。
- 地块改良瞬时完成、新单位满经验、直接触发胜利。
- 单位：`Sandbox Shelter`（512 移动的移民，随处铺城）、`Sandbox Melee`、`Sandbox Shooter`（射程 6 格、256 次攻击）、`Sandbox Road Builder`（秒修路）。

## 建造列表收纳

建造列表默认只显示 6 个 `100x` 档位和常驻功能项；归零、0.01x、0.1x、10x、1000x 共 34 个建筑默认**完全不出现**（不是灰显，是根本不在列表里），在该城买下 `Sandbox Advanced Console` 后一起出现。

实现方式：这些档位同时带两条同条件 unique。

- `Only available <in cities with a [Sandbox Advanced Console]>` → 条件不满足时判 `ShouldNotBeDisplayed`
- `Cannot be purchased <in cities without a [Sandbox Advanced Console]>` → 抵掉引擎的可见性回退

第二条是必需的：`Building.kt:302` 的逻辑是「只要还有能购买的途径就仍然显示」，而本模组所有控制器都是 0 食物购买，只加 `Only available` 会被这条规则拉回列表，变成看得见却点不动的死条目。

顺带说明：Unciv 建造列表底部那个「已关闭」折叠分类，是玩家在建筑详情里手动隐藏后写进存档的结果（`City.disabledConstructions` / `civ.disabledCityConstructions`），模组没有任何 JSON 接口能预置它，所以只能走上面这条门控路线。

## 本次修复

- `ModOptions.json` 补上缺失的逗号（原来解析失败，作者信息被静默丢弃）。
- `Only Available` → `Only available`：单位解锁条件原来因大小写不匹配从未生效。
- 三处写在 unique 前面的条件挪到句尾（原来触发 `text between or after conditionals`）。
- `Sandbox Entity Admission` 的解锁条件由「有 Key」改为「无 Key」，解开与原设计互锁的死循环；同时取消它的首都限制，恢复「每城买一张准入票」的用法。
- 弃用写法全部换成现行写法：空降、登船防御、地块修建时间、初始经验（`Experience` → `XP`）。
- 清除 `Units.json` 里 20 个 U+00A0 不间断空格（`Movement point cost` 系列原本完全匹配不上）。
- `+100/+1000 Happiness` 改用建筑的 `happiness` 字段；百分比控制器数值由 `[1000]%/[10000]%/[100000]%` 调整为 `[900]%/[9900]%/[99900]%`，让「10x/100x/1000x」名副其实（Unciv 百分比叠加在 100% 基线上）。
- 删除 `Sandbox Shooter` 的 `Blast radius [2]`：该 unique 只对核打击生效，普通远程攻击没有溅射。
- `No Happiness` 由 `Nullifies [Happiness]` 改为 `[-100]% [Happiness] [in this city]`：城市快乐走独立的 `updateCityHappiness`，`Nullifies` 那条路径够不着；百分比版本是引擎明确处理的。

## 文案与本地化

Unciv 的模组系统原生支持多语言：模组目录下的 `jsons/translations/<语言>.properties` 会随游戏语言自动加载（引擎侧 `Translations.kt` 遍历所有已安装模组读同一路径）。因此这里**保留英文对象名做标识，中文文案单独放一份**，共 65 条，覆盖全部建筑、单位、兵种类型与资源：

`jsons/translations/Simplified_Chinese.properties`

- 改措辞：直接编辑该文件，重进游戏即生效，不用动 jsons 里的对象名。
- 加繁体：复制成 `Traditional_Chinese.properties` 再改内容。
- 加其他语言同理，文件名用引擎的语言名（如 `Japanese.properties`）。
- 模组列表里显示的名字取**文件夹名**，不走翻译文件；要显示中文就把文件夹改名（例如「超级沙盒」），但仓库的更新链接会随之失效。

## 已知限制

- 没有 `Images/` 目录，建筑、单位、Admission 资源图标都是占位图。
- `[4] Range` 是加法，远程单位实际射程 6 格（原设计如此，未改）。
- 普通远程单位没有 AoE 机制（引擎只在核打击里读 `Blast radius`），射手靠 6 格射程 + 257 次攻击覆盖多目标；32767 攻防 + 257 次攻击，AI 回合可能明显变慢，测完记得关掉。
- `Modifier` 兵种类型没有任何单位引用，属于预留的空配置。
- `全国产出控制` 一节仍是空的占位注释。
