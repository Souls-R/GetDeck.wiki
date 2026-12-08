# 卡图代理 API 文档

公开接口，无需 API Key，无需白名单，可直接调用。

Base URL: `https://img.get-deck.com`


**提醒：可以直连百鸽的卡图cdn源 https://ygocdb.com/api#cdn.233.momobako.com ，速度更快。需要 CORS 跨域、英文卡图或统一多语言路径时用 img.get-deck.com。**

---

## GET /{lang}/{password}

获取卡片图片，支持多语言源。

**路径参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `lang` | string | 是 | 语言代码：`en` / `ja` / `zh` |
| `password` | string | 是 | 卡片密码（如青眼白龙为 `89631139`） |

> ⚠️ 这里使用的是**卡片密码**（password），不是 konami_id。

**语言与图片源：**

| lang | 图片源 | 格式 |
|------|--------|------|
| `en` | YGOProDeck | JPG |
| `ja` | momobako (jp) | WebP |
| `zh` | momobako (sc) | WebP |

**响应：**

- 成功：返回图片二进制数据，`Content-Type` 为 `image/jpeg` 或 `image/webp`
- 未匹配路由：`404 Not Found`
- 上游错误：透传上游状态码

**缓存：**

- 浏览器强缓存 1 年 + `immutable`，边缘缓存 30 天（`Cache-Control: public, max-age=31536000, s-maxage=2592000, immutable`）
- CORS 全开（`Access-Control-Allow-Origin: *`）

---

## 示例

```bash
# 获取青眼白龙中文卡图
curl -o blue-eyes.webp https://img.get-deck.com/zh/89631139

# 获取英文卡图
curl -o blue-eyes.jpg https://img.get-deck.com/en/89631139

# 获取日文卡图
curl -o blue-eyes.webp https://img.get-deck.com/ja/89631139
```
