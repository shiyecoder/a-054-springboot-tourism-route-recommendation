# 基于SpringBoot+Vue的个性化旅游路线推荐系统的设计与实现

**项目编号** `A-054`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-054，基于SpringBoot+Vue的个性化旅游路线推荐系统的设计与实现」。具体材料以回复为准。

## 项目简介

针对宁夏旅游推荐存在的"推荐粒度粗、个性化不足、新用户冷启动、路线规划不智能"等问题。

设计并实现一套基于 SpringBoot + Vue3 + MySQL 的前后端分离系统，覆盖宁夏全域景点。

（沙坡头、西夏王陵、贺兰山岩画、镇北堡西部影城、沙湖等），实现 基于多标签分类。

为管理员提供角色、用户、Announcement、线路、标签、轮播图等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 核心功能

**后台管理端**

- **首页**　5-7 个 ECharts 图表（用户增长、景点等级分布、标签分布饼图、路线发布趋势、推荐次数 Top、行为类型分布、热门景点 Top），一屏显示。
- **景点管理**　列表（分页/筛选/搜索）、新增（图片上传）、编辑、删除、绑定标签、启用禁用。
- **标签管理**　树形列表、新增、编辑、删除、启用禁用、排序。
- **路线管理**　列表、新增/编辑（绑定景点+按天分组+绑定标签，封面图上传）、发布/下架、删除。
- **公告管理**　列表、新增、编辑、删除、发布。
- **行为日志**　行为记录列表、操作日志。
- **个人信息**　修改昵称/手机/邮箱、修改密码、上传头像（同步右上角）。

**用户门户端（门户网站风格）**

- **首页**　Banner、热门景点、推荐路线、最新公告、宁夏旅游介绍卡片。
- **景点中心**　多标签筛选、等级筛选、地区筛选、关键字搜索、卡片列表、分页。
- **景点详情**　图片、介绍、票价、开放时间、地址、交通、标签、收藏、记录浏览行为。
- **路线推荐**　输入：天数/预算/出行方式/兴趣标签（标签从后台动态加载）→ 智能匹配并按匹配度排序展示。
- **路线详情**　卡片+时间轴展示每日行程、景点、时长、交通、费用、收藏、导出。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

- **时间格式**　全局统一 yyyy-MM-dd HH:mm:ss，前后端各提供 formatDate() 工具函数。

**推荐算法（简化工程实现）**

- 多标签匹配度 = 用户兴趣向量 ⨯ 景点标签向量（余弦相似度，TF-IDF 权重）。
- 路线匹配度 = Σ(景点匹配度) / 路线景点数 × 标签命中率。
- **过滤**　天数 ≥ 用户输入、预算 ≤ 用户输入、出行方式匹配、状态=已发布。
- **冷启动**　用户初次选择兴趣标签即可参与计算。

#### 可演示的业务场景

**验收标准**

项目可一键启动（mvn spring-boot:run + npm run dev）。数据库脚本可一键导入（init.sql）。全部菜单、按钮可正常操作，无 500/404。推荐能查询到后台已发布路线。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/01.jpg)
[![演示视频 00:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/02.jpg)

[![演示视频 00:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/03.jpg)
[![演示视频 00:40](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/04.jpg)

[![演示视频 00:56](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/05.jpg)
[![演示视频 01:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/06.jpg)

[![演示视频 01:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/07.jpg)
[![演示视频 01:21](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/08.jpg)

[![演示视频 01:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/09.jpg)
[![演示视频 01:50](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-054/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-054」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
