# 视频搜索 API

支持番号、标题、类别标签搜索与标签筛选，并可分页、按发行日期排序。

## 请求地址

```http
GET /api/videos/search/
```

## 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| q | string | 否 | - | 模糊搜索关键词（番号、标题、类别标签） |
| tag | string | 否 | - | 类别标签筛选，多个标签用英文逗号分隔（精确匹配，AND 关系，最多 5 个） |
| page | int | 否 | 1 | 页码（最小 1） |
| limit | int | 否 | 100 | 每页数量（1-500） |
| order | string | 否 | latest | 排序方式：`latest` 最新在前，`oldest` 最早在前 |

`q` 与 `tag` 都不传时，返回结果与视频列表接口一致。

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

按发行日期正序：

```http
GET /api/videos/search?q=ABP&order=oldest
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

## 响应字段

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| code | int | 状态码 |
| message | string | 响应消息 |
| page | int | 当前页码，原样返回请求的页码 |
| limit | int | 当前页实际返回条数（末页可能小于请求值，无数据时为 0） |
| total | int | 符合条件的总记录数 |
| pages | int | 总页数，`ceil(total / 请求的 limit)`；`total` 为 0 时为 0 |
| data | array/null | 视频列表；无数据时为 `null` |

## 视频对象

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| code | string | 番号 |
| title | string | 标题 |
| url | string | 详情页 |
| cover | string | 封面 |
| publish_date | string | 发行日期 |
| tags | array | 标签列表 |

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
`q` 参数会去除首尾空格后，同时模糊匹配番号、标题和类别标签（包含匹配，不区分大小写）；`q` 中的 `%`、`_`、`\` 按普通字符匹配，不会被当作通配符。`q` 为空时忽略该条件。
:::

::: info
`q` 或 `tag` 传入非字符串（如数组）时按未传处理。
:::

::: info
`tag` 支持用英文逗号 `,` 分隔多个类别标签，多个标签之间为 AND 关系，返回的影片必须同时包含全部传入标签。不支持全角逗号 `，`。
:::

::: tip
`tag` 的匹配方式为**精确匹配**：只有标签名完全相同才会命中，例如 `tag=巨乳` 命中「巨乳」，`tag=巨` 不会命中「巨乳」。
:::

::: info
`tag` 传入的标签两端空格会自动去除，重复标签会自动去重，例如 `tag=巨乳,巨乳` 视为 1 个标签。
:::

::: warning
`tag` 去重后最多传入 5 个标签，单个标签最长 30 个字符（按字符数计算）。超过 5 个时接口直接返回错误「标签数量超出上限」且不执行查询；单个标签超长则被丢弃，其余标签正常生效。
:::

::: tip
`order` 与列表接口一致：默认 `latest`（`publish_date` 降序、`id` 降序），`order=oldest` 为升序；不区分大小写，不传或传入其他值均按 `latest` 处理。
:::

::: info
支持通过 `page` 与 `limit` 进行分页查询，规则与列表接口一致。
:::

::: warning
`limit` 限制在 1-500 之间，`page` 最小为 1，超出范围或传入非数字时会被自动调整到边界值。
:::

::: warning
服务器内部异常统一返回 `{"code":500,"message":"服务器内部错误","data":null}`，详细错误仅记录在服务端日志中。
:::
