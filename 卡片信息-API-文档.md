# 卡片信息 API 文档

公开接口，无需 API Key，无需白名单，可直接调用。

Base URL: `https://api.get-deck.com` （国内加速节点：https://eo-api.get-deck.com ）

---

## POST /cards/query

批量查询卡片信息。

**请求体：**

```json
{
  "ids": [4007, 4041],
  "lang": "zh-CN"
}
```

**参数说明：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `ids` | number[] | 是 | 卡片 ID 数组 |
| `lang` | string | 否 | 语言代码，不传返回所有语言 |
| `id_type` | string | 否 | 设为 `"password"` 时按卡片密码查询，默认按 konami_id |

**关于卡片 ID：**

默认使用 konami_id（官方数据库 ID），不是卡片密码。以百鸽 API 为例，`cid` 就是 konami_id。

支持异画 ID——如果传入异画卡的 ID，会自动映射到正确的卡片。

**用卡片密码查询：**

```json
{
  "ids": [89631139],
  "lang": "zh-CN",
  "id_type": "password"
}
```

此时响应 key 为 password 值，每张卡额外返回 `konami_id` 字段。

---

## 语言代码

支持 12 种语言：`en` `de` `es` `fr` `it` `pt` `ja` `ja_romaji` `ko` `ko_rr` `zh-CN` `zh-TW`

**宽松匹配**（大小写不敏感，`_` 和 `-` 互通）：

| 输入 | 解析为 |
|------|--------|
| zh / cn / zh-hans / chinese | zh-CN |
| tw / zh-hant | zh-TW |
| jp / japanese | ja |
| romaji | ja_romaji |
| kr / korean | ko |

**语言回退：** 指定 lang 时，若该语言字段为空，自动回退：

| lang | 回退链 |
|------|--------|
| zh-CN | zh-TW → en |
| zh-TW | zh-CN → en |
| ja_romaji | ja → en |
| ko_rr | ko → en |
| 其他 | en |

---

## 响应示例

指定 `lang` 时：

```json
{
  "cards": {
    "4007": {
      "password": 89631139,
      "card_type": "Monster",
      "monster_type_line": "Dragon / Normal",
      "attribute": "LIGHT",
      "level": 8,
      "atk": 3000,
      "def": 2500,
      "master_duel_rarity": "UR",
      "limit_regulation": { "tcg": "Unlimited", "ocg": "Unlimited" },
      "name": "青眼白龙",
      "text": "以高攻击力著称的传说之龙。任何对手都将被粉碎。"
    }
  }
}
```

不传 `lang` 时，`name`/`text`/`pendulum_effect` 返回所有语言的对象。

**响应字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| password | number | 卡片密码 |
| card_type | string | Monster / Spell / Trap |
| property | string | 子类型（Normal / Quick-Play 等） |
| monster_type_line | string | 怪兽种族/类型行 |
| attribute | string | 属性（DARK / LIGHT 等） |
| level | number | 星级 |
| rank | number | 阶级（XYZ） |
| atk | number | 攻击力 |
| def | number | 守备力 |
| pendulum_scale | number | 灵摆刻度 |
| pendulum_effect | string/object | 灵摆效果 |
| link_arrows | string[] | 连接标记方向 |
| master_duel_rarity | string | Master Duel 稀有度 |
| limit_regulation | object | 禁限卡状态 |
| series | string[] | 系列名 |
| materials | string | 素材描述 |
| name | string/object | 卡名 |
| text | string/object | 效果描述 |

值为 null 的字段不返回。查不到的 ID 不返回。

---

## 示例

```bash
curl -X POST https://api.get-deck.com/cards/query \
  -H "Content-Type: application/json" \
  -d '{"ids": [4007], "lang": "zh-CN"}'
```
