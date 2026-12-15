# 基于SpringBoot+Vue的校园技能交换平台设计与实现

**项目编号** `A-156`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-156，基于SpringBoot+Vue的校园技能交换平台设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个面向高校校园的技能交换平台，旨在为学生提供一个可信、便捷的线上技能交换社区。系统采用B/S架构，通过知识图谱推荐算法实现技能的智能匹配与推荐，促进校园内技能共享与协作学习。

为管理员提供换货、用户、Announcement、分类、Skill、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员（admin）**　系统管理与运维。
- **普通用户（user）**　校园学生，技能交换的主体。
- 管理系统角色（管理员、普通用户）。
- **分配菜单**　弹出树形菜单选择对话框，勾选要分配的菜单。
- **已分配菜单回显**　打开分配弹窗时自动勾选已有权限。
- 管理员可在角色管理页面为每个角色分配菜单权限，分配操作通过先删除再批量插入sys_role_menu记录实现，修改后用户重新登录即生效。

#### 核心功能

**首页数据统计（Dashboard）**

近7天/30天用户注册趋势（折线图）。近7天/30天订单趋势（折线图）。

- **搜索条件**　用户名、手机号、状态。

- **搜索条件**　技能名称、分类、发布者、审核状态。

- **搜索条件**　订单编号、用户、状态。

- **搜索条件**　评价者、被评价者、评分。

技能关系管理（相似、互补、先修）。

用户注册（用户名、密码、手机号、邮箱）。

编辑个人信息（昵称、专业、年级、简介等）。

发布技能（技能名称、分类、描述、熟练度、可交换时间、图片上传）。

- **数据可视化**　管理员首页集成6种ECharts图表（饼图、折线图、柱状图、仪表盘），直观展示平台运营数据。

- **展示列**　父分类ID / 分类名称 / 排序号 / 状态（0-禁用，1-正常） / 创建时间 / 更新时间。

系统通过ExchangeEvaluationMapper.selectByOrderIdAndEvaluatorId查询当前用户是否已评价。

前端根据返回的菜单列表动态渲染导航菜单，管理端使用侧边栏布局，用户端使用顶部导航栏布局。

管理员可在知识图谱管理页面可视化查看和管理技能分类之间的关联关系。基于ECharts的graph图表类型，以节点表示技能分类，以连线表示关联关系。

管理员添加/修改的关联关系直接影响知识图谱推荐算法的推荐结果，通过调整关系权重可以优化推荐效果。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

- **推荐算法**　基于知识图谱的协同过滤混合推荐。

**数据库表设计概要**

sys_role_menu - 角色菜单关联表。sys_user_role - 用户角色关联表。skill_relation - 技能关系表（知识图谱）。user_skill_tag - 用户想学技能标签表。

协同过滤推荐基于用户-技能矩阵，通过分析用户之间的技能相似度，找到与当前用户技能画像相似的其他用户，推荐这些相似用户发布的、当前用户未拥有的技能。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/02.jpg)

[![技能发布页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/03.jpg)
[![技能审核管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/04.jpg)

[![我的订单页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/05.jpg)
[![知识图谱管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/06.jpg)

[![技能推荐页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/07.jpg)
[![用户注册页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/08.jpg)

[![技能浏览页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/09.jpg)
[![管理员数据统计首页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-156/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-156」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
