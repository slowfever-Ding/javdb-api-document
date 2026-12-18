# 随机推荐 API

返回随机视频，并提供相关推荐内容。

## 请求地址

```http
GET /api/videos/random/
```

## 请求参数

| 参数   | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| related| int  | 否   | 5      | 相关推荐数量（1-20，超出范围自动截断） |

## 请求示例

```http
GET /api/videos/random/?related=5
```

## 成功响应

```json
{
  "code": 200,
  "message": "成功",
  "data": {
    "video": {
      "code": "ABP-001",
      "title": "影片标题",
      "url": "https://example.com/video",
      "cover": "https://example.com/cover.jpg",
      "publish_date": "2025-01-01",
      "tags": ["人妻","巨乳"]
    },
    "related": [
      {
        "code": "ABP-002",
        "title": "相关推荐标题",
        "url": "https://example.com/video2",
        "cover": "https://example.com/cover2.jpg",
        "publish_date": "2025-02-01",
        "tags": ["人妻","巨乳"]
      }
    ]
  }
}
```

## 响应字段

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| code | int | 状态码 |
| message | string | 响应消息 |
| data | object | 包含 `video` 与 `related` |
| data.video | object | 随机抽取的视频，字段见「视频对象」 |
| data.related | array | 相关推荐视频数组，字段见「视频对象」 |

## 视频对象

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| code | string | 番号 |
| title | string | 标题 |
| url | string | 详情页 |
| cover | string | 封面 |
| publish_date | string | 发行日期 |
| tags | array | 该视频的完整标签列表 |

## 失败响应

```json
{
  "code": 500,
  "message": "错误信息",
  "data": null
}
```

数据库没有任何影片时：

```json
{
  "code": 500,
  "message": "暂无视频",
  "data": null
}
```

## 说明

::: tip
`related` 参数用于限制返回的相关推荐数量，默认 5 条；传入其他值（非标量）时按默认值处理。
:::

::: info
`video` 从全部影片中随机抽取 1 部；`related` 从与 `video` 至少共享一个标签的其他影片中随机抽取，最多 `related` 条并打乱顺序，不包含当前视频本身。
:::

::: info
`video` 和 `related` 中每部影片的 `tags` 都是该影片的完整标签列表（不是只有命中的标签）。
:::

::: info
符合条件的候选不足时返回全部候选；`video` 没有标签或没有候选时 `related` 为空数组 `[]`。
:::

::: warning
`related` 限制在 1-20 之间，超出范围自动截断；非数字按 1 处理。
:::

::: warning
服务器内部异常统一返回 `{"code":500,"message":"服务器内部错误","data":null}`，详细错误仅记录在服务端日志中。
:::
