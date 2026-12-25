# 庄园记忆档案馆

这是一个可部署到 Vercel 的初始网站项目。

## 当前功能
- 手机适配的 UID 查询页面
- UID 格式检查
- `/api/player` 查询接口框架
- 未配置真实数据源时明确提示，不伪造昵称

## 部署
1. 将整个项目文件上传到 GitHub 仓库根目录。
2. 在 Vercel 中导入该 GitHub 仓库并部署。
3. 真实数据源确认后，在 Vercel 项目 Settings → Environment Variables 中配置：
   - `IDV_HISTORY_API_URL`
   - `IDV_HISTORY_API_KEY`（若数据源需要）
4. 根据数据源真实返回格式调整 `api/player.js` 的字段映射。

## 重要
目前没有确认可公开调用、覆盖所有普通玩家的官方第五人格历史昵称 API。不要随意填入猜测的接口地址，也不要把 API 密钥写进前端 HTML 或公开仓库。只有取得合法且真实的数据源后，查询功能才能返回真实历史昵称。
