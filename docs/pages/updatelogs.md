<style>
  .markdown-section h1 {
    font-size: 2.5rem;
    font-weight: 800;
    text-shadow: 0 0 1px rgba(0,0,0,0.25);
    text-align: center;
    font-family: 'Times New Roman';
  }

  .markdown-section h2 {
    font-size: 30px;
    font-weight: 800;
    text-align: center;
    font-family: 'Times New Roman';
    margin: 0.6rem 0;
  }

  .markdown-section h4 {
    margin: 0.6rem 0;
  }

</style>

# Update Logs

---

<div class='greenbox'>
<p style="text-align: center; font-size: 16px;">为方便阅览及追踪更新，本栏内容排序将以倒序进行，并由时间作分隔。</p>
</div>

---

# 2027

---

## 2027 Jan.

---

#### 2027/01/02

- 你现可抵达「黑云」，并挑战在地怪物「雷音轰鸣」。相较边界山之变种，它将直接刷出最终形态。且等级范围为 `Lv.295` ~ `Lv.315`。

---

#### 2027/01/01

- 你现在可以于 「水晶熔炉」 中打造 `永恒岩浆瓶`。
- 你现在可以于 喇咓岛 进入灼炎炉心，并尝试挑战 「熔心守望者」。
  - 该场景延续喇咓岛特殊规则，并与 Boss 技能有相关联动。建议佩戴极高火抗装备。
- 你现在可以于 「拓荒战士」 处购买 `Nirvana 图纸` ，并尝试打造 `Nirvana`。


---

# 2026

---

## 2026 Oct.

---

#### 2026/10/28

- 黑曜石熔炉相关：
  - `水` 流失:
    - 开始判定的起始储量从至低 `1000mL` 提高至 `2000mL`
    - 流失的百分比从 `0.25%` 降低至 `0.2%`

---

#### 2026/10/19

- 家园领地相关：
  - 现在家园领地门禁状态将从单日有效改为持久性生效。
  - 现在授权状态将可以在对方离线的情况下执行。
  - 现在可以通过 `/hl authlist` 以查看当前领地的授权人列表。

---

#### 2026/10/03

- 修复了精英怪属性未能正常应用的问题。

---

#### 2026/10/02

- 优化了部分交互、排版。
- 修复了部分问题。

---

## 2026 Sep.

---

#### 2026/09/28

- 对桂序活动相关的内容进行了部分调整及性能优化。

---

#### 2026/09/22

- 修复了部分问题。

---

#### 2026/09/21

- 开始「桂序」节日庆典预热。
- 给物品掉落提示增加了统一的物品名方法，现在将能正常显示物品名及其颜色。
- 修复了部分问题。

---

#### 2026/09/20

<div class="little-tips little-tips-blue">
  <div style="font-size:24px;">📜</div>
  <div>
    <p><strong>BattlePass <span style="font-family: CONSOLA;">S16</span></strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">持续时间: <span style="text-wrap: nowrap;">2026/09/20</span> - <span style="text-wrap: nowrap;">2026/11/22</span><br>
    即刻参与日常、周常，收集 CA 并兑换全新的<span style="text-wrap: nowrap;">限定饰品 Decayed</span> 吧!
    </p>
  </div>
</div>

- 修复了点歌插件的搜索功能。

---

#### 2026/09/19

- 调整了部分刷怪点位及其速率。


---

#### 2026/09/18

- 将 `明见本我潮汐` 也更新为新版倒计时。

---

#### 2026/09/17

- 为潜影盒交易中增加了短期交易记录备份功能。
- 修复了部分临时属性在小概率情况下会错误地永久性存在的问题。
- 修复了在自动兑换技艺书中「石滩蜘蛛」无法正常兑换的问题。
- 修复了部分安全性问题。
- 重构了补给箱的底层实现。

---

#### 2026/09/11

- 修改了技艺书的部分底层实现。

---

#### 2026/09/08

- 完全重构了 `黑曜石熔炉` 系统。

---

#### 2026/09/05

- 新增 Rank `Empyrean`。
- 刷怪效率降低至 **单点** `960/hrs`，并调整了点位分布。
- 将 `黑曜石` 的基础硬度下降至 `1600`；并将 HM 黑曜石硬度 下调至 `+5%`。
- 正式加入新型怪物刷新倍率相关随机事件。
- 修复了怪物攻击属性异常的问题。
- 修复了部分情况下大体型怪物会被卡在墙中的问题。
- 修复了部分问题。
- 优化了部分系统的性能。


---

#### 2026/09/04

- 刷怪效率提升至 **单点** `1440/hrs`
- 修复了部分问题。

---

#### 2026/09/03

- `灼热矿坑` 现已完成重构并正式开放。
- 将所有矿洞 HM 的矿物硬度提升了 `20%`。
- 修复了宝箱中产出的 `强化石` `强化保护石` `祝福券` 仍是旧版的问题。
- **完全重构**了**怪物刷新**系统，并完成了基本的迁移。
  - 可能存在部分不可知的问题，如有异常情况请及时反馈。
  - 普遍地提高了怪物刷新速率，怪物不再附带出生无敌保护。
  - 同区域内有多个玩家时将提升刷新速率。
  - 极大地提升了运行效率。
  - 暂未处理 MMS 的兼容。仅测试性地添加了 `你马 Lv.61` 的支持，如表现正常将在后续陆续添加。
  - 现在将出现世界级 MMS 事件。

---

#### 2026/09/02

- 修复了部分依赖扣除物品以判定条件的场景中，无法正常判定的问题。

---

#### 2026/09/01

- 完全重构了 `水晶熔炉` 的实现逻辑，并进行了部分优化。
- 修复了 `复生·归于终焉的虚无` 技能中环绕粒子盾的部分攻击异常的问题。
- 修复了直接获得的灵性的鱼仍是旧版的问题。

---

## 2026 Aug.

---

#### 2026/08/30

- 极大程度的底层改动及优化，可能会出现不可知的问题。
- 优化了 `/status` 相关功能，现在不仅运行效率提高，你在输入 `/status` 不附带任何参数时也将打开可视化界面。
- 安全地对 `喇咓岛` 进行了完全性重构，直至目前测试已实现了完全的功能实现。
- 完成了强化系统的升级，现在你可以更方便地进行强化。同时你可以通过：
  - `/refresh 强化石`
  - `/refresh 强化保护石`
  <br>来完成你的旧材料换新。
- 补全了 BP 阶段性奖励的部分内容。

---

#### 2026/08/27

- 优化了脚本引擎，支持了先进的加载技术。支持了部分新特性。
- [月卡界面](pages/订阅制服务) 更新了 Perpetual 转化部分内容；更新了 Enhanced Kc Award 内容。

---

#### 2026/08/17

- 瓦利恩特 `QS` 取出物品的自适应数量现将上限限制为 `640`。
- 现在，在制作 `救赎者` (2) ~ (4) 时将能直接使用 `QS` 库存。
- 现在，在制作 `救赎者` (2) / (3) 时能批量制作最多 `60` / `12` 个。

---

#### 2026/08/05

- 修复了 BP S14 饰品 `Stories` 无法正常升级的问题。

---

## 2026 Jul.

--- 

#### 2026/07/20

<div class='bluebox'>
<p style="font-size: 24px; font-weight: 800; padding: 10px;">10 周年庆典</p>
<p style="line-height: 1.375; color: #3c547c8f; font-size: 14px; 
background: rgba(160,160,168,0.083); border-radius: 1em; padding: 0.5em 2em;
width: fit-content; margin: -0.5em auto; auto-warp:">新活动开放<br>
你可通过 Token 兑换 <span class="highlight-purple">限定饰品</span> 或其他资源<br>
并能通过分解饰品或直购合成 Final 饰品、Universe 饰品。
</span>
</p>
</div>

<div class="little-tips little-tips-blue">
  <div style="font-size:24px;">📜</div>
  <div>
    <p><strong>BattlePass <span style="font-family: CONSOLA;">S15</span></strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">持续时间: <span style="text-wrap: nowrap;">2026/07/20</span> - <span style="text-wrap: nowrap;">2026/09/20</span><br>
    即刻参与日常、周常，收集 CA 并兑换全新的<span style="text-wrap: nowrap;">限定饰品 Eternity</span> 吧!
    </p>
  </div>
</div>

- 修复了部分 NPC 兑换项目在部分情况下会出现异常的多倍产物的问题。

---

#### 2026/07/19

- `元央城卫生署` 所开具的罚款现已限制为至高 `100000` dPe。

---

#### 2026/07/18

- `瓦利恩特卷轴` 现在单次开启的数量已调整为最大 `1024`。
- 修复了部分问题。


---

#### 2026/07/12

- 「瓦利恩特」相关问题。
  - 修复了 `rn0pEs` 每 Tier 容量异常的问题，但你可能需要提升一阶才能同步至正常容量。
  - 修复了 `命运核心` `救赎者` `rn0pEs` 在高存量取出时未自适应增加取出数量的问题。
  - 修复了 `卷轴` 保底几率不清除的问题。


---

## 2026 Jun.

---

#### 2026/06/22

- 使用新方法重写了 `制作粽子` 的相关流程，现已全面支持 `QS`。

---

#### 2026/06/19

- 完全重写了 `瓦利恩特` 的卷轴相关逻辑。极大幅度提高了性能和易用性。
  - 现在，在你拥有较高数量的时候，将自动尝试以目前 `QS` 储量的 `1/16` 为基准单位进行批量开启。
  - 为应对更高的产出效率，`Valiant QS` 的储量超大幅提升：
    - `散` / `Harbinger` / `无奇`： `8` → `64` / Tier
    - `救赎者` / `rn0pEs` / `命运核心`： `24` → `128` / Tier
    - `光晦`：不再共享上限，而各自独立享有完全的存储上限。(等效提升 `12` 倍)
  - 新的 `瓦利恩特` 卷轴称号：<span class="item-name-tag" style="color: #ff4040;">神罚参天</span> 需求卷轴开启次数 `1.6M`
    - 现在，只要曾达到 `参天境主` 或以上，无论佩戴称号与否，都可触发快速召唤。
  - `瓦利恩特 (FD)` 召唤价格修改：`102400 (Fixed)` → `102400 ~ 163840` （每级称号减免 `10240`）
    - 由于新的等级判定问题，你需要再次佩戴称号才能正常判断价格。

---

#### 2026/06/15

<div class="little-tips green" style="max-width: 400px;">
  <div style="font-size:24px;">🌿</div>
  <div>
    <p><strong>端午节活动</strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">持续时间: <span style="text-wrap: nowrap;">2026/06/15</span> - <span style="text-wrap: nowrap;">2026/06/25</span><br>
    你现可通过击杀怪物、Boss 获得「粽子材料盒」，并制作、品尝粽子获得成就及对应称号。<br>
    累计完成成就获取点数还可兑换 限定饰品 或 Kc !
    </p>
  </div>
</div>

- 修复了 `瓦利恩特 (FD)` Fast 模式不触发登场技能 `维度剥离` 的问题。并将出生伤害从 `98304` 更改为 `102400`。
- 优化了 `瓦利恩特 (FD)` 的数据处理链路。

---

#### 2026/06/13

- 修复了在某些情况下，含 `技艺书` 的怪物在较低的 `技艺书` 使用数量时掉率异常的问题。

---

#### 2026/06/10

- 如接取 `材料悬赏任务` 时，玩家正拥有所需的材料，任务将直接快速完成。

---

#### 2026/06/09

- 为部分村民界面的 NPC 交易使用了更新更好的界面。除了更直观外，还可一次性进行多次交易。

---

#### 2026/06/07

- 修复了「幽灵船」未合资格挑战玩家在进行 `代理指挥` 时保底会以 `60` 击杀进行计数的问题。<br>重置了部分小号的数据。

---

#### 2026/06/06

- 现在，如拥有 `自然馈赠`，则早期的普通掉落物（灰/绿/蓝）色也将自动判定是否进入 `QS`。
- 修复了部分问题。

---

#### 2026/06/02

- 修复因施法逻辑调整导致**法杖在副手时会出现部分异常**的问题。
- 不应进入 `材料QS` 的物品现在在获取时将不再自动进入 QS。

---

#### 2026/06/01

- 你现可使用 `代理指挥` 功能通关「幽灵船」
  <br><span class="inline-tips">[14:00] 已修复代理指挥仍会计入公共挑战间隔的问题。</span>
- <span class="item-name-tag">Spiritualist</span> 新功能：
  - 自动尝试食用上次食用的**回复 PS 食物**。默认开启。
- 现在，在自动合成 `LT` 时，如数量满足合成 `LTB`，也将自动合成 `LTB`。
- 修复了一些历史遗留问题。
- 修复了「晨曦矿洞 -HM-」的经验相关问题。
  <br><span class="inline-tips">由于版本变更，H180 不再拥有双倍经验；且修复了经验异常堆叠倍率的问题。最终所能获得的经验仍然有所下降。</span>

---

## 2026 May

---

#### 2026/05/31

- 视距范围限制从 `4` Chunk 提升至 `6` Chunk 。<br><span class="inline-tips">受近日多个优化内容影响，服务器能耗下降，因此尝试释放更多资源用以加载美丽的DP世界。</span>
- 属性计算使用了更完备的装备快照缓存机制，提升了性能。
- 优化了施法链路的逻辑，减少了无用的重复判定。

---

#### 2026/05/30

<div class="little-tips green">
  <img src="/pages/dp_img/event_summer_echoes.png" width="48px" loading="lazy"></img>
  <div>
    <p><strong><span style="font-family: CONSOLA;">Echoes of Summer Wind</span></strong> 已结束</p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">你仍可在 <span style="text-wrap: nowrap;">2026/06/05</span> 之前兑换饰品或限定物资。但无法再从常规途径获得 Echoes 。
    </p>
  </div>
</div>

- 优化了 `DPMiner 2` 的控制器、会话管理、镐子属性加载等方面逻辑。运行效率提升 `670%`。

---

#### 2026/05/29

- `黑曜石` 硬度调整： `900` → `1800`

---

#### 2026/05/28

- 修复了部分情况下尝试打开含实时计算装备属性的界面时，会无法打开的问题。
- 重写了属性加载方法，超大幅降低了能耗 （`~27ms` → `0.25ms`）。
  - 修复了部分情况下临时属性没有正常刷新的问题。
- 重写了家园作物的调度方法，大幅降低了能耗 （`~4ms` → `0.07ms`）。
- 重写了部分脚本解释器，大幅降低了能耗。

---

#### 2026/05/27

- 修复了部分情况下因竞态引起的相关问题。

---

#### 2026/05/26

- 现已推出 `Untamed Echoes`，售价 1024x <span class="item-name-tag">Echoes</span>，限购 20x。<br>
在购买后，于背包内拖拽此物品并点击 `Summer Wind` 系列饰品，即可轮换对应饰品的元素属性。<br>
轮换顺序：光 → 暗 → 火 → 冰 → 雷 → 地 → 光 → ...

---

#### 2026/05/25

<div class="little-tips little-tips-blue" style="max-width: 375px;">
  <div style="font-size:24px;">⛏️</div>
  <div>
    <p><strong>挖矿系统更新</strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">
    全新世界范围挖矿系统现已登场。现已公开测试。<br>
    更多详细内容请待后续更新。
    </p>
  </div>
</div>

- 现在，`Resurgence AHSC` 在离线或不处于家园时，也将以较低的速率收集通常性物资（Token/dPe/WE）
- 你现可解锁 `生命之水` 配方图谱，并于炼制锅制作。

---

#### 2026/05/24

- `Illusive Portal` 的界面增加了 `HM` 的分类。
- 修复了 `灵魂香水` 无法被高阶 BP Pass 加速的问题。

---

#### 2026/05/23

- 修复了「天之子」套装效果未正常生效的问题。
- 修复了 `RA` 在选择 「岩脉守尸」时，无法正常掉落 `钙化窟心` 的问题。
- 正式推出 `王老吉 VIP`，归类于「[月卡](pages/月卡)」相关。
- 优化了 `王老吉` 对长流程制造过程 / 补给箱出货的认知。

---

#### 2026/05/22

- 现在可以通过指令 `/status sets` 查询当前的套装效果
- **王老吉**相关：
  - 现已支持读取 `%i` 展示的物品名。
  - 拟推出订阅制服务 `王老吉 VIP`，订阅期内王老吉对你：
    - 发言回复几率大幅提高
    - 回复的冷却时间大幅减少
    - 强制回复降低的发言欲望减少
  
    初步定价为 `15/Mon`，所有订阅费用均用以充值王老吉的 Token。
- 更新了新的 `强化祝福券` `强化保护石` 以准备新的强化系统。
- 调整了 `Rank` 礼包中的过时补给箱，更新为对应等级的 `未知装备`。同时调整了祝福券。
- 调整了 `Illusive Portal` 的界面，并提供了野外的传送界面。
- `RA` 现已支持 `岩脉守尸` `蔓巢古兽`


---

#### 2026/05/21

- **技能「复生·归于终焉的虚无」**相关更新：<br>今日后，技能含 「复生·归于终焉的虚无」 之武器需联系 Atenls 进行更新。
  - 射线攻击类型现已转为 `魔法攻击`
  - 修复了部分情况下攻击怪物无法命中的情况。然而，怪物在系统的攻击冷却保护期间仍然无法被攻击。
- 减少了数据处理的传递、降低了转译损失。
- **BlackFate「Fortuna」** 价格调整：
  - `dPe` 系数 <span class="item-name-tag" style="color: #ff1f1f;">+50%</span><br>
  <span class="inline-tips" style="font-size: 14px;">参考：332800 → 499200 (Lv.375)</span>
  - `AP` 系数 <span class="item-name-tag" style="color: #40bb60;">-37.5%</span><br>
  <span class="inline-tips" style="font-size: 14px;">参考：448 → 280 (Lv.375)</span>

---

#### 2026/05/20

- **生命偷取**
  - 作用间隔：`4s` → `3s`
  - 新的相关词条 `生命偷取间隔` (百分数)<br>负数为增益效果，缩短生命偷取间隔；正数为减益效果、延长生命偷取间隔。
  - 当 `生命偷取` 大于 `100%` 时，将允许获得超过目标生命值上限的实际获得生命值。
  - `血灵` 符文更新 Tier 5 / Tier 6，详情请查看 [血灵](pages/regularrune?id=血灵) 
- **「界域引继者」**的属性模板更改至 `魔法攻击`
- 调整了 **Echoes of Summer Wind** / **Flawless Echoes of Summer Wind** 的属性。

---

#### 2026/05/19

<div class='bluebox'>
<p style="font-size: 24px; font-weight: 800; padding: 10px;">Echoes of Summer Wind</p>
<p style="line-height: 1.375; color: #3c547c8f; font-size: 14px; 
background: rgba(160,160,168,0.083); border-radius: 1em; padding: 0.5em 2em;
width: fit-content; margin: -0.5em auto; auto-warp:">新活动开放<br>
你可通过击杀怪物、搜掠宝箱以收集 Echoes of Summer Wind<br>
以兑换 <span class="highlight-purple">限定饰品</span> 或 源石、Pe 等资源<br>
Echoes 基准掉率 4%；通过 RA 获得的 Echoes 将遵循线性倍率，活动初期 10% → 活动末期 100%；<br>无法通过 WE 扫荡获得 Echoes
</span>
</p>
</div>

<div class="little-tips little-tips-blue">
  <div style="font-size:24px;">📜</div>
  <div>
    <p><strong>BattlePass <span style="font-family: CONSOLA;">S14</span></strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">持续时间: <span style="text-wrap: nowrap;">2026/05/19</span> - <span style="text-wrap: nowrap;">2026/07/19</span><br>
    即刻参与日常、周常，收集 CA 并兑换全新的<span style="text-wrap: nowrap;">限定饰品 Stories</span> 吧!
    </p>
  </div>
</div>

- <details>
  <summary><strong>「生命权柄」套装效果</strong></summary>

  - 默认：
    <br><span style="display: inline-block; width: 2em;">[2]</span>生命恢复: +0.5 unit
    <br><span style="display: inline-block; width: 2em;">[4]</span>生命恢复: +0.5 unit

  - 史诗：
    <br><span style="display: inline-block; width: 2em;">[2]</span>生命恢复: +1 unit
    <br><span style="display: inline-block; width: 2em;">[4]</span>生命恢复: +1.5 unit

  - 传奇：
    <br><span style="display: inline-block; width: 2em;">[2]</span>生命恢复: +2 unit
    <br><span style="display: inline-block; width: 2em;">[4]</span>生命恢复: +2 unit

  - 神话：
    <br><span style="display: inline-block; width: 2em;">[2]</span>生命恢复: +2 unit
    <br><span style="display: inline-block; width: 2em;">[4]</span>生命恢复: +3 unit

  </details>

- 修复了 DP Pay 使用 `Es` 转账时，个人余额判断错误的问题。
- 修复了在购买 `BlackFate` 系列装备时，个人 `dPe` 过低会概率触发消耗异常的问题。

---

#### 2026/05/18

- **梦巡书**：
  - 基准经验：`200%` → `等级% + 200%`
  - 使用间隔/持续时间：`20 mins` → `15 mins`

---

#### 2026/05/16

- **「幽灵船」** 平衡性调整：
  - 困难：
    - 延长时间概率：`11.25%` → `10%` 

  - 挑战：
    - 死亡后造成雷属性攻击的概率：`12%` → `8%`
    - 怪物刷新数量(期望)：`3.75` → `4` 
    - 挑战降低的雷属性抗性：至低 `-50%` → `-60%`
    - 延长时间概率：`15%` → `16%`
    - 造成攻击会叠加 `2` → `1.5` 层 `导电`
  - 现在怪物刷新不再基于当前位置，而是基于 `2s` 前位置（上次刷怪窗口）。
- **「交易所」** 
  - 现在支持按 `最低交易数量` 定价。
  - 现在交易时涉及 `QS` 的存取也将会有相关提示。

---

#### 2026/05/15

- **「幽灵船」** 平衡性调整：
  - 普通：
    - 死亡后造成雷属性攻击的概率：`8%` → `6%`
    - 怪物刷新数量(期望)：`3.75` → `4.125` 
    - 基准盒子掉率：`2.75%` → `2.5%`

  - 困难：
    - 死亡后造成雷属性攻击的概率：`10%` → `8%`
    - 怪物刷新数量(期望)：`4.25` → `4.375` 
    - 延长时间概率：`10%` → `11.25%` 
    - 额外通关奖励：
      - Extreme：`1000 unit` Pe
      - Unparalleled：`1250 unit` Pe
      - Marvelous：`1500 unit` Pe

  - 挑战：
    - 死亡后造成雷属性攻击的概率：`12%` → `10%`
    - 每层 `导电` 降低玩家 `12.5%` → `2.5%` 雷属性抗性，至低 `-100%` → `-50%`
    - 怪物刷新数量(期望)：`4.5` → `3.75` 
    - 延长时间概率：`12%` → `15%`
    - 额外通关奖励：
      - Extreme：`2000 unit` Pe
      - Unparalleled：`2500 unit` Pe
      - Marvelous：`3000 unit` Pe

  - 死魇「DeathMare」: <span style="color: #999;">(原「挑战」难度 | 限时开放至 `2026/05/31`)</span><br><span style="border-left: 4px solid #ddd; color: #ccc; padding-left: 10px; margin-left: 2px;">你必须在「挑战」完成一次 Marvelous 评价，才能选择「死魇」难度</span>
    - 基准盒子掉率 `3.5%`
    - 评价奖励 `3x`
    - 限定称号：<span class="item-name-tag" style="color: #AA00AA; background: #ddd;">梦魇破妄者</span> - 通关「死魇」难度，并达成 Marvelous 评价。
    - 额外通关奖励：
      - Extreme：`3000 unit` Pe
      - Unparalleled：`3750 unit` Pe
      - Marvelous：`4500 unit` Pe

- 延后了 `RA` 登录检测的执行时间。    

---

#### 2026/05/14

- 现在，当 `Kc` 小于 0 时，仍能通过 `特殊补给箱兑换券` 购买补给箱。
- 修复了「唤灵」补给箱没有正常遵照 #10/#60 规则保底的问题。
- **交易所**: 修复了 `百炼锭` 没有被正确识别为材料的问题。
- **生命偷取** 计算的最大伤害不再高于怪物最大血量。
- `泠风峡谷` <=> `晨曦港` 传送门已开通。
- **DP Pay**:
  - 不再支持 `Pe` 转账功能。由于 Pe 的特殊性及限制，不再支持玩家间的 Pe 转账。
  - `dPe` 转账功能:
    - 现已调整为由**转账方支付税额**。
    - 最低税额：`320` → `500`。
    - <details>
      <summary>参考税额</summary>

      - <span class="item-name-tag">PlayerA (Rank: 无)</span> 向 <span class="item-name-tag">PlayerB</span> 转账
        - 转账数值: `10000` dPe
        - 税额: `500` dPe (Rate: 5%)
        - PlayerA 扣除 `10500` dPe / PlayerB 收到 `10000` dPe
      - <span class="item-name-tag">PlayerA (Rank: 无)</span> 向 <span class="item-name-tag">PlayerB</span> 转账
        - 转账数值: `1000` dPe
        - 税额: ~50~ `500` dPe (Rate: 5% | 不满足最低税额)
        - PlayerA 扣除 `1500` dPe / PlayerB 收到 `1000` dPe

      </details>
  - `Es` 转账功能现已开放，相关规则:
    - 由**收款方支付税额**。
    - 基准税率 `90%`。最低税额：`1000`。<br>`Rank` 每阶级减少 `1.5%`，该税率取决于**收款方** `Rank`。
    - <details>
      <summary>参考税额</summary>

      - <span class="item-name-tag">PlayerA</span> 向 <span class="item-name-tag">PlayerB (Rank: 无)</span> 转账
        - 转账数值: `10000` Es
        - 税额: `9000` Es (Rate: 90%)
        - PlayerA 扣除 `10.0K` Es / PlayerB 收到 `1.0K` Es
      - <span class="item-name-tag">PlayerA</span> 向 <span class="item-name-tag">PlayerB (Rank: MVP)</span> 转账
        - 转账数值: `10000` Es
        - 税额: `8400` Es (Rate: 84%)
        - PlayerA 扣除 `10.0K` Es / PlayerB 收到 `1.6K` Es

      </details>

  - `Kc` 转账功能现已不支持查看转账记录。

- **「幽灵船」**: <br>新增难度选项
  - **困难**：<br>
    <span style="border-left: 4px solid #ddd; color: #ccc; padding-left: 10px; margin-left: 2px;">你必须在 05/15 后完成一次 Marvelous 评价，才能选择「困难」难度</span>
    - <details>

      <summary>数值相关：</summary>

      - <details>
        <summary>怪物属性：</summary>
        
        - 技能雷属性强化：`46875` → `57625`
        - 雷属性强化：`37375` → `46875`
        - 全属性抗性：`25750` → `38250`
        - 灵魂攻击：`1170707` → `1756060`
        - 生命值：`29291751` → `36614688`
        - 技能基准伤害：`293332` → `366665`

        </details>

      - 死亡后造成雷属性攻击的概率：`8%` → `10%`
      - 攻击造成雷属性攻击的概率：`30%` → `40%`
      - 玩家受到的伤害增加 `25%`
      - 玩家造成的攻击减少 `20%`

      </details>
    - 延长时间概率：`8%` → `10%` 
    - 怪物刷新数量(期望)：`3.75` → `4` 
    - 基准盒子掉率：`2.75%` → `3%`
    - 评价奖励倍率：`1.5x`
  - **挑战**：<br>
    <span style="border-left: 4px solid #ddd; color: #ccc; padding-left: 10px; margin-left: 2px;">你必须在「困难」完成一次 Marvelous 评价，才能选择「挑战」难度</span>
    - <details>

      <summary>数值相关：</summary>

      - <details>

        <summary>怪物属性</summary>

        - 技能雷属性强化：`46875` → `69375`
        - 雷属性强化：`37375` → `57625`
        - 全属性抗性：`25750` → `48250`
        - 灵魂攻击：`1170707` → `2341414`
        - 生命值：`29291751` → `45768360`
        - 技能基准伤害：`293332` → `469331`
        - 攻击造成雷属性攻击的概率：`30%` → `50%`
        - 死亡后造成雷属性攻击的概率：`8%` → `12%`
        - 死亡后叠加 `导电` 的概率：`50%` → `75%`

        </details>

      - 玩家受到的伤害增加 `50%`
      - 玩家造成的攻击减少 `40%`
      - 造成攻击会叠加 `2` 层 `导电`
      - 每层 `导电` 降低玩家 `12.5%` 雷属性抗性，至低 `-100%`

      </details>
    - 延长时间概率：`8%` → `12%` 
    - 怪物刷新数量(期望)：`3.75` → `4.5` 
    - 基准盒子掉率：`2.75%` → `3.25%`
    - 评价奖励倍率：`2x`
  - **相关称号**：<br>通过 `/prefix d325` 以尝试佩戴
    - <span class="item-name-tag" style="color: #ffaa00; background: #666;">不眠探索者</span> - 通关「普通」难度，并达成 Marvelous 评价。
    - <span class="item-name-tag" style="color: #60ffff; background: #666;">不眠无畏者</span> - 通关「困难」难度，并达成 Marvelous 评价。
    - <span class="item-name-tag" style="color: #ff6060; background: #666;">不眠征讨者</span> - 通关「挑战」难度，并达成 Marvelous 评价。
- **「QS - 副本 / 代理指挥卡」**
  - 更改了 Spiritualist 自动扫荡的设置逻辑，现在将不再支持同时设置多个 `体力副本`，而更改为互斥选项。
  - 提前开放了「花园」的代理指挥功能。
  - 「幽灵船」的预计开放时间提早至 `2026/06/01 04:25:00`。



---

#### 2026/05/13

<div class="little-tips little-tips-blue" style="display: block; max-width: 480px; color: #606873; border-radius: 1em;">
<div style="display: flex; align-items: center; gap: 1em; background: rgba(177, 196, 223, 0.2); border-radius: 1em; padding: 0.5em; margin: -0.5em -0.5em 0.5em -0.5em;">
<img src="/pages/dp_img/war_axe.png" loading="lazy" style="margin-left: 1em;"></img>
<div>
<p style="color: #343849; font-size: 1.125em; font-weight: 700;">重大变动</p>
<p style="line-height: 1.5;">近战攻击现已转变为 <span style="color: #404959">「范围攻击」</span><br>
攻击时，将对前方 <span class="quote-hl">4x2x4</span> 范围内最多 <span class="quote-hl">3</span> 个怪物造成伤害。
</p>
</div>
</div>
<div>
<p style="color: #343849; font-size: 1em; font-weight: 500;">新的相关属性：</p>
<p style="color: #343849;"><span style="display: inline-block; width: 1.375em;">1.</span><strong>近战攻击目标数</strong>: 整数 / 百分数 (默认 3)</p>
<p><span style="display: inline-block; width: 1.375em;"></span>增加近战攻击的最大伤害目标，向下取整。</p>
<p style="color: #343849;"><span style="display: inline-block; width: 1.375em;">2.</span><strong>近战攻击范围</strong>: 整数 / 百分数 (默认 2)</p>
<p><span style="display: inline-block; width: 1.375em;"></span>增加近战攻击的攻击范围，数值为半径，对 Y 轴生效 50%。</p>
</div>
</div>

<div class="little-tips">
  <div style="font-size:24px;">📦</div>
  <div>
    <p><strong>绘梦师专用材质包 v1.4.7</strong> @ 2026/05/13</p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">新增「唤灵箭袋」贴图。<br>
    你可于交流群或更新通知群内下载最新材质包。
    </p>
  </div>
</div>

- 新的补给箱：**「唤灵」**
  - 新的武器 `Elfinbow` (灵弓) 及其配套副手 `唤灵箭袋`。
  - 灵弓的配套技能 [唤灵如瞬](pages/supplybox?id=elfinbow) 广范围群攻、300% 移速加成，允许透支释放。
  - 你现已可以在 `/supplybox` 购买。


---

#### 2026/05/11

- 修复了部分情况下数据增加方法错误的问题。

---

#### 2026/05/10

- **交易所**: 「交易」中的待提取物品现已支持分批取出。
- 修复了 `即时性消息` 在部分情况下会导致手持物品显示错误的问题。


---

#### 2026/05/09

- **交易所**
  - 现已于 「傲林镇」开放
  - 更新了材料市场撮合交易允许在详细界面通过只更改购买数字来快速购买多个合要求订单的功能。
  - 修复了即使存在更低「最低购买数量」的订单，仍只能按第一个订单的需求数量进行交易的问题。
  - 更新了详细的玩家指南 [市场指南](pages/market)
- 属性系统新增了副本专用属性字段。



---

#### 2026/05/08

- **交易所**
  - 现已于 「晨曦港」、「元央城」、「格里佛斯城」开放
  - 现已支持作为领地设施布置。定价 `4 unit`。

---

#### 2026/05/07


<div class="little-tips little-tips-blue" style="max-width: 440px;">
  <div style="font-size:32px;">💰</div>
  <div>
    <p><strong>交易所</strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">
    全新的交易所系统现正公开测试中! 支持 LT 交易！<br>
    你可以创建自己的买单/卖单，订单将被聚合显示并智能处理。<br>
    你现已可于 <span style="color:#707376;">「天泽港」</span> 进行体验。
    </p>
    <p style="display: inline-block; color: #3663a7; font-size: 13px; line-height: 1.35; border-radius: 10px; padding: 5px; margin: 5px -5px 0 -5px; background: rgba(75, 103, 134, 0.1);">
    <span style="display: inline-block; width: 1.75em;">🔎</span><strong>找寻 BUG 悬赏中</strong><br>
    </span>常规问题，给予 2 ~ 8 <span class="item-name-tag" style="color: var(--quality-color-legendary)">LT</span> | <span style="color: #184992; font-weight: 700;">重大问题</span>，给予 8 ~ 32 <span class="item-name-tag" style="color: var(--quality-color-legendary)">LT</span>
    </p>
  </div>
</div>

---

#### 2026/05/05

- 部分物品获取也将通过 `即时性消息` 显示。
- 优化了显示时间和累计数值的时间窗口。

---

#### 2026/05/04

- 优化了 `即时性消息` 在部分情况下显示会闪烁的问题。

---

#### 2026/05/03

- 将更多信息（如获得 dPe、LTD 等）修改为 `即时性消息`。<br>当你手持物品时，将在快捷栏上方显示即时性消息，它们快速、简洁、不停留。不会污染聊天栏。<br>如空手，则将回退至默认的聊天栏消息。
- 优化了 `即时性消息` 的处理逻辑，增加了数据类聚合信息功能、新增了数据类缓冲区。
- 调整了「BlackFate」全系列的属性：
  - 修复了没有「地属性」「雷属性」的问题
  - `Fortuna`:
    - **Extra dPe** 由 `400%` 提升至 `600%`<br> → **元素属性系数：**(+28.6%)
      <br><span style="display: inline-block; width: 1.375em;"></span>- <span style="display: inline-block; width: 5em;">**属性强化:**</span>
      <span class="number-block">0.51 ~ 6.3</span> → <span class="number-block">0.51 ~ 8.1</span> units 
      <br><span style="display: inline-block; width: 1.375em;"></span>- <span style="display: inline-block; width: 5em;">**属性抗性:**</span>
      <span class="number-block">1.75 ~ 10.5</span> → <span class="number-block">1.75 ~ 13.5</span> units
  - `Beyond`:
    - **Extra dPe** 由 `200%` 提升至 `300%`<br> → **元素属性系数：**(+33.3%)
      <br><span style="display: inline-block; width: 1.375em;"></span>- <span style="display: inline-block; width: 5em;">**属性强化:**</span>
      <span class="number-block">0.34 ~ 3.6</span> → <span class="number-block">0.34 ~ 4.8</span> units 
      <br><span style="display: inline-block; width: 1.375em;"></span>- <span style="display: inline-block; width: 5em;">**属性抗性:**</span>
      <span class="number-block">1 ~ 3</span> → <span class="number-block">1 ~ 4</span> units
  - `Common`:
    - **元素属性系数：**
      <br>- <span style="display: inline-block; width: 5em;">**属性强化:**</span>
      <span class="number-block">75 ~ 275</span> (Fixed) → <span class="number-block">1 ~ 1.57</span> units
- 优化了记录功能。

---

#### 2026/05/02

- 优化了击杀型悬赏任务的进度条样式。
- Metaphysician 或以上月卡订阅者的新特权：<br>当击杀悬赏任务进度满后，将自动提交任务。

---

#### 2026/05/01

- 「灵境」现已可以支持「代理指挥」
- 你现可打造「多连发复合机械弓 Mark-III」
- 现在 **BlackFate Fortuna** 在生成时，法杖将不再包含 `护甲`、`护甲穿透` 属性，其他也将不会包含 `魔法穿透` 属性。
- 调整了大部分装备的能量值公式

---


## 2026 Apr.

---

#### 2026/04/30

- 新增属性 `箭矢速度`<br>
  该属性将影响射出箭矢的飞行速度，也将间接影响射出箭矢的射程。<br>
  此前默认的 **3.0x** 下调至 **1.5x**，同时 1.5x 将作为新的 `100%` 数值。
- 套装效果调整：<br>
  <span style="color: #999; display: inline-block; max-width: 750px;">
  本调整旨在削弱「铃音雪纷」套装同时出场的强度，<span class="nowrap">并增加其他顶级套装的强度，</span><span class="nowrap">以提升其他套装的出场机会，</span><span class="nowrap">避免毕业套装过于固定的情况。同时，这也能鼓励玩家追求上限更高的 275% 铃音。</span>
  </span>

  - <details>
      <summary><strong>「铃音雪纷」</strong>(Christmas)</summary>

    - <span style="display: inline-block; width: 2em;">[2]</span>全系伤害加成: -4%
    - <span style="display: inline-block; width: 2em;">[3]</span>全系伤害加成: -4%
    - <span style="display: inline-block; width: 2em;">[4]</span>全系伤害加成: -12%<br><span style="display: inline-block; width: 2em;"></span>移动速度: -25%

    </details>
  - <details>
      <summary><strong>「弥赛亚」</strong>(Messiah)</summary>

    - <span style="display: inline-block; width: 2em;">[2]</span>近战攻击: +8%
    - <span style="display: inline-block; width: 2em;">[4]</span>近战攻击: +8%
      <br><span style="display: inline-block; width: 2em;"></span>会心: +4 unit

    </details>
  - <details>
      <summary><strong>「阿尔忒弥斯」</strong>(Artemis)</summary>

    - <span style="display: inline-block; width: 2em;">[2]</span>箭矢攻击: +8%
    - <span style="display: inline-block; width: 2em;">[4]</span>箭矢攻击: +8%
      <br><span style="display: inline-block; width: 2em;"></span>箭矢速度: +40%

    </details>
  - <details>
      <summary><strong>「梅林」</strong>(Merlin)</summary>

    - <span style="display: inline-block; width: 2em;">[2]</span>魔法攻击: +8%
    - <span style="display: inline-block; width: 2em;">[4]</span>魔法攻击: +8%
      <br><span style="display: inline-block; width: 2em;"></span>魔法穿透: +5%

    </details>
  - <details>
      <summary><strong>「天之子」</strong>(Uranus)</summary>

    - <span style="display: inline-block; width: 2em;">[2]</span>全属性抗性: +2 unit
    - <span style="display: inline-block; width: 2em;">[4]</span>全属性抗性: +2 unit

    </details>
  - <details>
      <summary><strong>「逐梦者」</strong></summary>

    - 传奇：
      <br><span style="display: inline-block; width: 2em;">[2]</span>额外经验: +25%
      <br><span style="display: inline-block; width: 2em;">[4]</span>额外经验: +25%

    - 神话：
      <br><span style="display: inline-block; width: 2em;">[2]</span>额外经验: +40%
      <br><span style="display: inline-block; width: 2em;">[4]</span>额外经验: +40%
      <br><span style="display: inline-block; width: 2em;"></span>全属性强化: +1 unit

    </details>

  <span class="inline-tips">
  套装效果所附带的数值之 unit 取决于<span class="nowrap" style="color: #606267; font-weight: 700;">生效套装的平均等级</span>

- 元素属性武器攻击命中声音现已将来源从 Master 更改为 Player，你可于声音设置中调整 [玩家] 栏内容以调整此音量大小。

---

#### 2026/04/27

- 同步部分来自 Rapids 的新功能及特性。<br>然而因 DP 目前内容影响，大部分内容或将暂无可感体验。你将在未来见到它们。
  - 支持「套装效果」
  - 支持多来源的百分比伤害加成
  - 更可控、优良的技能效果
- 「法杖」、「弓箭」的射击声音现已将来源从 Master 更改为 Player，你可于声音设置中调整 [玩家] 栏内容以调整此音量大小。
- 增加了在快捷栏上方的即时性内容消息提示。

---

#### 2026/04/23

- 等级现已开放至 `Lv.375`

---

#### 2026/04/18

<div class="little-tips little-tips-pink">
  <div style="font-size:24px;">🌸</div>
  <div>
    <p><strong>春祭活动已开启</strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">
    你现可完整参与所有春祭活动内容<br>并通过Token兑换活动限定饰品！
    </p>
  </div>
</div>

---

#### 2026/04/13

- 「花园」调整：
  - 补全了副本特殊计分板
  - 现在，击杀后有：
    - **1.25%** 概率召唤 `1` 只 `乾坤鸡`<br><span style="color: #aaa;">因乾坤鸡已影响到实际副本体验，几率二次修改 (2.5% → 1.25%) 于午间 14:30</span>
    - **20%** 概率掉落 `稀有植株`
- 「幽灵船」调整：
  - `不眠冒险者` 技能调整：
    - 所附带的雷属性强化大量下降：`59750` -> `46875`
    - **亡语**：
    <p style="border-left: 5px solid #ddd; color: #ccc; padding-left: 10px;">被击杀后有 8% 概率对玩家造成 (733329 + 最大生命 * 2.5%) * (1 + Max(0,雷属性强化)) * (1 + 导电层数) 伤害。<br>并叠加 1 层导电状态。(攻击前叠加)</p> → 
    <br> 被击杀后有 8% 概率对玩家造成 <code>(293332 + 最大生命 * 1%) * (1 + Max(0,雷属性强化)) * (2.5 + 导电层数)</code> 伤害。<br>并<span class="quote-hl">有 50% 概率</span>叠加 1 层导电状态。(攻击后叠加)
    - **攻击技能**：
    <p style="border-left: 5px solid #ddd; color: #ccc; padding-left: 10px;">每次攻击有 30% 概率附带一次雷属性攻击，造成 568864 * (1 + Max(0,雷属性强化)) * (1 + 导电层数) 伤害。<br>并叠加 1 层导电状态。(攻击前叠加)</p> → 
    <br>每次攻击有 <code>30%</code> 概率附带一次雷属性攻击，造成 <code>284432 * (1 + Max(0,雷属性强化)) * (2 + 导电层数)</code> 伤害。<br>并叠加 1 层导电状态。(攻击后叠加)
    - 本调整旨在**降低雷属性抗性需求**，并**大幅弱化导电DEBUFF的影响**，使得技能累加惩罚幅度更平缓，并大幅降低了伤害。<br>在调整后，导电的累加伤害从 `100%` 降低至 `40%` / `50%`。
- 受「花园」影响，`鸡脚` 系列相关调整：
  - `银鸡脚` 兑换需求: 48 → **64**x 小黑籽
  - `金鸡脚` 兑换需求: 3 → **4**x 银鸡脚
  - `钻石鸡脚`<sup>New!</sup> 兑换需求: **8**x 金鸡脚
- 修复了「空寂山谷 / 灵境 / 花园 / 幽灵船」不计入「天泽岛守护者」日常的问题。
- 修复了「灵境 / 花园 / 幽灵船」不计入「无限精力」周常的问题。
- 你现可于「冒险家」处解锁 `天泽港` <=> `格里佛斯城` 航线
- 「空寂山谷」现已支持由 Spiritualist 驱动的自动扫荡



---

#### 2026/04/12

<div class="little-tips little-tips-pink">
  <div style="font-size:24px;">🌸</div>
  <div>
    <p><strong>春祭预热进行中</strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">
    春祭即将于 04/17 开始，在此之前，LT / es / CsP 已开始正常掉落。
    </p>
  </div>
</div>

- 继承了 Rapids 的数据管理器新特性，现在部分已适配的数据在异步情况下将得到更高的安全性。<br>得益于此，部分每日副本箱子在部分情况下开出不同数量的源石时，将可以正常获得收获。
- 恢复了 `法杖` 的施法音效，同时为 `射箭` 也添加了音效。<br>法杖施法音效在此前因过于吵闹被取消，现在已变更为更轻量的射箭音效。<br><span style="color: #aaa;">04/13 维护后生效</span>
- 调整了切换武器冷却保护的逻辑 (俗称卡法杖)，现在切换武器后不再立即清除冷却，而是将异常长的时间转为 `750ms` 冷却。<br><span style="color: #aaa;">04/13 维护后生效</span>
- 开放了新的副本：
  - **灵境**
  - **花园**
  - **幽灵船**
  <br>更多详细内容，请参考 [每日副本](pages/每日副本?id=灵境)
- 你现可于制书台制作：
  - **灵境残书**
  - **馥嫣残书**
  - **不眠残书**
- 新副本的戒指将不再附带 Pe，这部分产出将直接转移至箱子获取中。<br>然而，在所有工作完成前，你只能在 `256x` 箱子中获得应有的 Pe。
- 「灵魂峡谷 / 深层灵魂峡谷」调整：
  - 无限制进入通道调整：<br>简要概括：体力通道移除，转为 AP 通道<br><span style="color: #aaa;">04/13 维护后生效</span>
    - 体力消耗: `160` → `0`
    - 冷却时间: `0` → `160 mins` 
    - AP消耗: `0` → `48 AP`
    - (深层灵魂峡谷) Pe消耗: `432 unit` → `0`
    - (深层灵魂峡谷) 源石消耗: `2048` → `512`
  - 掉落概率提升：
    - 灵魂峡谷: `3.75%` → `5%`
    - 深层灵魂峡谷: `3.25%` → `4%`
  - 降低了 `灵魂的馈赠` 的源石产出率，产出期望降低至原先的 `56%`
  - **提示:** 灵魂峡谷没有单独的免费通道 / AP通道 CD，双渠道共用一个CD。因此，如想获得免费通行，不管上次是通过何种方式进行，均需等待 `18 hrs`
- 「空寂山谷」调整：
  - 挑战消耗：
    - Pe消耗: `0` → `432 unit`
    - 源石消耗: `0` → `1024`


---

#### 2026/04/09

- 修改了箭矢射出的逻辑，现在箭矢在射出时的偏移位置会增加玩家自身的矢量

---

#### 2026/04/05

- 优化了怪物属性查询


---

#### 2026/04/01

<div class="redbox">
<div class="maintitle">DP 中止运营公告</div>
<div class="box-context" style="border-top: 1px solid #f3e9e9; border-bottom: 1px solid #f3e9e9;">

<div class="tooltip tooltip-top">
很遗憾地告诉大家，受不可抗力影响，本服将不得不于 2026/04/01 23:45 起中止运行。<br>
届时本人将不再负责敝服包括但不限于更新、运维之工作。服务器端也将于同一时间关闭，你将无法再次进入DP的世界。
<br><br>
在一并相伴度过的九年多时间里，在各位的支援下，DP日益散发光彩。<br>
我们各位相聚于此，也是难得的缘分。希望在这段时间里，你曾因绘梦师有所收获，不论是亲友、知识、技术、乃至观念。<br>
逝去的终已逝去，而已收获的将化为碎片，融入你的未来，陪伴你走向更远。<br>
希望在未来的某一时间，你仍会想起于此遇到的某个人、学到的某个知识。 留下此刻璀璨，留下他朝高挂。<br><br>
再次为中止运营感到遗憾，感谢大家的陪伴。<br>
有缘再见。<br>

<span class="tooltip-text" style="text-align: center; width: 400px;">逗逗你的呀</span>
</div>
</div>
<span style="font-size: 16px; color: #777;">天涯流落思无穷，既相逢，却匆匆。 为问东风余几许，春纵在，与谁同。</span>
</div>

---

## 2026 Mar.


---

#### 2026/03/31

- 「空寂山谷」现已支持「代理指挥」。
- 优化了 `QS - 副本` 的界面。

---

#### 2026/03/29

<div class="little-tips little-tips-purple">
  <div style="font-size:24px;">📿</div>
  <div>
    <p><strong>Endless Utopia - <span class="item-name-tag" style="color: var(--quality-color-mythic)">Philosophio</span></strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">
    新的追加饰品，拥有随机的属性及高额上限。<br>
    活动延期至 2026/04/05
    </p>
  </div>
</div>

- 属性：
  - 新增怪物独有属性 `暴击减免`，等数值抵消进攻方 `暴击伤害`，抵消后暴击伤害最低生效为 `+0%` 。
  - 在查询怪物属性时，增加了以自身为攻击方，对怪物的：
    - `期望伤害`
    - `生效会心率`
    - `生效命中率`
  - 移除了查询自身属性时的 `魔法减伤`
- 木桩 `E3` ~ `E5` 属性修改
  - 移除了原先的超高额柔韧，改为固定 `600 unit`
  - 新增 `等级 x 5%` `暴击减免`
- 黑曜石系列武器现已开放至 `Lv.360`，并优化了调配等级的过程。
- 「消息提示设置」：
  - 新增 `钓鱼相关`：关闭后将屏蔽其他玩家钓到高级鱼类的公屏提示，惟「世界般的」鱼不在此列。

---

#### 2026/03/23

<div class="little-tips little-tips-blue">
  <div style="font-size:24px;">📜</div>
  <div>
    <p><strong>BattlePass <span style="font-family: CONSOLA;">S13</span></strong></p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">持续时间: <span style="text-wrap: nowrap;">2026/03/23</span> - <span style="text-wrap: nowrap;">2026/05/17</span><br>
    即刻参与日常、周常，收集 CA 并兑换全新的<span style="text-wrap: nowrap;">限定饰品 Lethe</span> 吧!
    </p>
  </div>
</div>


---

#### 2026/03/20

- 修复了「水晶配件」相关的部分问题，优化了配方描述。
- 调整了鱼价的恢复策略，缓解了极端情况的鱼价持续低迷。

---

#### 2026/03/19

<div class="little-tips">
  <div style="font-size:24px;">📦</div>
  <div>
    <p><strong>绘梦师专用材质包 v1.4.6</strong> @ 2026/03/19</p>
    <p style="color:#aaa; font-size: 13px; line-height: 1.35;">新增「雷属性」「地属性」的项链、戒指贴图。<br>
    你可于交流群或更新通知群内下载最新材质包。
    </p>
  </div>
</div>

- 你现可于「冒险家」处解锁 `天泽港` <=> `元央城` 航线
- 于 `天泽港` `元央城` 新增了 NPC 「冒险家」。
- 于 `天泽港` `边界山洞穴` `边界边界山` 处新增了大量奖励箱。
- 适用于
<span class="item-name-tag" style="color: var(--quality-color-legendary)">LTD</span>
的消息屏蔽选项，现也生效于
<span class="item-name-tag" style="color: var(--quality-color-unique)">Utopia Fragment</span>。<br>
同时，该屏蔽选项现也生效于 `RA`。
- 当攻击伤害低于 `1` 时，将不会再触发 `生命偷取`。避免在过低属性强化时，触发生命偷取致使自身死亡。

---

#### 2026/03/18

- 「雷属性」的标识颜色从 <span style="background:#5555ff; color: white; border-radius: 6px; padding: 2px 4px;text-wrap: nowrap;">亮蓝色</span> 改为 <span style="background:#00aaaa; color: white; border-radius: 6px; padding: 2px 4px;text-wrap: nowrap;">青蓝色</span>
- 修复了部分问题。
- 优化了钓鱼经验相关模块的性能。
- 优化了方块粒子效果相关部分内容。

--- 

#### 2026/03/17

<div class='bluebox'>
<p style="font-size: 20px; font-weight: 800; padding: 10px;">Endless Utopia</p>
<p style="line-height: 1.375; color: #3c547c8f; font-size: 14px;">新活动开放<br>
你可通过击杀怪物、搜掠宝箱以收集 Utopia Fragment<br>
以兑换 <span class="highlight-purple">限定饰品</span> 或 当期 BP Pts
</span>
</p>
</div>

- 优化了实时伤害/恢复显示，现在玩家将不再显示对应效果，怪物也将只在受击时实时显示。
- DP Msg 更新：
  - 支持 `&r`: 换行。
  - 支持 `<hr>`: 分割线，此标签将自带前后换行。
- 「消息提示设置」：
  - 新增 `怪物伤害`：关闭后将屏蔽所有怪物或特殊场景造成的特殊伤害。
  - 新增 `代理指挥卡`：关闭后将屏蔽所有自己或其他玩家使用代理指挥卡时的消息。
- 现在，怪物在出生时将附加 `0.3s` 无敌时间。（03/18 维护后生效，03/17 为 `0.2s`）
- 属性：新增怪物独有属性 `最大受击伤害` 。
- 木桩相关：
  - 天泽港新增「木桩 S0」`Lv.360`。
  - 现在 **E** Series 木桩的血量均已调整至 `1B`。
- 修复了武器的名字中元素标记与实际属性不一致的问题。（03/18 维护后生效）
- 修复「深井水」部分相关问题。
- 「CA Store」中的 `代理指挥卡` 价格调整： 20 → `16`。
- 主菜单：
  - 移除了按钮「提交每日任务」，通常指令已足以满足本需求。
  - 新增了标识「活动日历」，用以提醒玩家正在进行或即将到来的活动。
- 修复了部分数据相关的异常问题。
- 修复了在使用 `代理指挥卡` 采掘「水晶矿洞」时，天降鸿运触发的消息没有被正确屏蔽的问题。


---

#### 2026/03/16

- 材料 QS 新增功能「销毁模式」
  - 在操作栏新增了「销毁模式」开关，位于原「QS 鱼库」的位置。（QS 鱼库现已挪至右边分类栏）
  - 鼠标移动至对应物品上：（必须已开启销毁模式）
    - 按 `丢弃键` （默认：`Q`）： 销毁 **批量** 该物品。（批量数量等同于批量提取数量）
    - 按 `Ctrl + 丢弃键`： 销毁 **全部** 该物品。
  - **注意**：销毁一经执行，不可回溯。
- 天泽港 `行政庭` 现已添置：
  - 悬赏任务台(击杀)
  - 悬赏任务台(材料)
  - BlackFate 打造台
  - 聚魔台
- 将 RA 的非家园状态从中止改回至持续暂停运行。


---

#### 2026/03/15

- **「自然馈赠」现已由 DP 原生实现。**<br>
  <details>
      <summary>点击以查看变更详情</summary>
      <p style="color: #aaa; margin-left: 2px; padding-left: 12px; border-left: 3px solid #ccc;">
      1. 将不再会出现「卡馈赠」「卡移速」等情况。<br>
      2. 应玩家建议，仍然保留了当存在「自然馈赠」时，不会掉落未鉴定及源石碎片的<strong>特性</strong>。<br>
      3. 生效方式变更：<br>
      </p>
      <p style="color: #aaa; margin-left: 2px; padding-left: 24px; border-left: 3px solid #ccc;">
      - 旧效果：材料掉落概率直接在原先基础上增加 n/1000 (Rate)<br>
      - 新效果：材料掉落概率增加原基础的 <span class="highlight-purple">n/200</span> (Percent)<br>
      例：(800 自然馈赠)
      </p>
      <p style="color: #bbc; margin-left: 2px; padding-left: 36px; border-left: 3px solid #ccc;">
      <span style="font-weight: 600; color: #999;">20% 概率的普通材料：</span><br>
      - 原：20% + 800/1000 → 100%<br>
      - 新：20% * (1+800/200) → 100%<br>
      <span style="font-weight: 600; color: #999;">5% 概率的稀有材料：</span><br>
      - 原：5% + 800/1000 → 85%<br>
      - 新：5% * (1+800/200) → 25%<br>
      </p>
      <p style="color: #aaa; margin-left: 2px; padding-left: 12px; border-left: 3px solid #ccc;">
      4. 你现可于 <code>/stats</code> 中查看到当前的<strong>自然馈赠</strong>值及有效增益。
      </p>
    </details>
- 「暗能咒术师 `Essence`」生成时将不再有粒子环绕效果，并即刻完成变异。
- 现在，所有装备都将可以出现「地属性」「雷属性」。
- 「费尔彻里莫」、「人造人 3003」的卷轴现将不再绑定。
- `/portal` `/compass` 现已支持「光晦陆」怪物。
- 天泽港空港已修缮完毕，你现可于天泽港搭乘远渡船。
  - 你现可于「冒险家」处解锁 `天泽港` <=> `晨曦港` 航线

*We are running full speed at it.*

---

#### 2026/03/14

- 「天泽港」`行政庭` 现已投入使用，你可于行政庭中设置回城点。
- 不再区分 `优先重生点` 与 `重生点`。于主城设置的传送点位统称回城点。
- 现在蜘蛛类怪物不会再生成原版骷髅（蜘蛛骑士）。

---

#### 2026/03/13

- 新的怪物「岩脉守尸」、「蔓巢古兽」，位于 `边界山洞穴`。及其对应材料。
- 「悬赏任务」、「每日任务」 版本性更新。
- 提升了边界山区域的 `Elite` 怪物之材料掉落率。
- ResurgenceAHSC 现已支持「荒原驼兽」。
- 当「Valiant」卷轴开启次数超过 10240 时，打造 `救赎者` <2/3> 时将不再播放全服公告。
- 修复了部分情况下被鱼击中后，附加的 DOT 持续时间异常长的问题。

---

#### 2026/03/12

- 「每日任务」完成奖励调整：
  - 未满级玩家可获得额外 `25%` 当前等级经验。
- 降低了通常情况下被鱼甩尾击中的伤害。
- 修复了「快速仓库」异常无冷却的问题。
- **「铃音雪纷」系列装备平衡性调整：**
  - 三系攻击：3 unit → `2` unit
  - 护甲：1.2 unit → `1` unit
  - 最大生命：1.4 unit → `1` unit
  - 全属性强化：300 (Fixed) → `0.5 ~ 0.79` unit | `1.2 unit` (200% RS)
  - 护甲穿透：0.8/0.6 unit → `0.5` unit
  - 魔法穿透：无调整
  - 四项基础数值：1 unit → `0.8` unit
  - 品质/品级：传奇 [传承级] (3.92) → 神话 [空灵级] (`3.6`)
  
  <p style="color: #aaa; margin-left: 8px; padding-left: 12px; border-left: 3px solid #ccc;">
  作为一件可累计打造的三系装备，它自身的基础面板已提供了等同于其他单系顶级系列装备（如 Messiah/Merlin/Artmis）的基准属性。<br>
  这显然是不甚合理的，也因它的存在对其他装备体系造成了极大的冲击。因此做出了较大的调整。<br>
  同时，将原先固定 300 的全属性强化数值更改为<span class="highlight-purple">随等级变动</span>的数值。也能在一定程度上补回缺少的属性。并<span class="highlight-purple">降低对期盼条目的高依赖</span>。<br>
  在调整后，仅达到 50% 祈愿加成即仍可超过其他顶级系列装备之强度，因此仍能保持较大的领先地位。<br>
  此调整只对今日后生成的装备有效，旧装备不会发生变动。
  </p>


---

#### 2026/03/11

- 提高了「聚魔」时，出现署名武器的概率，并增加了保底。现在每 10 次出现 Tier VIII 武器，至少会出现一次署名武器。
- 调整了所有鉴定装备的能量值，以符合难度及Pe 获取需求。
- 大幅提升了家园收菜的 Pe 获取。同时，现在在收到「钻石」作物时，也将不再获得实体，而转为 20 unit Pe。
- `天泽港 (8c)` 现已投入使用。


---

#### 2026/03/10

<div class='yellowbox'>较大底层改动<br>
<span style="font-weight: 400; font-size: 13px; color: #d8bfa7;">如遇重大问题，将回滚至上次完全备份时间</span> <span style="font-weight: 600; font-size: 13px; color: #d8bfa7;">2026/03/11 04:00</span>
</div>

- ~重构了装备属性生成机制，理论上现在所有装备的属性生成都是几近不可察的。~ (由于能耗过高已回调)
- 当查询怪物属性时，会调用怪物属性模板，并显示基于自身穿透数值的目标抗性。
- 修复了多个 Bug。
- 优化了多个内容。
- 多个不便公开但可使我们变得更好的测试功能、改动。


---

#### 2026/03/09

- 私聊系统现已由 DP 原生提供。
  - 更优雅美观的排版，且彩色字体现亦已受支持。
  - 收到私聊还将有声音提醒。
  - 你可通过 `/pmlog` 查询今日的私聊聊天记录
- 修复了在尝试使用「代理指挥卡」进行代理指挥所有战斗类副本时，在代理指挥卡消耗至数量不足时仍会尝试进入后续副本的问题。
- 修复了副本「时间回廊」在尝试通过 AP 通道进行挑战时，如 AP 不足仍会进入 CD 的问题。
- 指令补全版本性更新。

---

#### 2026/03/08

- 你现已可打造「粒子束发生器 Mark II Final」

---

#### 2026/03/07

- 你现已可打造「粒子束发生器 Mark II」分支 `A` / `B`。
- 修复了部分 Bug

---

#### 2026/03/06

- **「空寂山谷」平衡性调整**：
  - 累加枯萎概率：
    - `30s` 后，每额外 `1s` 增加 `2%` → `1.5%`
  - 枯萎伤害：
    - 定时伤害：`0.75% * 层数 + 3665` → `0.6% * 层数 + 3665` （最高生效层数: `无上限`）
    - 怪物伤害：`0.75% + 3665` → `1% + 3665` （最高生效层数: `40`）
  - 最小移动间隔：`8` → `6`
  - 怪物刷新半径：`5` → `4`
  - 怪物生成几率：
    <div class="table-container">
    <table style="border-collapse: collapse; width: 358px; text-align: center; padding: 1px; border-image: initial; vertical-align: middle; white-space: nowrap; margin: 4px; padding: 8px 12px 12px; border-radius: 16px; border: 1px solid #ccc; font-family: SF Pro, PingFang SC,Hiragino Sans GB,Microsoft YaHei" cellspacing="0" cellpadding="0"><colgroup><col style="width: 80px;" /> <col style="width: 80px;" /> <col style="width: 12px;" /> <col style="width: 80px;" /> <col style="width: 80px;" /> </colgroup>
    <tbody>
    <tr style="height: 30px; font-size: 18px; font-family: TimesNewRoman; border-top: none;">
    <td style="width: 108px; border: none;" colspan="2">旧</td>
    <td style="width: 12px; border: none; padding: 0;" rowspan="10"></td>
    <td style="width: 108px; border: none;" colspan="2">新</td>
    </tr>
    <tr style="height: 25px; background-color: #fafafa;">
    <td>个数</td>
    <td>几率</td>
    <td>个数</td>
    <td>几率</td>
    </tr>
    <tr style="height: 22px;">
    <td>2</td>
    <td>33.3%</td>
    <td>2</td>
    <td>16.7%</td>
    </tr>
    <tr style="height: 22px; background-color: white;">
    <td>3</td>
    <td>33.3%</td>
    <td>3</td>
    <td>33.3%</td>
    </tr>
    <tr style="height: 22px;">
    <td>4</td>
    <td>33.3%</td>
    <td>4</td>
    <td>33.3%</td>
    </tr>
    <tr style="height: 22px; background-color: white;">
    <td>5</td>
    <td>0%</td>
    <td>5</td>
    <td>16.7%</td>
    </tr>
    </tbody>
    </table>
    </div>
  - 露水效果：
    - **天清露**：`-25` 枯萎层数 → `-30` 枯萎层数
    - **朝阳露水**：`-4` 枯萎层数 → `-5` 枯萎层数
  - 经过这些改动，相信在吸血调整后，该副本仍可以保持此前难度，并提升战斗效率。
- 「空寂山谷」挑战称号 —— 「<span style="font-weight: 600; color: #FFAA00; font-shadow: 1px 1px 1px rgba(0,0,0,0.25);">荒芜行者</span>」
  - 当挑战结束后，会根据你存活的时间和枯萎层数，获得对应的称号。
  <div class="table-container">
  <table style="border-collapse: collapse; width: 342px; text-align: center; padding: 1px; border-image: initial; vertical-align: middle; white-space: nowrap; margin: 4px; padding: 8px 12px 12px; border-radius: 16px; border: 1px solid #ccc; font-family: SF Pro, PingFang SC,Hiragino Sans GB,Microsoft YaHei" cellspacing="0" cellpadding="0"><colgroup><col style="width: 80px;" /> <col style="width: 80px;" /> <col style="width: 80px;" /></colgroup>
    <tbody>
    <tr style="height: 30px; font-size: 16px; font-family: TimesNewRoman; border-top: none;">
    <td style="width: 108px; border: none;">等级</td>
    <td style="width: 108px; border: none;">枯萎层数</td>
    <td style="width: 108px; border: none;">存活时间</td>
    </tr>
    <tr style="height: 22px; background-color: white;">
    <td>I</td>
    <td>75</td>
    <td>75</td>
    </tr>
    <tr style="height: 22px;">
    <td>II</td>
    <td>100</td>
    <td>80</td>
    </tr>
    <tr style="height: 22px; background-color: white;">
    <td>III</td>
    <td>120</td>
    <td>90</td>
    </tr>
    <tr style="height: 22px;">
    <td>IV</td>
    <td>140</td>
    <td>100</td>
    </tr>
    <tr style="height: 22px; background-color: white;">
    <td>V</td>
    <td>160</td>
    <td>100</td>
    </tr>
    </tbody>
    </table>
  </div>
- 移除了丘山城铁匠铺二楼的打造台。
  - 新增神话级「绿魔弓」「王剑」的打造图纸。
  - 材料合成挪至领主地图门口的兑换NPC。
- 「裁决圣剑」图纸取消了多次使用的设置。
- 新增了若干木桩。
- 更完美地修复了「卡法杖」的问题。
- 修复了通过「代理指挥卡」采掘「晨曦矿洞HM」时会无视等级/挖矿等级影响的问题。

---

#### 2026/03/05

- 制式符文相关：
  - 修复了在「制式符文」自动随等级提升后附属符文会被移除的问题。
  - 现在「制式符文」自动随等级提升后仍将保持在原位。


---

#### 2026/03/04

- 将原先分离的属性「灵魂攻击」、「全系伤害加成」也迁移至核心属性系统中。
  - 特别地：如你的饰品词条为「**灵魂伤害**」，你需要通过 `/refresh sd` 打开菜单并点击你的饰品以刷新至新的词条。
    
    <p style="color: #aaa; margin-left: 2px; padding-left: 12px; border-left: 3px solid #ccc;">
    在 03/05 04:25 重启后「灵魂伤害」词条将不再生效。
    </p>

---

#### 2026/03/03

<div class='bluebox'>重大变更：属性系统</div>

- **重制了属性插件：**
  - 新的元素属性：「<span style="color: #00aa00">地属性</span>」「<span style="color: #5555ff">雷属性</span>」
  - 完全重构了法球的生成逻辑：
    - 修复了法球初始生成位置过前的问题。（此前高半径法球附带的近距离伤害也已移除）
    - 修复了因多次切分导致法球飞行距离极度不准确的问题。
    - 调整了命中判定，现在小体型怪物也将获得与大体型怪物相同的碰撞箱。
  - <details>
      <summary>大幅优化了性能，减少了不必要的损耗。 <span style="color: #aaa">(点击以查看详情)</span></summary>
      <p style="color: #aaa; margin-left: 2px; padding-left: 12px; border-left: 3px solid #ccc;">
      1. 移除了法球原逻辑中的 Loops & Step 二次切分，避免了多次取整带来的极大误差。<br>
      2. 将法球碰撞逻辑由精细切分的 World#getNearByEntities() 变更为通过 Intersects Segment AABB 异步预计算单块 Step 中的所有可能生物。<br>
      3. 分离了法球显示与实际命中判断，通过变量复用及基于 (1) 的逻辑，大幅减轻了性能消耗。<br>
      4. 优化了伤害判断逻辑和顺序，更早地返回非计划内结果。<br>
      5. 优化了异步加载属性的逻辑，使得属性刷新更轻量。<br>
      6. 加深了部分逻辑的缓存应用。<br>
      7. 将多个不必要的实时获取变量更改为静态变量。<br>
      得益于上述及更多未详细介绍的诸多改进，多人同时刷怪造成的属性系统方面之性能开销降低了数百倍。使得我们的服务器有更广阔的空间应对更高的计算压力。
      </p>
    </details>
  - 移除了无意义的 `减伤` `魔法抗性` 展示，它们是实时按对抗属性计算的，因此不再显示一方数值为 0 时的百分比。
  - 现在 `/za info` 将可以正常通过 ID 查看属性，同时也可以查看前方更远距离（5格）的生物之属性。
  - 现在 `弓箭` `法杖` 将不再支持通过副手使用。当使用时，亦无法正常进行交互。
  - 现在 `生命偷取` 的最短生效间隔为 `4s`；最大作用效果为 `50%` 血量上限。同时，也将会有效果提示。
  - 优化了特殊效果的显示，现在不再显示对某目标暴击/闪避，而是变更为一个简短的提示：
    - **暴击**：对目标攻击，自身触发暴击。
    - **受到暴击**：被目标攻击，对方触发暴击。
    - **闪避**：被目标攻击，自身触发闪避。
    - **偏离**：对目标攻击，对方触发闪避。
  - 修复了多个 Bug

    *部分修改内容尚未完善，将于 03/04 04:25 重启时生效。*

- 因雷属性的正式推出，「雷鸣游龙」作为试验性雷属性武器，现已**移除**。你将无法再通过旧有途径打造，但它将会在未来以新的属性模板回归。
- 尝试放宽了视距限制。

---

#### 2026/03/02

- 你现可通过 `/compass ID` 指令使用光柱指引目标方向
  - 通过 `/compass remove` 移除光柱
  - ID为地区缩写ID / 特殊材料 / 怪物名称：
    - `5b` `2c` `d24` `h60`
    - `深井水` `幽昙`
    - `灵山鸡` `孢斗牛`
  - 要使用此功能，你必须安装 `DPBeacon` Mod 以支持光柱在客户端显示。
  - *在较早前的一次更新中，家园送信亦已支持通过本Mod进行光柱指引*


---

## 2026 Feb.

---

#### 2026/02/26

- 开放了更多的仓库 Slots 解锁，详见 [仓库](pages/storage?id=仓库)
- 你现可通过 `/stats` 查看个人属性。
- 通过 `界域引继者` 前往「边界边界山」现也将受技能CD等级影响。

---

#### 2026/02/25

- 调整了「终境彼岸」的技能，具体为斩击对同目标生效相关。详见 [终境彼岸](pages/supplybox?id=终境彼岸)

---

#### 2026/02/24

- 为 RA 增加了 INFO 显示。

---

#### 2026/02/23

- 「终境彼岸」相关更新：
  - 基准数值调整：
    - 暗属性强化：3200 ~ 6400 → `8000` ~ `13500`
    - 暗属性抗性：2400 ~ 3600 → `6000` ~ `9000`
  - 技能更新：
    - 重做了技能，新的技能效果为对前方 `9` 格范围内的所有生物造成一次近战伤害，并释放时增加大额暗属性强化。（基于当前属性）
    - 在释放结束后，将扣除双倍增益的暗属性强化，持续 10s。
  - 详见 [终境彼岸](pages/supplybox?id=终境彼岸)


---

#### 2026/02/20

- 修复了 Valiant QS 在取出存在大宗货物(`救赎者`、`命运核心`、`rn0pEs`) 时，即使背包中没有足够的空位，也将尝试取出大量货物的情况。<br>现在将只取出背包可容许的数量。
- 当通过法杖击杀怪物（无论远近）时，如果你的 `法球伤害半径`(下称**伤害距离**) 高于 `1.5`：
  - 将对以前方 **伤害距离** 为中心，半径为 (**伤害距离** + `0.25`) 范围内的怪物造成一次魔法攻击。
  - 通过该方法触发的魔法攻击之冷却为 `1s`。
  - **已移除于 2026/03/03**
- *亚尔夫海姆森林及更新区域* 的 `所有材料` 掉落均已支持 `QS`

---

#### 2026/02/19

- 高度客制化制式符文现已可供购买
  - 制式符文现分为 `核心符文` `附属符文`，两类符文均可独立购买、使用。
  - 当你为 `核心符文` 购置「附属槽位」时，可将已拥有的 `附属符文` 镶嵌于其上，节约符文位。
  - 详情请参阅 [制式符文](pages/regularrune)

---

#### 2026/02/18

- 修复了快速切换主手武器时会「卡法杖」的问题
- 优化了「分解台」

---

#### 2026/02/16

- 将「空寂山谷」的怪物刷新范围由 `5` 调整至 `3`


---

#### 2026/02/15

- 熔炼「黑曜石」现已支持 QS
- 制作「灵魂香水」现已支持 QS 及 「多次烹饪」
- 你现已可挑战全新的每日副本「空寂山谷」`d160`

---

#### 2026/02/14

- 2026 春节活动登场
- 「<span style="font-weight: 600; color: transparent; background: linear-gradient(135deg, oklch(0.7353 0.1529 236.12), oklch(0.7353 0.1653 306), oklch(0.6441 0.1949 0)) text;">运命 · 灵与安魂曲</span>」升阶及武器技能调整：
  - **「命运与灵魂融合度」**
    - 在使用「平息灵魂的摇篮曲」时，也将会有概率使用背包中的 `精粹灵魂宝石` 以较大程度地提升「命运与灵魂融合度」
    - 略微提升了 `灵魂宝石` 所能提升的「命运与灵魂融合度」
    - 降低了使用「平息灵魂的摇篮曲」所能提升的「命运与灵魂融合度」
    - 大幅提高了在使用技能时触发 `宝石共鸣` 的概率
  - **技能**
    - `Tier 5` 技能提供的魔法穿透提升至更高水平：`327680` → `623937`
    - 技能所可提供的魔法攻击不再无上限，而将受到武器及技能等级限制：
      <div class="table-container">
      <table style="width: 680pt; margin: 0; border: 1px solid #ccc; " cellspacing="0" cellpadding="0"><colgroup><col style="width: 54.00pt;" /> <col style="width: 99.75pt;" span="3" /></colgroup>
      <tbody>
      <tr style="height: 20.00pt; border-top: none;">
      <td style="width: 60pt; border: none; border-right: 1px solid #ccc; text-align: center; color: #000000; font-size: 15pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" rowspan="3">等阶</td>
      <td style="width: 200pt; border: none; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" colspan="4">技能</td>
      <td style="width: 200pt; border: none; border-left: 1px solid #ccc; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" colspan="3">武器属性</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="width: 200pt; border: none; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" colspan="2">魔法攻击上限</td>
      <td style="width: 100pt; border: none; border-left: 1px solid #ccc; border-right: 1px solid #ccc; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" rowspan="2">冰属性强化</td>
      <td style="width: 100pt; border: none; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" rowspan="2">魔法穿透</td>
      <td style="width: 100pt; border: none; border-left: 1px solid #ccc; border-right: 1px solid #ccc; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" rowspan="2">最大魔法攻击</td>
      <td style="width: 100pt; border: none; border-right: 1px solid #ccc; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; vertical-align: middle; white-space: nowrap;" rowspan="2">魔法穿透</td>
      <td style="width: 100pt; text-align: center; color: #000000; font-size: 13pt; font-weight: 600; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;" rowspan="2">冰属性强化</td>
      </tr>

      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 10pt; font-weight: 500; text-shadow: 1px 1px 1px rgba(0,0,0,0.25); font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">牵引灵魂的木偶戏</td>
      <td style="text-align: center; color: #000000; font-size: 10pt; font-weight: 500; text-shadow: 1px 1px 1px rgba(0,0,0,0.25); font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">平息灵魂的摇篮曲</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-right: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">I</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">331440</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">779360</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">6000</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">0</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-left: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">90312</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">130497</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">3600</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-right: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">II</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">662880</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">1558720</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">7200</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">0</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-left: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">112890</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">195746</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">4000</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-right: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">III</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">1325760</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">3117440</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">8400</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">147456</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-left: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">135468</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">260994</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">4500</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-right: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">IV</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">2651520</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">6234880</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">9600</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">196608</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-left: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">158046</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">326243</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">5000</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-right: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">V</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">3977280</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">12365600</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">12000</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">623937</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-left: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">592672</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">1015725</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">6000</td>
      </tr>
      <tr style="height: 20.00pt;">
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-right: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">VI</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">5303040</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">24034800</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">15000</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">1210439</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; border-left: 1px solid #ccc; vertical-align: middle; white-space: nowrap;">1185345</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">2512071</td>
      <td style="text-align: center; color: #000000; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;">7500</td>
      </tr>
      <tr style="border: none; border-top: 1px solid #ccc;">
      <td style="text-align: center; background: white; color: #ccc; font-size: 12pt; font-weight: 400; font-style: normal; border: none; vertical-align: middle; white-space: nowrap;" colspan="8">(图1)</td>
      </tr>
      </tbody>
      </table>
      </div>
    - 技能无需通过升阶流程，但 Tier IV 以上武器必须通过升阶流程更新属性。
  - **深层灵魂峡谷** 变更：
    - 修改了「深层灵魂使者 `Final`」的攻击技能，由固定 `49152` 伤害变更至 *基于玩家命运与灵魂融合度的动态伤害*。
    - 新增了「深层灵魂使者 `Final`」`Lv.160` `Lv.200` `Lv.240` 变体：
      - `Lv.160` `Lv.200` 为常规属性迭代，对应命运与灵魂融合度 `Tier IV` `Tier V`
      - 在命运与灵魂融合度升阶至 `Tier IV` 后，再次挑战将能召出 `Lv.160` 之变体；
      - 在命运与灵魂融合度升阶至 `Tier V` 后，再次挑战将能召出 `Lv.200` 之变体；
      - 在命运与灵魂融合度升阶至 `Tier VI` 后，再次挑战将能召出 `Lv.240` 之变体，固定 20 血量，每次受击至多扣减 1 血量。
      - 在击杀 `Lv.160` 后，如背包中存在 **32x** `精粹灵魂宝石` ，将有较高概率触发命运洗礼，将 `Tier IV`(或以下) 的「运命 · 灵与安魂曲」升阶至 `Tier V`
        - 即使未满足升阶条件，在触发后也将刷新一次属性。（如打造时非 `Tier IV` 可通过此途径刷新）<br>
        <span style="padding: 0; border-left: 4px solid #aaa; color: #999; padding-left: 10px;">实际上，升阶可以跨等阶进行，只要满足对应等阶升级需求（融合度达标）即可尝试直接升阶至对应等级。</span>
      - 在击杀 `Lv.200` 后，如背包中存在 **64x** `精粹灵魂宝石` ，将有概率触发命运洗礼，将 `Tier V`(或以下) 的「运命 · 灵与安魂曲」升阶至 `Tier VI`<br>
        <span style="padding: 0; border-left: 4px solid #aaa; color: #999; padding-left: 10px;">「运命 · 灵与安魂曲」`Tier V` `Tier VI` 等级为 `Lv.160` `Lv.200`，属性详见上方附表</span>

---

#### 2026/02/13

- 「物品大全」及「QS 存储」的物品可视化现已支持按分类查询：
  - `食物及植物相关`
  - `矿物相关`
- 现在「王老吉」将不会响应所有前缀带有 `(广告)` （英文括号）的话。

---

#### 2026/02/12

- 调整了 `AccountValue` 的计算方式：
  - 新增了部分内容，使其更合理
  - 降低了部分长流程武器的评分
  - 完善、压缩了部分储值相关的影响
  - 对悬赏任务开放了更高的上限，同时调整了提升曲线
  - 调整了部分增值服务的影响
    - 月卡：
      - 提升了 `Metaphysician` `Spiritualist` 的基准分数
      - 现将受到剩余时长的影响
    - 通行证现已参与评价
    - 不损的代理指挥卡现已参与评价
  - 你现可通过 `/status av` 以实时查询并更新个人账号价值，每次查询将需要 `32768x` 源石，仅支持QS。（你仍可通过SC查询）
- 优化了「灵境」的区域描述，并将推荐等级更改至 `Lv.200`
- 你现已可于「制书台」制作 `时璞残书` `灵境残书`

---

#### 2026/02/11

- 新增了大量 `稀有植株`（三格高花丛），现在地图上散落超过 `100` 株可供采集的稀有植株，且种类大致均衡。<br>
  特殊地，部分地区将有对应植株的更多分布：
  |植株类型|多产地|
  |:---:|:---:|
  |向日葵|德墨忒尔原野
  |丁香|晨曦港与天泽教堂附近
  |玫瑰丛|亚尔夫海姆森林
  |牡丹|水仙湖畔
- 研磨机：
  - 你现在可以将 `稀有植株` 研磨为 `生灵草药`
  - 你现在可以大量研磨 `野小麦`
- 修复了「胡萝卜明目汤」会双倍消耗部分材料的问题
- 你现可在「矿工酒馆」中找寻「冶炼大师」提升你的 `黑曜石熔炉` 等阶
- 优化了属性查看功能的排版
- 优化了部分函数性能
- 「乾坤鸡」平衡性调整
  - 血量 `4` → `6`
  - 攻击技能 `-40%/3s` → `-33%/3s`
  - 移除了出生后立即发动一次攻击技能的特性

---

#### 2026/02/10

- 「乾坤鸡」平衡性调整
  - 血量 `5` → `4`
  - 攻击技能 `-67%/2.5s` → `-40%/3s`
- 移除主菜单的「属性」栏，实在意义不大
- 新增「追赶商店」，取代原先「属性」的位置。
  - 通过完成日常、周常，你可以免费领取到 `逐梦者补给箱` ，通过补给箱可以获取强度适中的过渡期装备。（略高于 BF）
  - 逐梦者装备之等级最高只能达到当前版本等级上限的 `80%`。例：当前满级 `Lv.360`，只能获得 `Lv.288` 的装备。
  - 后续也将推出各类过渡期所需的物资。
  - 逐梦者装备相关：<br>
    |装备部件|属性偏好|
    |:---:|:---:|
    |头盔|魔法攻击
    |护甲|高防御、高血量、属性抗性
    |护腿|箭矢攻击
    |靴子|攻击、移速、略高的属性强化
  - 补给箱相关：
    |补给箱等级|产出|
    |:---:|:---:|
    |Tier 1|10%神话<br>90%传奇
    |Tier 2|神话


---

#### 2026/02/09

- 「代理指挥卡」现已支持一键代理所有 `战斗类副本`

---

#### 2026/02/07

- 修复了部分烹饪配方在完成后将给BP日常计数两次的异常问题。
- 移除了「自动烹饪」功能，更改为「多次烹饪」。将通过一次制作需求多份材料，并在完成时获取多次成品。
- 「乾坤鸡」的血量更改为 `5` 。同时，乾坤鸡现在每次受击只能受到 `1` 点伤害。
- 现已可于主世界中采摘稀有植株：（仅有 `3格` 高的植株为可供采摘的作物）
  - 向日葵
  - 丁香
  - 玫瑰丛
  - 牡丹
  


---

#### 2026/02/06

- 解决了「界域引继者」技能在怪物数量极多的情况下部分无法造成伤害的问题。

---

#### 2026/02/04

- 现在在水中丢弃物品不会立即进入海洋垃圾库，而是在消失后进入。

---

## 2026 Jan.

---

#### 2026/01/26

- 边界山更新怪物：
  - 「荒原驼兽」`Lv.261`，掉落材料 `浊化兽皮`。
  - 「边界祭核」`Essence` `Lv.275`，掉落材料 `边界核心`。
    - 每 `2s` 对 `r15` 内的玩家造成一次暗属性法术攻击，Base `687623` | 暗属性强化 `54000`
  - 修复了「水晶熔炉」中简单配方的判定异常。

---

#### 2026/01/08

- 现在，鞘翅除了在飞行结束时有耐久过半提示，在飞行过程中，如耐久已低于 `20%`，也将会定时发出提示。<br>如为 `Noctambulist` 或以上用户，亦将在耐久低于 `95%` 时进行自动修复。

---

#### 2026/01/04

- 修复了部分情况下 LegendaryChest 的后续判定失效的问题。


---

# 2025

---

## 2025 Dec.

---

#### 2025/12/29

- 修复了在飞行等级 `Lv.150` ~ `Lv.299` 时飞行速度上限异常的问题。


---

#### 2025/12/28

- 你现可使用「自动烹饪」功能烹饪指定次数的配方。当不满足条件时自动烹饪将会提前结束。你亦可以在等待界面切换最大次数或关闭。


---

#### 2025/12/27

- 你现可在烹饪「面包」、「胡萝卜明目汤」时自动使用深井水。


---

#### 2025/12/26

- 现在鞘翅的调速将从 `1V/Step` 变更为随当前速度与上限/下限差值变大而变大：
  - 升速：每次调速提升差值的 `20%`
  - 降速：每次调速降低差值的 `30%`，且调速冷却为 `0.5s`。
- 你现可代理指挥「灼热矿洞」
  - 需要注意的是，代理指挥只会尝试保守采掘，即只采掘你火毒抗性满足的深度。
  - 因部分限制，你需要额外 20% 的火毒抗性才能达到手动采掘的抗性。
  - 当你的火毒抗性为满时，因刷新速度，有约 40% 的矿会回落至 Lv.7。


---

#### 2025/12/15

- 圣诞活动相关更新
  - 常规的活动开启，本次活动持续时间为：2025/12/15 ~ 2026/01/07
  - 复刻了 2021 年的击杀称号活动
- 现在击杀「暗能咒术师 Elite」也将有概率获得暗能源晶，同时上调了 「暗能咒术师 Essence」的相关材料掉落几率。
- 等级上限现已开放至 Lv.360
  - 与之同步的是，晨曦港起源塔现已可以凝聚 Lv.345 之装备。
- 在各个场景新增了部分建筑。
- 一些旁枝末节的性能优化

**圣诞击杀活动相关**

|击杀数需求|称号|颜色|
|---|:---:|:---:|
|12800|平安夜凶手|粉紫色
|51200|来堆雪人吧|黄色
|102400|来打雪仗吧|黄色
|204800|血腥圣诞|紫色
|409600|Avenger Jesus|红紫渐变

*通过代理指挥进行的击杀将不计入击杀数。惟 Resurgence AHSC 将以 1/4 计入。*

---

#### 2025/12/11

- 修复了每日钓鱼记录失效的问题

---

## 2025 Nov.

---

#### 2025/11/27

- 略微优化了「运命·灵与安魂曲」制作流程的部分；现在在你达成尝试条件前，或已制作后，将不会再看见深层灵魂峡谷的特殊通道。

---

## 2025 Oct.

---

#### 2025/10/24

- 仓库新增了Kc分支的拓展方式

---

#### 2025/10/11

- 修复了「桂序」称号牌无法使用的问题


---

#### 2025/10/01

- 修复了烹饪配方「面包」「胡萝卜明目汤」「烤土豆」无法使用QS中材料的问题。
  - 现在「面包」的产出会略微受到烹饪等级的影响。

---

## 2025 Sep.

---


#### 2025/09/28

- **家园作物更新：**
  - 为了提高作物生长相关的性能表现和可控性，自制了作物相关系统，不再依赖Vanilla。
  - 现在家园随机刻将为 0。
  - 现在甘蔗可以长到最高 5 格。
  - 随机事件「丰收时节」（家园作物生长速度大幅提升）现已回归。

---

#### 2025/09/27

- 【桂序活动复刻】
  你现在可以通过各类活动收集「桂序残片」：
  - 完成 每日任务 或 每日活跃进度 Tier 4 都将获得 1~8x 桂序残片
  - 召唤所有需要 PS 的 Boss 及 Valiant FD 都将获得 1x 桂序残片
  - 击杀Boss的公共奖励有 10% 概率获得 1x 桂序残片
  - 开启奖励箱 或 采集野外作物 有微小的概率获得 1x 桂序残片
  - 直接使用 dPe 购买
  *使用「桂序残片」可以制作「桂序装备」！*
  *桂序装备各部件各有特色，比如护甲会提供高额属性抗性，鞋子会提供60~80%移速。*
  *与往年不同的是，现在你如果想要回收神话桂序部件，不再一键回收背包内所有装备，而只回收你点击的指定装备。*

- 修复了在步骘雕出售鱼类时，如果自身已解锁 QS 鱼库，但无对应鱼类，将会造成判断错误的问题。

---

#### 2025/09/26

- 现在，部分原先不可堆叠的材料已可以堆叠。参考：
  - 水瓶：深井水
  - 汤：灵性鱼汤、胡萝卜明目汤
- 家园作物相关：
  - 当收集到普通作物和黄金作物时，不再获得对应物品，而是直接获得 0.1 / 2 unit Pe
  - 大幅提高了连锁收集的运作效率

---

#### 2025/09/25

- 为保证各活动终极饰品强度之平衡，10月大活动不再复刻更新「流光华年」，而替换为更强的标准模板「桂序泫露」（2024为LTE3000模板，比标准略高）。至此，所有大活动的终极饰品均已统一属性容量。


---

#### 2025/09/17

- 现在，如果你拥有 Premium Pass 或 Luxury Pass，在完成每日BP进度时，将自动领取奖励（较早前更新）
- 修复了 CA Store 在部分情况下会兑换错误的物品的问题。

---

#### 2025/09/10

- 聚魔更新：
  原先 Tier 5 聚魔中 0.1% 的 "???" 区域正式命名为「越限聚魔」。
  - 几率由 0.1% 提升至 1%。
  - 在装备中移除了「圣者」系列，现在将只出现新版的「Messiah」/「Artemis」/「Merlin」或「Uranus」，其中神圣装备将至高随机至 Tier 3；而天之子则至高为 Tier 2，且几率较低
  - 武器不再与 Tier 7 同模板惟品级随机上限略高。而是新增了属性容量更高（尤其元素属性词条）、最大随机词条额外多两条的新 Tier 8 模板。
  - 现在在越限聚魔中，将有概率出现装备名字含自身ID的武器。通常为“xxx的越限（武器类型）”。

---

#### 2025/09/09

- QS 界面现已更新全部存入功能。

---

#### 2025/09/08

- 新的HM矿洞「灼热矿洞」现已开放探索。火石产量非常高。<br>
  ![h275.jpg](https://s2.loli.net/2025/12/15/2qeEtNPYCyoVAHi.png)
  - 深度：灼热矿洞是一个较深的洞穴，越往深走，单个火石矿的期望收益越高。详见图表。
  - 刷新：矿物不再即刻刷新，而是随深度变化，每深 1 格，刷新时间将增加 0.05s。
  - 火毒：
    - 在进入时将快照自身属性，以 100% 火属性抗性 + 50% 冰属性强化 记作火毒抗性。
    - 每深入 1 格，火石矿都将额外增加 1596 毒性。在挖掘时，如自身抗性低于毒性，将有 (毒性-抗性)/毒性 的概率造成一次火毒伤害。<br>造成火毒伤害为 $61755 * (1+\frac{(毒性-抗性)}{1000})$。并减少 $(毒性-抗性)^{0.75}$ 的矿洞剩余时间（ms）。
    - 当死亡时，将减少 10s 矿洞剩余时间。
  - 你现已可通过 /portal h275 前往灼热矿洞
- 现在「晨曦矿洞」、「灼热矿洞」采掘时产出的所有矿物都已接入统一物品系统。如QS空间充足，将自动存入QS中。
- 修复了水晶熔炉计算器（dp4.us:20015）的降温率函数错误导致与游戏内水晶熔炉产生偏差的问题。


---

#### 2025/09/07

- 你现已可以制作「谐振水晶部件（黄/绿）」
- 你现已可以制作「绝艺的谐振水晶镐」

---

#### 2025/09/06

- 现在「复生：归于终焉的虚无」武器或其技能所发射的追踪射线将不再穿透方块。且射线发射位置从脚底变更为头顶。


---

#### 2025/09/04

- 优化了材料库（dpitem）相关内容，提升了缓存命中率。
- 现在QS已支持大部分制作食物。
- 优化了制作食物的流程，现在大部分制作食物均已支持直接使用QS材料制作，并在完成时直接存入QS中。

---

#### 2025/09/03

- 现在你可以在「步骘雕」处出售各类灵性的鱼。
  - 每日不同的鱼类会有不同的价格。
  - 一日中有概率会刷新收购的鱼的种类，且今日这类鱼如果已收购的数量比较多，将会降低此类鱼的收购价格。
  - 「步骘雕」有微小概率会收购「世界般的鱼」，将必定使用特殊的材料并辅以部分代币收购。且收购「神话的」的鱼时也将有概率使用特殊材料收购。
  - 不同的鱼类会有不同的特殊材料池，特殊材料将用于后续与之对应的世界级鱼竿制造。
  
  *「步骘雕」支持QS鱼库直接出售，无需刻意取出。*

---

## 2025 Aug.

---

#### 2025/08/31

- 水晶熔炉中的材料产出现已支持直接存入材料QS中。
- 将水晶原矿配方的熔炼处理机制从部分期望修改为全模拟。通常情况应无可感变化，惟允许极端情况出现。


---

#### 2025/08/30

- 修复了「灵性鱼库」中，当某类鱼的数量超过 127 时，无法正常显示的问题。


---

#### 2025/08/27

- 把王老吉的人格更改回“王老吉”，同时加入了记忆功能。变得更智能、更像人了。现在他能记住更多的事情。你也可以尝试教他一些常识。


---

#### 2025/08/22

- 修复了体力储罐使用异常的问题


---

#### 2025/08/21

- 修复了钓到「特殊的灵性鱼王」时，会出现非灵性的情况
- 修复了「特殊的」鱼类统计异常的问题

---

#### 2025/08/16

- 「代理指挥卡」更新
  - 你现在可以通过 「SHIFT+右键」打开AHSC界面，并自行选择对应怪物。如为一次性代理指挥卡，将在开始执行后扣除。
  - 此后将不再接受任何私下WE AHSC请求。


---

#### 2025/08/11

- 晨曦港起源塔现已可以购置至高 Lv.325 的 BlackFate 系列装备。
- 家园箱子新增了钥匙保护
- 聊天掷骰子功能恢复了 *(比如: 1d20)*

---

#### 2025/08/10

- 钓鱼相关：
  - 修复了钓到了非QS下灵性的鱼名字异常的问题。
  - 修复了特殊的鱼判定异常的问题。
- 修复了 Luxury Pass 在制作时无法正确跳过制作过程的问题。


---

#### 2025/08/08

- 现在可以直接于代理指挥界面选择「喇咓岛」。<br>
   *尽管你无需亲身搭乘远洋渡轮，但仍将收同等费用，因为你的代理需要。*
- 修复了部分Bug
- 「神罚参天境」的限制区域有所放宽，现在在水面以上都不会被传送了。
  - 尽管如此，但「神罚参天鱼」的可用范围只有主岛附近，敬请留意

---

#### 2025/08/07

- 现在「海洋垃圾库」中累计的物品越多，越容易被钓到（仅相对素材而言，而非全局概率）。当满时，垃圾将必定从垃圾库中钓到。
- 当钓到高价值物品时将有全服提示。
- 优化了 RandomQuestion 的奖励下发逻辑、排版。

---

#### 2025/08/06

- 使用注重兼容性的方法重写了钓鱼事件的成品处理。
    - 修改了数据传递/缓存等方面，大幅优化了性能。
    - 优化了自动出售的性能，提示。现在仅支持设置为保留 (史诗、传奇、神话、世界)或以上，不再支持低品质。
    - 因钓鱼相关的互操作较多，且遍布多个系统，暂且不做完全性重构，但在未来仍有可能继续进行全流程重构。
- 对灵性鱼库略作优化，你现在可以存入自己持有的灵性鱼类了。同时，你可以在 QS 材料界面进入鱼库。
- 现在钓到的鱼王将必定是灵性。钓到灵性的鱼公告中将不再展示长度。
- 现在大海垃圾库中的高价值物品将被持续保留，直到被钓走。
- 新增鱼竿附魔「轻身」、「海之眷顾」
|附魔|效果|
|:--:|--|
|轻身|降低被鱼砸晕的概率<br>晴天: 10% / lvl<br>雨天: 7.5% / lvl|
|海之眷顾|提高钓到垃圾的概率<br> +5% / lvl|
|多重垂钓|有25%概率触发多次收获<br> +1次 /lvl<br>*钓到垃圾时不生效*
|灵性|提高钓到灵性鱼类的概率<br>晴天: 25% / lvl<br>雨天: 50% / lvl|

*附魔均为在基础上乘算提升，非固定数值加成*

- 暂时移除了今日钓鱼排行功能
- 将「世界般的鱼」基础几率提升至 `0.032%`
- 现在丢弃到水中的物品将立即消失，并尝试进入垃圾库。垃圾库容量提升至 54 Slots
- 现在「明见本我潮汐」将无法再钓到「世界般的鱼」
- 现在史诗的鱼也将有可能出现鱼王

?>
<strong>为什么一直在浪费时间重构各类东西？</strong><br>
以钓鱼为例，钓鱼主处理函数实际能耗是 几十万次/秒(μs) 级别的。<br>
但因老旧写法涉及的与其他插件查询/设置等操作，及各方面限制导致的逻辑较差 —— 不仅不雅观、难维护，往往需要消耗 500+μs，极端情况下甚至能达到 5~10ms —— 上千倍的性能差距。<br>
（尽管如此，其实不管新老，DP系统插件的能耗都是非常低的，主要性能瓶颈在MOJANG的屎）

---

#### 2025/08/04

- 现在悬赏任务开启低难度模式后，奖励将从原先设定的 80% 降低至 50%
- 等级上限开放至 Lv.340
- 优化了部分老旧项目，部分内容将可能略有改动
- Portal 完整版更新中，Noctambulist（c2）在部分范围将已无法享受 Metaphysician（c3）之额外特权（特指随地使用）。

*近期正在对每日副本的奖励箱做升级更新，可能会出现不正常的表现，如有异常请联系本人处理*

---

#### 2025/08/02
- 各类制作支持QS进度：
    - 「研磨机」现已支持直接使用QS中的野小麦进行
    - 所有场景的「加水」均已可以直接使用QS中的深井水进行

---

#### 2025/08/01
- 现在「材料QS」中，批量提取功能将智能调整为背包可容纳的最大数量。同时，如果背包空格为0，将无法提取任何物品。<br>
  同时，「材料QS」的交互都将有 50ms 的CD，以避免因类似“误按一键整理”等情况导致高频交互造成损失的问题。
- 为BP日常 Tier 3 奖励新增了「素材袋」
    - 你可以从中随机获得你当前等级可获取的素材（含光晦陆）
    - 月卡加成为每级额外 50%

---

## 2025 Jul.

---

#### 2025/07/30

- 降低了会钓到其他人丢弃的垃圾的概率；大幅降低了当不在水里丢弃垃圾时，垃圾进入垃圾库的几率。
- 重构了 Tab 补全逻辑，优化了部分内容

---

#### 2025/07/28

- 现在钓鱼将会钓到「垃圾」（通常是各类怪物材料）：

||晴天|雨雪天气|
|:--|:--:|:--:|
|几率|2%|3%|

*注意：其他玩家丢弃的垃圾仅能在当日（严格来说是当次服务器周期）被钓到*

---

#### 2025/07/24

- 修复了若干Bug。
- 解耦了部分交互事件的处理方式，修复了旷日持久的“花盆能被交互”的问题。

---


#### 2025/07/23

- 你现已可以进入「微光实验室」
- 你现已可以制作「谐振水晶」
- 现在，鞘翅在「家园世界」也将可以使用，惟飞行高度不超过 90。

---

#### 2025/07/22
- 你现在可以在背包中通过 SHIFT + 右键 LT 以合成 LTB。
- Universe 饰品的 LT 直购途径价格由 40stx LT 更改为 40 LTB。
  *LTB的拆解方式是把 1 个（只能是1个）LTB放置在背包的合成栏中*
- 将光晦陆的悬赏任务更新至最新版本并修复了部分问题
- 略微更新了账号价值的计算范围

---

#### 2025/07/21
- 现在周年饰品分解模式可以在持续时间内一直分解饰品<br>
  *自今年起，周年饰品的属性系数将略有上调，以应对春祭饰品强度过高之现状。*
- 提升了 QS 的性能表现，现在在通过 QS 界面操作时，将不再会进入冷却。

---

#### 2025/07/15

- 仓库更新：
    - 基础slots：80 → 40
    - 现在可以通过多种渠道解锁更多额外 slots

详情请参阅：[存储相关](pages/storage)

---

#### 2025/07/13
- 修复了重构台在重构“护甲”时会使得部分带“护甲”的词条产生错误的Bug

---

#### 2025/07/09

- 「深渊古战场」重制更新<br>
  ![P1.jpg](https://s2.loli.net/2025/07/09/VwKbWpIYGD7M1TX.png)
  ![P2.jpg](https://s2.loli.net/2025/07/09/mkVpZt9MDwWO1bG.jpg)
    - 重构了地图 ~修复了不容易迷路的问题~
    - 将所有刷怪点更改为新的布置方案，减少散落的点，增加聚集点
    - 更新了 Essence 的掉落：
        - 80% 魂魄具现物 (I) → 80% 4x 魂魄具现物
        - 5% 魂魄具现物 (II) → 5% 16x 魂魄具现物
    - 调整了本地图的等级分布：Lv.17 ~ Lv.20 → Lv.20 ~ Lv.30，并提升了对应怪物的强度

- AI更新
    - 大幅降低了「王老吉」的回复欲望，但你仍然可以通过 `王老吉，...` 来高概率呼唤他。
    - 修改了「王老吉」的人设，他现在不再尝试伪装成玩家，而是一个智能助手来回答问题。

- 鞘翅更新
    - 在飞行结束后，如果你的鞘翅耐久已低于 `50%`，你将收到修补提示。
    - 如果你已订阅 `Noctambulist` 或以上[月卡](pages/月卡)，在飞行结束后，如果你的鞘翅耐久已低于 `95%`，将自动尝试为你修复你的鞘翅。<br>
        (材料检查优先级：QS → 背包。)



?>
<strong>旧仓库相关</strong><br>
如果你的旧仓库仍有物品，你现在可以联系 `Atenls` 或 `协管` 以获取一次性的、最后的开启旧仓库权限。<br>
当获取后，你可以在 `15分钟` 内，**无限次**地开启旧仓库；**无冷却**地开启新/旧仓库。<br>
而在这一时间结束后，你将无法再次打开旧仓库、也无法再次获取该权限。

---

#### 2025/07/08

- 全新升级 QS Cycle<br>
![OWCGMBTI6S_WHI5_JX0HJ.png](https://s2.loli.net/2025/07/09/9iLO4j2qZRdBcaX.png)
    - 重构了Cycle的实现方法，将判定首个物品更改为异步判断所有物品。优化了性能。
    - 新的队列方法，不再需要覆盖更新：
        - 你可以通过 /qs cycleadd <item> 来新增新的物品至队列中。
        - 你可以在QS菜单中 [SHIFT+右键] 来新增新的物品至队列中
        - 队列中最多同时有 8 个物品。
        - 你也可以通过同样的方法取消队列中的物品。
- AI 王老吉
    - 相信大家已在今日发现有ID为 Ji_LaoWang 的申必人物时而发出诡异的话。它实际上是一个由LLM扮演的AI王老吉。
    - 你可以在正常对话中偶尔发现他的出现，但如果想更细致，你可以通过 /msglog ai 来查询AI目前的回复几率、CD、上次回复时间。当他处于CD时（不为0），无论说什么都不会进行答复。
    - 他每次说话都会降低回复欲望（几率），当有其他人说话就会提升。
    - 顺便，如果你在话里呼喊他（比如“王老吉”“jilaowang”），会大幅提升他的回复欲望。

---

#### 2025/07/07

- 修复了击杀悬赏任务进度条在下线后会失效的问题

---

#### 2025/07/05

- [?] 尽管「边界边界山」尚未正式开放，但你现在已经可以通过一个奇怪的方式到达。

---

#### 2025/07/04

- QS更新
    - 更新了QS支援的材料范围，如 `三生花` `幽昙` `野外植物`及 `矿物锭` `高级宝石` 等
    - 现在通过代理指挥完成的 `晨曦矿洞 HM` ，现在`水晶砂砾`、`水晶`也将直接进入QS中。
- GLP系统重构<br>
    ![R9BW_R2_L6Q____W_Z__J.png](https://s2.loli.net/2025/07/09/o42AQwdg6pzMt1j.png)
    - 你现在可以更直观地看到GLP的状态以及下次变更的时间。

---

<p style="color: #999;"> 本栏只记录 <strong>2025/07/01</strong> 后的内容 </p>