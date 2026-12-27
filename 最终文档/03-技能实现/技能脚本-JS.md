# 技能脚本（JS）

## 一、脚本管什么

**脚本负责算，然后输出一串动作队列。**

它不碰画面，不碰动画。它只回答：谁对谁做了什么，掉了多少血，挂了什么状态。

```
脚本输入：施法者、目标、技能配置、当前档位、随机数、战场状态
脚本输出：一串动作队列（标签）
编排输入：这串队列
编排输出：画面表现
```

## 二、最简单的例子：普通攻击

```js
// skills/basic_attack.js
export default function (ctx) {
  const { target } = ctx;

  // 命中判定
  if (!ctx.rollHit(target)) {
    return [ctx.dodge(target)];
  }

  // 伤害（引擎负责暴击、防御、抗性、随机浮动）
  const damage = ctx.dealDamage(target, 1);

  return [ctx.hit(target, damage)];
}
```
  return [ctx.hit(target, damage)];
}
```

## 三、上下文：脚本能拿到什么

```js
ctx = {
  // ---- 谁 ----
  caster,          // 施法者
  targets,         // 目标列表
  battle,          // 整个战场（所有单位、状态、回合数）
  round,           // 当前回合

  // ---- 技能 ----
  skill,           // 技能配置（完整 JSON）
  tier,            // 当前档位（1~5）
  tierRule,        // 当前档位的数值（mpCost、power、fixed、random、burst、bonus…）
  proficiency,     // 当前熟练度

  // ---- 随机 ----
  rng,             // 带种子的随机数：next() int(a,b) pick(arr) chance(p) range(a,b) shuffle(arr)

  // ---- 读状态 ----
  getUnit(uid),                 // 取一个单位
  aliveUnits(side),             // 某一方所有活着的
  hasStatus(unit, statusId),    // 有没有这个状态
  getStatus(unit, statusId),    // 取状态（回合数、层数）
  stat(unit, name),             // 读属性
  canAct(unit, action)          // 能不能做这个指令
};
```

## 四、脚本能用的工具函数

这些函数帮你算，并且**自动往队列里加标签**。

### 4.1 判定类

| 函数 | 返回 | 自动加的标签 |
| --- | --- | --- |
| `rollHit(target)` | true / false | 躲避时加 `dodge` |
| `rollChance(p)` | true / false | 无 |
| `rollResist(target, statusId)` | true（抵抗了）/ false | 抵抗时加 `miss` |

### 4.2 动作类（都返回标签对象）

| 函数 | 作用 | 标签 |
| --- | --- | --- |
| `dealDamage(target, power, opt)` | 造成伤害，返回实际伤害 | `hit` |
| `dodge(target)` | 目标躲避 | `dodge` |
| `miss(target, reason)` | 未命中 / 被抵抗 / 免疫 | `miss` |
| `heal(target, amount, opt)` | 回血 | `heal` |
| `restoreMp(target, amount)` | 回蓝 | `mp` |
| `percentDamage(target, what, rate)` | 按百分比扣 | `hit` 或 `mp` |
| `selfDamage(amount)` | 自己掉血 | `selfDamage` |
| `addStatus(target, statusId, turns, value)` | 挂状态 | `status` |
| `clearStatus(target, kind)` | 清状态 | `statusClear` |
| `revive(target)` | 救起 | `revive` |
| `kill(target)` | 直接击杀 | `death` |
| `thorns(target, damage)` | 反震伤害 | `thorns` |
| `counter(target)` | 反击 | `counter` |
| `note(kind, data)` | 任意自定义标签 | 你自己定的 |

### 4.3 选目标

| 函数 | 作用 |
| --- | --- |
| `pickNearest(side, n)` | 离施法者最近的 n 个 |
| `pickRandom(side, n)` | 随机 n 个 |
| `pickLowestHp(side)` | 血最少的 |
| `pickHighestAtk(side)` | 攻击最高的 |
| `pickMulti(rule)` | 按档位的 `fixed` + `random` 选 |

## 五、脚本必须返回什么

**返回一个标签数组。** 数组的顺序就是画面演的顺序。

```js
export default function (ctx) {
  const out = [];
  out.push(ctx.note('cast', { skillId: ctx.skill.id }));
  for (const target of ctx.targets) {
    if (!ctx.rollHit(target)) { out.push(ctx.dodge(target)); continue; }
    out.push(ctx.hit(target, ctx.dealDamage(target, ctx.tierRule.power)));
  }
  return out;
}
```

返回空数组表示这个技能什么都没发生（画面只播施法动作）。

## 六、三个完整例子

### 6.1 舍命一击：必中 + 自损

```js
// skills/wushi_sheming.js
export default function (ctx) {
  const { target, tierRule } = ctx;
  const out = [];

  // 必中，不掷骰
  const damage = ctx.dealDamage(target, tierRule.power, { unavoidable: true });
  out.push(ctx.hit(target, damage));

  // 自己掉造成伤害的 20%，最少 1
  const self = Math.max(1, Math.round(damage * 0.2));
  out.push(ctx.selfDamage(self));

  return out;
}
```

### 6.2 多段打击：每段一个伤害数字

```js
// skills/wushi_lianhuan.js
export default function (ctx) {
  const { target, caster, tierRule, rng } = ctx;
  const out = [];

  // 爆发：多打一段
  let hits = tierRule.hits || 1;
  const burst = tierRule.burst;
  if (burst && rng.chance(burst.chance)) hits += burst.extraHits || 0;

  for (let i = 0; i < hits; i += 1) {
    if (!target.alive || !caster.alive) break;
    if (!ctx.rollHit(target)) { out.push(ctx.dodge(target)); continue; }
    // 第三段必定暴击
    const opt = { forceCrit: i === 2 };
    out.push(ctx.hit(target, ctx.dealDamage(target, tierRule.power, opt)));
  }

  return out;
}
```

### 6.3 冰冻：清状态 + 挂覆盖型状态

```js
// skills/yiren_bingdong.js
export default function (ctx) {
  const { target } = ctx;
  const out = [];

  // 先清掉目标身上所有覆盖型状态，再挂冰冻
  out.push(ctx.clearStatus(target, 'overlay'));

  if (ctx.rollResist(target, 'freeze')) {
    out.push(ctx.miss(target, 'resist'));
    return out;
  }

  out.push(ctx.addStatus(target, 'freeze', 1));
  return out;
}
```
  out.push(ctx.addStatus(target, 'freeze', 1));
  return out;
}
```

## 七、通用流程（不写脚本时）

配置里 `script` 留空，引擎按 `type` 走通用流程：

| `type` | 通用流程 |
| --- | --- |
| `attack` | 选目标 → 每段掷命中 → 算伤害 → 挂附带效果 |
| `control` | 选目标 → 掷命中率 → 挂状态 |
| `heal` | 选目标 → 算回血量 → 回血（能救就救） |
| `buff` / `debuff` | 选目标 → 挂状态 |

大部分技能不用写脚本。只有「多段、爆发、条件触发、特殊顺序」这类才需要。

## 八、脚本的规矩

| 规矩 | 原因 |
| --- | --- |
| 不能碰画面 | 脚本在服务器上也要能跑 |
| 不能直接改单位的血和状态 | 只能通过工具函数改，这样才会留下标签 |
| 随机只能用 `ctx.rng` | 否则重算时结果对不上，拖回合、改指令重打都会错 |
| 不能发起网络请求 | 脚本是纯逻辑 |
| 只能读 `ctx` 给的东西 | 不依赖全局变量 |

## 九、怎么测试脚本

1. 在后台管理页的「技能」页签，用假数据跑一遍，看队列和数值对不对。
2. 用同一个种子跑两次，结果必须一样。
3. 极端情况：目标已经死了、蓝不够、目标有免疫状态、档位 1 和档位 5 都跑一遍。
