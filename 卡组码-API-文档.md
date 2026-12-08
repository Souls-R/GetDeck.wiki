# GetDeck API 文档

Base URL: `https://api.get-deck.com` （国内加速节点：https://eo-api.get-deck.com）

## 认证

- **前端浏览器调用**：需要将你的域名加入白名单
- **服务端调用**：需要在请求头带上 API Key

```
X-API-Key: your_api_key
```

如需接入，请参考 [API 接入申请](https://github.com/Souls-R/GetDeck/wiki/API%E2%80%90%E6%8E%A5%E5%85%A5%E7%94%B3%E8%AF%B7)。

---

## 接口

### POST /deck-code

生成卡组码。

**请求体：**

```json
{
    "deck": {
        "monsters": [
            "19148",
            "19148",
            "5496",
            "5496",
            "21148",
            "21149"
        ],
        "spells": [
            "5530",
            "5530",
            "5530",
            "12800",
            "15296",
            "18214",
            "18311",
            "18311",
            "20529",
            "20529",
            "21194",
            "20531",
            "20531",
            "20531",
            "19196",
            "20530",
            "20794",
            "21612"
        ],
        "traps": [
            "13631",
            "13631",
            "13631",
            "19049",
            "19049",
            "19216",
            "19915",
            "19916",
            "20549",
            "20555",
            "20555",
            "20555",
            "21209",
            "21215",
            "21215",
            "21215"
        ],
        "extra": [
            "20506",
            "20507",
            "20508",
            "14905",
            "20509",
            "21610",
            "20773",
            "21172",
            "21172",
            "20217",
            "19184",
            "16854",
            "22747",
            "14937",
            "14672"
        ]
    }
}
```

**字段说明：**

- `deck` (必填): 卡组数据
  - `monsters`: 怪兽卡 ID 数组
  - `spells`: 魔法卡 ID 数组
  - `traps`: 陷阱卡 ID 数组
  - `extra`: 额外卡组 ID 数组

> ⚠️ 暂不支持 `side`（副卡组），请勿传入。

**关于卡片 ID：**

卡片 ID 使用**游戏王官方数据库的 ID**（cid），不是卡片密码（password）。

以百鸽 API 为例：`https://ygocdb.com/api/v0/?search=青眼白龙`

```json
{
  "89631139": {
    "cid": 4007,
    "id": 89631139,
    "cn_name": "青眼白龙",
    ...
  }
}
```

- `id`（89631139）是卡片密码，**不是我们要的**
- `cid`（4007）是官方数据库 ID，**用这个**


**响应：**

```json
{
  "deck_code": "...",
  "cached": false
}
```

---

### GET /deck/{deck_code}

实时查询公开卡组码详情（**该接口已独立开放为公开接口，无需 API Key 与白名单，每次请求均实时查询无缓存**）。

完整参数与用法请参见：[卡组码查询 API 文档](https://github.com/Souls-R/GetDeck/wiki/%E5%8D%A1%E7%BB%84%E7%A0%81%E6%9F%A5%E8%AF%A2-API-%E6%96%87%E6%A1%A3)。

---

### GET /stats

获取统计信息，目前只返回本项目缓存的卡组码数量。

**响应：**

```json
{
  "deckCount": 1234 
}
```

---

## 示例

```bash
curl -X POST https://api.get-deck.com/deck-code \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"deck":{"monsters":[4007],"spells":[],"traps":[],"extra":[]}}'
```
