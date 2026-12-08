# 卡组码查询 API 文档

公开接口，无需 API Key，无需白名单，可直接调用。

Base URL: `https://api.get-deck.com`（国内加速节点：`https://eo-api.get-deck.com`）

---

## GET /deck/{deck_code}

根据游戏王官方卡组码（Master Duel / Yu-Gi-Oh! Neuron 公开卡组码）实时查询卡组构筑详情，返回当前卡组码内容。


**路径参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `deck_code` | string | 是 | 字母数字卡组码（大小写不敏感，如 `2ym4g6w`） |

**查询范围：**

- 支持任意通过 Master Duel / Yu-Gi-Oh! Neuron 发布的**公开卡组码**
- Konami 官方对于主卡组 $\ge 40$ 张的卡组码才能设为公开
- 主卡组不足 40 张的卡组码，如果通过 GetDeck 生成则支持查询

---

## 响应示例

```json
{
  "deck_code": "2ym4g6w",
  "deck": {
    "monsters": [
      "12911",
      "19149",
      "9455",
      "9455",
      "12950",
      "12950",
      "12950",
      "20582",
      "20582",
      "20582",
      "20583",
      "20584",
      "21139",
      "21139",
      "21139",
      "21160",
      "21160",
      "21160",
      "21138",
      "21138",
      "14740",
      "17762",
      "17764"
    ],
    "spells": [
      "6161",
      "7570",
      "7570",
      "7570",
      "15296",
      "18214",
      "18847",
      "19198",
      "20588",
      "13619",
      "14627",
      "19517",
      "21201"
    ],
    "traps": [
      "20555",
      "20555",
      "20555",
      "20589",
      "20590"
    ],
    "extra": [
      "13034",
      "14338",
      "14904",
      "18664",
      "14121",
      "15034",
      "16854",
      "19188",
      "20065",
      "13698",
      "20586",
      "20587",
      "13082",
      "15032",
      "21188"
    ]
  },
  "card_count": 56,
  "created_at": 1796713372723
}
```

**响应字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `deck_code` | string | 归一化（小写）后的卡组码 |
| `deck.monsters` | string[] | 主卡组怪兽卡 ID 数组（多张同名卡按投入张数重复出现） |
| `deck.spells` | string[] | 主卡组魔法卡 ID 数组 |
| `deck.traps` | string[] | 主卡组陷阱卡 ID 数组 |
| `deck.extra` | string[] | 额外卡组卡片 ID 数组 |
| `deck.side` | string[] | 副卡组卡片 ID 数组（仅当副卡组非空时返回该字段） |
| `card_count` | number | 卡组总张数（主卡组 + 额外卡组 + 副卡组） |
| `created_at` | number | 本次实时查询的时间戳（毫秒） |

> ⚠️ 返回的卡片 ID 为**游戏王官方数据库 ID**（`konami_id`，即百鸽 `cid`），不是 8 位卡片密码（`password`）。
> - 可直接传入 [卡片信息 API](https://github.com/Souls-R/GetDeck/wiki/%E5%8D%A1%E7%89%87%E4%BF%A1%E6%81%AF-API-%E6%96%87%E6%A1%A3) 批量查询多语言卡名、效果文本及 `password`
> - 拿到 `password` 后可配合 [卡图代理 API](https://github.com/Souls-R/GetDeck/wiki/%E5%8D%A1%E5%9B%BE%E4%BB%A3%E7%90%86-API-%E6%96%87%E6%A1%A3) 获取高清卡图
> - `deck` 字段结构与 [卡组码生成 API](https://github.com/Souls-R/GetDeck/wiki/%E5%8D%A1%E7%BB%84%E7%A0%81-API-%E6%96%87%E6%A1%A3) 的请求体完全一致

**状态码：**

- `200 OK`：查询成功，返回卡组 JSON
- `404 Not Found`：卡组码不存在、已删除/设为非公开、主卡组不足 40 张未被官方收录，或格式不合法（返回 `{"error": "Deck not found"}`）
- `500 Internal Server Error`：上游官方数据库请求超时或异常

**缓存与跨域：**

- **无缓存实时查询**：不缓存查询结果（`Cache-Control: no-store, no-cache, must-revalidate`），每次请求均实时查询官方数据库
- CORS 已完全开放（`Access-Control-Allow-Origin: *`）

---

## 示例

```bash
# 查询卡组码构筑
curl https://api.get-deck.com/deck/2ym4g6w

# 国内网络可使用加速节点
curl https://eo-api.get-deck.com/deck/2ym4g6w
```

**前端 / Node.js 联动查询卡名示例：**

```js
const res = await fetch("https://api.get-deck.com/deck/2ym4g6w");
const { deck } = await res.json();

const uniqueIds = [
  ...new Set([
    ...deck.monsters,
    ...deck.spells,
    ...deck.traps,
    ...deck.extra,
    ...(deck.side ?? []),
  ].map(Number)),
];

const cardsRes = await fetch("https://api.get-deck.com/cards/query", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ ids: uniqueIds, lang: "zh-CN" }),
});
const { cards } = await cardsRes.json();
```
