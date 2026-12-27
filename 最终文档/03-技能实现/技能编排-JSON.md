# 技能编排（JSON）

## 一、编排管什么

**编排只管「怎么演」**，不管算。

脚本已经算好了：谁掉了多少血、挂了什么状态。编排决定：镜头怎么动、谁跑过去、播什么特效、飘什么字、什么时候真正扣血。

## 二、一个完整例子：普通攻击

```json
{
  "id": "basic_attack",
  "name": "普通攻击",
  "duration": 900,
  "tracks": [
    { "track": "camera", "items": [
      { "t": 0, "dur": 300, "type": "zoom", "scale": 1.3, "focus": "caster" },
      { "t": 900, "dur": 200, "type": "reset" }
    ] },
    { "track": "visibility", "items": [
      { "t": 0, "dur": 200, "type": "dimOthers", "to": 0.3 },
      { "t": 900, "dur": 200, "type": "showAll" }
    ] },
    { "track": "caster", "items": [
      { "t": 0, "dur": 350, "type": "moveTo", "who": "caster", "to": "targetSide", "gap": 46 },
      { "t": 350, "dur": 300, "type": "pose", "pose": "attack" },
      { "t": 700, "dur": 200, "type": "moveTo", "who": "caster", "to": "home" }
    ] },
    { "track": "target", "items": [
      { "t": 350, "dur": 250, "type": "hurt", "headShift": -2, "shake": 3, "flash": true, "each": true }
    ] },
    { "track": "effect", "items": [
      { "t": 400, "dur": 300, "type": "fx", "fx": "blood", "on": "target", "each": true },
      { "t": 400, "dur": 300, "type": "fx", "fx": "star", "on": "target", "each": true, "dx": 8, "dy": -10 }
    ] },
    { "track": "float", "items": [
      { "t": 400, "dur": 800, "type": "number", "value": "$damage", "style": "damage", "each": true },
      { "t": 400, "dur": 800, "type": "text", "value": "$crit", "style": "crit", "each": true },
      { "t": 400, "dur": 800, "type": "text", "value": "$dodge", "style": "dodge", "each": true }
    ] },
    { "track": "resolve", "items": [ { "t": 450, "type": "apply" } ] }
  ]
}
```

## 三、文件结构

| 字段 | 说明 |
| --- | --- |
| `id` | 编排编号；技能配置里用 `anim` 引用它 |
| `name` | 名字（后台编排器里显示） |
| `duration` | 总时长（毫秒） |
| `tracks` | 轨道列表 |

每条轨道：

| 字段 | 说明 |
| --- | --- |
| `track` | 轨道类型 |
| `items` | 积木列表，按时间排 |

每个积木：

| 字段 | 说明 |
| --- | --- |
| `t` | 开始时间（毫秒） |
| `dur` | 持续多久（毫秒） |
| `type` | 积木类型 |
| 其余 | 这个积木自己的参数 |

## 四、轨道和积木

### 4.1 镜头 `camera`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `zoom` | `scale`、`focus`（caster / target / mid / center） | 推近或拉远 |
| `follow` | `focus` | 跟随某个角色 |
| `shake` | `power` | 震屏 |
| `reset` | 无 | 复位 |

### 4.2 背景 `backdrop`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `darken` | `to`（0~1） | 变暗 |
| `blackout` | `to`（0~1） | 变黑 |
| `flash` | `color`、`to` | 闪光 |
| `restore` | 无 | 恢复 |

### 4.3 可见性 `visibility`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `dimOthers` | `to` | 除施法者和目标以外的人变暗 |
| `hideOthers` | 无 | 隐藏其他人 |
| `showAll` | 无 | 全部显示 |

### 4.4 施法者 `caster`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `moveTo` | `who`、`to`（targetSide / target / home / center / point）、`gap`、`dx`、`dy` | 位移 |
| `pose` | `pose`（idle / attack / hurt / cast / defend） | 播放这个动作；角色覆写了对应钩子就按钩子演，没覆写走默认表现 |
| `lunge` | `dx`、`dy` | 前冲再回来 |

### 4.5 目标 `target`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `hurt` | `headShift`、`shake`、`flash`、`each` | 受伤 |
| `die` | `each` | 死亡 |
| `revive` | `each` | 复活 |
| `statusIcon` | `each` | 状态图标出现 |

### 4.6 特效 `effect`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `fx` | `fx`（特效库里的编号）、`on`（caster / target / all / point）、`each`、`stagger`、`scale`、`dx`、`dy` | 播放特效 |

### 4.7 飘字 `float`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `number` | `value`（`$damage` 等）、`style`、`each`、`stagger` | 数字 |
| `text` | `text` 或 `value`、`color`、`each`、`stagger` | 文字 |

### 4.8 立绘 `cutin`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `show` | `who`、`dur`、`from`（left / right）、`duration` | 显示角色立绘光带 |

### 4.9 音频 `audio`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `play` | `src`、`volume`、`loop`、`dur` | 播放音频（现在没有素材，静默跳过） |

### 4.10 屏幕 `screen`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `shake` | `power`、`dur` | 全屏抖动 |
| `flash` | `color`、`to`、`dur` | 全屏闪烁 |
| `filter` | `color`、`strength`、`dur` | 颜色滤镜（比如冰冻时偏蓝） |

### 4.11 结算 `resolve`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `apply` | `index`（可选，指定应用第几段） | 到这里才真正把标签应用到画面 |

### 4.12 等待 `wait`

| 积木 | 参数 | 说明 |
| --- | --- | --- |
| `wait` | `dur` | 停顿 |

## 五、两个通用参数

### 5.1 谁

位移类积木都要：

| 参数 | 可选值 |
| --- | --- |
| 谁 `who` | 施法者 / 目标 / 我方全体 / 敌方全体 / 指定角色 |
| 到哪 `to` | 目标身边 / 目标位置 / 原位 / 场中 / 屏幕坐标 |

自动偏移：角色不能和目标重合，系统自动算落点。

```
落点 = 目标位置 + 方向 × 间距
方向 = 施法者朝向目标的左右方向
间距 = 基础 46 像素（积木里可改）
落点按 Y 轴微调，保证站在同一条地平线上
```

### 5.2 each 和 stagger

| 参数 | 说明 |
| --- | --- |
| `each: true` | 对每个目标各播一次 |
| `stagger` | 相邻目标之间隔多少毫秒 |

群体技能用 `each: true` + `stagger: 110`，就是「一个接一个炸过去」。

## 六、变量

积木的参数里用 `$` 引用脚本给的变量。

| 变量 | 含义 |
| --- | --- |
| `$damage` | 这一下造成的伤害 |
| `$heal` | 治疗量 |
| `$mp` | 法力变化 |
| `$crit` | 是否暴击 |
| `$dodge` | 是否躲避 |
| `$miss` | 是否未命中 |
| `$statusName` | 状态名字 |
| `$skillName` | 技能名字 |
| `$hits` | 这一组有几段 |
| `$index` | 这是第几段 |
| `$turns` | 状态持续几回合 |

完整清单见 `动作队列与标签.md`。

## 七、没写全时的兜底

| 缺什么 | 会怎样 |
| --- | --- |
| 没写飘字轨 | 自动把这一组该飘的数字和文字都飘出来 |
| 没写结算轨 | 播完时自动结算 |
| 没写死亡积木 | 自动补一个灵火 |
| 编排文件不存在 | 用默认编排 |
| 编排里的特效不存在 | 画一个占位方块 |

## 八、编排和标签的对应关系

| 情况 | 处理 |
| --- | --- |
| 标签被积木认领 | 按积木演 |
| 标签没有积木认领 | 走默认表现 |
| 编排器里 | 没被认领的标签标黄，提醒补积木 |

## 九、其他操作的默认编排

| 操作 | 默认流程 |
| --- | --- |
| 远程技能 | 原地不动 → 攻击动作 → 飞行物 → 命中特效 → 受伤 → 扣血 |
| 大招 | 背景变黑 → 镜头拉远 → 施法 → 大特效（可加立绘、音频、震屏）→ 全体受伤 → 扣血 → 恢复 |
| 治疗 | 原地施法 → 金光 → 绿色数字 → 回血 |
| 药品 | 原地 → 金光 → 数字 → 生效 |
| 招降 | 抬手 → 金光落在敌人身上 → 敌人淡出 → 成功 / 失败字样 |
| 招将 | 抬手 → 旧坟消失 → 灵火 → 新副将出现 |
| 防御 | 原地 → 盾牌特效 → 防御姿势 |
| 逃跑 | 转身 → 烟尘 → 全员淡出 |
| 死亡 | 灵火 → 变成坟 |
| 胜利 | 镜头拉远 → 胜利字样 → 奖励结算 |
