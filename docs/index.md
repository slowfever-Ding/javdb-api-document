---
layout: home

hero:
  name: "JavDB API"
  text: "轻量级、高性能的视频数据接口"
  tagline: 提供视频列表、搜索、标签统计和随机推荐接口
  image:
    src: https://cdn.jsdelivr.net/gh/slowfever-Ding/javdb-api-document@main/docs/logo.png
    alt: JavDB API
  actions:
    - theme: brand
      text: 快速开始
      link: /api/list
    - theme: alt
      text: GitHub
      link: https://github.com/slowfever-Ding/

features:
  - title: 视频列表
    details: 支持分页查询与按发行日期正序/倒序返回影片数据。

  - title: 视频搜索
    details: 支持番号、标题、标签模糊搜索，以及多标签精确筛选。

  - title: 标签统计
    details: 获取全部标签及影片数量，按数量降序排列。

  - title: 随机推荐
    details: 随机返回影片及同标签相关推荐。

  - title: JSON API
    details: 统一响应格式，前后端都可直接使用。

  - title: 高性能
    details: PDO 预处理 + MySQL 索引优化。
---