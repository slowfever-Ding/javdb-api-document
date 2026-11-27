# 视频搜索 API

支持番号、标题、类别标签搜索，并可分页。

## 请求地址

```http
GET /api/videos/search/
```

## 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| q | string | 否 | - | 模糊搜索关键词（番号、标题、类别标签） |
| tag | string | 否 | - | 类别标签筛选，多个标签用英文逗号分隔（AND 关系，最多 5 个） |
| page | int | 否 | 1 | 页码 |
| limit | int | 否 | 100 | 每页数量（最大 500） |

## 请求示例

单标签：

```http
GET /api/videos/search?q=ABP&tag=巨乳&page=1&limit=20
```

多标签，同时包含「巨乳」和「人妻」：

```http
GET /api/videos/search?tag=巨乳,人妻&page=1&limit=20
```

关键词 + 多标签 + 分页：

```http
GET /api/videos/search?q=ABP&tag=巨乳,人妻&page=2&limit=20
```

## 成功响应

```json
{
  "code": 200,
  "message": "成功",
  "page": 1,
  "limit": 20,
  "total": 128,
  "pages": 7,
  "data": [
    {
      "code": "ABP-001",
      "title": "影片标题",
      "url": "https://example.com/video",
      "cover": "https://example.com/cover.jpg",
      "publish_date": "2025-01-01",
      "tags": ["人妻", "巨乳"]
    }
  ]
}
```

## 失败响应

```json
{
  "code": 500,
  "message": "错误信息",
  "data": null
}
```

标签数量超出上限：

```json
{
  "code": 500,
  "message": "标签数量超出上限",
  "data": null
}
```

## 说明

::: tip
`q` 参数会同时匹配番号、标题和类别标签。
:::

::: info
支持通过 `page` 与 `limit` 进行分页查询。
:::

::: warning
`limit` 最大值为 500，超出将自动限制为 500。
:::

::: info
`tag` 支持用英文逗号 `,` 分隔多个类别标签，多个标签之间为 AND 关系，返回的影片必须同时包含全部传入标签。不支持全角逗号 `，`。
:::

::: info
`tag` 传入的标签两端空格会自动去除，重复标签会自动去重，例如 `tag=巨乳,巨乳` 视为 1 个标签。
:::

::: info
`tag` 的匹配方式为模糊匹配，`tag=巨` 也能命中「巨乳」；标签中的 `%` 与 `_` 会被转义为普通字符，不会被当作通配符。
:::

::: warning
`tag` 最多传入 5 个标签，单个标签最长 30 个字符。超过 5 个时接口直接返回错误「标签数量超出上限」且不执行查询；单个标签超长则被丢弃，其余标签正常生效。
:::
