# 视频列表 API

获取视频列表数据，支持分页查询与按发行日期排序。

## 请求地址

```http
GET /api/videos/list/
```

## 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|-------------|
| page | int | 否 | 1 | 页码（最小 1） |
| limit | int | 否 | 100 | 每页数量（1-500） |
| order | string | 否 | latest | 排序方式：`latest` 最新在前，`oldest` 最早在前 |

## 请求示例

```http
GET /api/videos/list/?page=1&limit=20&order=latest
```

```http
GET /api/videos/list/?page=1&limit=20&order=oldest
```

## 成功响应

```json
{
  "code": 200,
  "message": "成功",
  "page": 1,
  "limit": 20,
  "total": 3371,
  "pages": 169,
  "data": [
    {
      "code": "ABP-123",
      "title": "影片标题",
      "url": "https://example.com/video",
      "cover": "https://example.com/cover.jpg",
      "publish_date": "2025-01-01",
      "tags": [
        "剧情",
        "无码"
      ]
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
| total | int | 数据总数 |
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

## 说明

::: tip
默认按发行日期倒序（`latest`）：先按 `publish_date` 降序，日期相同时按 `id` 降序；`order=oldest` 时为 `publish_date` 升序、`id` 升序。`publish_date` 为空的记录在 `latest` 中排最后，在 `oldest` 中排最前。
:::

::: info
`order` 不区分大小写，不传或传入其他值均按 `latest` 处理。
:::

::: info
支持通过 `page` 与 `limit` 进行分页查询。数据库为空或页码超出范围时仍返回 `code: 200`，此时 `data` 为 `null`、`limit` 为 0。
:::

::: warning
`limit` 限制在 1-500 之间，`page` 最小为 1，超出范围或传入非数字时会被自动调整到边界值。
:::

::: info
`page`、`limit`、`order` 传入数组等非标量值时按未传处理，使用默认值。
:::

::: warning
服务器内部异常统一返回 `{"code":500,"message":"服务器内部错误","data":null}`，详细错误仅记录在服务端日志中。
:::
