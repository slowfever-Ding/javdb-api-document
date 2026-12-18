# 标签列表 API

获取所有标签及对应视频数量。

## 请求地址

```http
GET /api/videos/tags/
```

## 请求参数

无

## 成功响应

```json
{
  "code": 200,
  "message": "成功",
  "data": [
    { "tag": "巨乳", "video_count": 1258 },
    { "tag": "人妻", "video_count": 1032 },
    { "tag": "制服", "video_count": 865 }
  ]
}
```

## 响应字段

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| code | int | 状态码 |
| message | string | 响应消息 |
| data | array/null | 标签对象数组；没有任何标签时为 `null` |

## 标签对象

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| tag | string | 标签名称 |
| video_count | int | 包含该标签的视频数量（不同番号数） |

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
返回的标签按 `video_count` 降序排列，数量相同时按标签名称升序排列。
:::

::: info
`video_count` 统计的是包含该标签的不同番号数量（`COUNT(DISTINCT code)`）。
:::

::: warning
服务器内部异常统一返回 `{"code":500,"message":"服务器内部错误","data":null}`，详细错误仅记录在服务端日志中。
:::
