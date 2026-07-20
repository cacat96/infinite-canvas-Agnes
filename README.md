<p align="center">
  <img src="web/public/logo.svg" width="96" alt="infinite-canvas logo">
</p>

<h1 align="center">无限画布 - DZTV 修改版 (infinite-canvas Agnes)</h1>

<p align="center">
  基于 <a href="https://github.com/basketikun/infinite-canvas">basketikun/infinite-canvas</a> v0.9.0 适配 <a href="https://agnes-ai.com">Agnes AI</a> 视频/图片生成接口的修改版
</p>

<p align="center">
  <a href="https://github.com/cacat96/infinite-canvas-Agnes"><img src="https://img.shields.io/github/stars/cacat96/infinite-canvas-Agnes?style=flat-square&logo=github" alt="GitHub stars"></a>
  <a href="https://github.com/cacat96/infinite-canvas-Agnes/actions"><img src="https://img.shields.io/github/actions/workflow/status/cacat96/infinite-canvas-Agnes/deploy-pages.yml?style=flat-square&logo=githubactions&logoColor=white&label=deploy" alt="Build"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-f97316?style=flat-square" alt="License"></a>
</p>

> [!NOTE]
> 本仓库是 [basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas) 的修改版，基于上游 **v0.9.0**，在保留原有功能的基础上适配了 **Agnes AI** 的图片和视频生成接口。所有版权与原作者信息保留在代码中。

## 与上游的差异

相对于上游 v0.9.0，本仓库做了以下针对性修改：

### 1. Agnes AI 接口适配

新增 `isAgnesBaseUrl()` 工具函数（[use-config-store.ts](web/src/stores/use-config-store.ts)），当渠道的 `baseUrl` 包含 `agnes` 时自动走 Agnes AI 适配分支。

**图片生成**（[image.ts](web/src/services/api/image.ts)）
- 通过 `/images/generations` 端点调用 Agnes AI，替代上游 OpenAI 兼容的 `/images/generations`。
- **图生图参考图** 放在 `extra_body.image` 字段（base64 数组），而非 `image` 字段，并自动压缩到 1024px 边长以内。
- 文生图、图生图、参考图编辑、插件调用全部走适配分支。
- **图片反推（Image Question）** 改用 `/chat/completions` 端点（Agnes 不支持 OpenAI 的 `/responses`）。
- 503 服务繁忙自动指数退避重试。

**视频生成**（[video.ts](web/src/services/api/video.ts)）
- 通过 `POST /videos` 创建任务，通过 `GET /agnesapi?video_id={id}` 轮询状态。
- **帧数规则** 严格遵循 `8n + 1`（如 6 秒 → 24fps × 6s = 144 帧 → 取最近的 8n+1）。
- **分辨率** 根据 `size`（横/竖/方）和 `vquality`（如 720）自动计算 `width/height`。
- 限流（429）和 503 自动指数退避重试。

### 2. Vite 开发代理

[vite.config.ts](web/vite.config.ts) 新增了三个开发代理，解决 CORS 问题：

| 路径 | 目标 | 用途 |
| --- | --- | --- |
| `/api/ai` | `https://apihub.agnes-ai.com` | API 网关代理 |
| `/api/image-proxy` | `https://platform-outputs.agnes-ai.space` | 图片直链代理 |
| `/api/proxy` | `https://platform-outputs.agnes-ai.space` | 通用资源代理 |

> ⚠️ 注意：GitHub Pages 静态托管下代理不生效，生产环境部署需另行处理 CORS。

### 3. 图片存储代理回退

[image-storage.ts](web/src/services/image-storage.ts) 中获取外链图片时，新增三级回退策略：CORS 直连 → `/api/image-proxy` 代理 → `/api/proxy?url=` 通用代理。

### 4. GitHub Pages 部署

新增 [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml)：
- 推送到 `main` 分支自动触发构建。
- 使用 `VITE_BASE=/infinite-canvas-Agnes/` 编译，适配仓库子路径。
- [router.tsx](web/src/router.tsx) 改为 `createHashRouter` + `basename`，避免刷新页面 404。
- 开发端口固定为 **3005**。

### 5. 品牌标识

顶部导航 Logo 文字从「无限画布」改为「**无限画布-DZTV修改版**」。

## 快速开始

### 本地开发

```bash
git clone https://github.com/cacat96/infinite-canvas-Agnes.git
cd infinite-canvas-Agnes
cd web
npm install --legacy-peer-deps
npm run dev
```

打开 http://localhost:3005 ，进入右上角「配置」：

1. 新建一个渠道，`Base URL` 填写 Agnes AI 网关，例如：`https://apihub.agnes-ai.com/v1`
2. 填入 `API Key`
3. 在模型下拉框中按需添加模型：
   - 图片模型（如 `agnes-image-2.0-flash`）
   - 视频模型（如 `agnes-video-1.0`）

> 只要 `Base URL` 包含 `agnes`，代码会自动启用 Agnes AI 适配分支（`extra_body.image` 图生图、8n+1 帧视频、任务轮询等）。

### 部署到 GitHub Pages

1. Fork 本仓库。
2. 进入仓库 **Settings → Pages → Build and deployment**，Source 选择 **GitHub Actions**。
3. 后续每次推送到 `main` 分支都会自动构建并部署到 `https://<你的用户名>.github.io/infinite-canvas-Agnes/`。

> 由于 GitHub Pages 是纯静态托管，`vite.config.ts` 中配置的 dev 代理不会生效。若要让页面里直接调用 Agnes AI，请确保你的浏览器能直接访问 Agnes API，或在生产环境加上自己的 CORS 反向代理。

## 致谢

- [basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas) - 原项目，本仓库所有核心功能均来自上游。
- [Agnes AI](https://agnes-ai.com) - 提供图片/视频生成 API。

## 开源协议

本项目沿用上游的 GNU Affero General Public License v3.0，见 [LICENSE](LICENSE)。
