# 开源课程站

## 项目边界

- 仓库为 `Songhonglei/ai-agent-learning`。保留访客学习、可选 Supabase 和服务端问答。不要引入 Cowork SSO、企业 PostgreSQL 或双模式构建。
- 课程应用位于 `src/`、`server/` 和 `api/`，部署目标为 [Vercel 课程站](https://my-agent-learning.vercel.app/)。GitHub Pages 使用 `site/`、`coursePlatform/` 与 `coursePlatform-next/`，后两者只展示课坊产品介绍。
- 保留未提交的改动。开源站、课坊和 Cowork 分别管理依赖、测试、提交与发布。不要跨项目导入源码、配置或用户数据，也不要自动双向同步。

## 开发与验证

- 从 [README](README.zh-CN.md) 和目标代码开始。接续任务、核对状态或准备发布时，再看[当前记录](docs/CURRENT-STATE.md)及相关验收证据。
- 用 `npm ci` 安装锁定依赖，`npm run dev` 启动前端。文档改动检查链接与路径，展示页改动验证对应入口、资源和布局。
- 应用改动按影响运行 `npm run test:run`、`npm run test:server` 和 `npm run build`。关键交互使用 `npm run test:e2e`，完整回归使用 `npm run verify`。遵守仓库现有 CI 和部署流程。
- 维护知识检索为可选能力，见 [OpenViking 说明](OPENVIKING.md)。未配置时直接查本地资料。维护索引与网站助教隔离，不收录凭据、题库答案或学员记录。
