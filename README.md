# 随机游戏按钮（Random Games）

一个纯静态的"随机游戏分发"页面：点击按钮随机打开一个游戏，本轮不重复，全部玩过后自动重新开始。
无需数据库、无需后端、无需登录。

## 功能

- 随机抽取，新标签页打开（不会被弹窗拦截）
- 本轮不重复，进度保存在浏览器 localStorage，刷新不丢失
- 抽完一轮自动重置
- 手机 / 电脑自适应
- 可选投稿入口、可选 Google Analytics 点击事件

## 如何添加 / 删除游戏

用记事本或 VS Code 打开 `index.html`，找到最上方的 `const RAW_LIST = [ ... ]`。

每行一个游戏，两种写法：

```js
const RAW_LIST = [
  "游戏名字|https://example.com/",
  "https://another-example.com/"   // 不写名字时，自动用域名作为名称
];
```

注意：

- 网址用英文双引号包起来，每行结尾加英文逗号 `,`
- 以 `//` 开头的行是注释，不会显示
- 增删游戏后，老访客会自动开始新一轮（缓存键随名单内容自动变化，无需手动改版本号）

## 如何接收投稿（可选）

1. 用飞书表单 / 腾讯问卷 / Web3Forms 建一个投稿表单；
2. 把表单链接填入 `index.html` 中的 `SUBMIT_URL`；
3. 收到投稿后人工检查链接，再按上面的格式加入名单。

## 如何统计访问（可选）

- 基础 PV/UV：Cloudflare Web Analytics 或百度统计；
- 若已接入 Google Analytics，每次点击会自动上报 `random_game_click` 事件。

## 部署到 Cloudflare Pages（推荐）

1. 在 GitHub 新建一个 **Public** 仓库（例如 `random-games`），把以下文件上传到仓库根目录（保持文件名，不要只传 index.html）：
   - `index.html`（主页，霓虹箱子风格，无外部图片依赖）
   - `about.html`、`privacy.html`、`creators.html`（底部链接的子页面）
2. 登录 Cloudflare 控制台 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**。
3. 授权并选择该仓库；构建设置：
   - Production branch：`main`（或 `master`）
   - Framework preset：`None`
   - Build command：留空
   - Build output directory：留空（或填 `/`）
4. 点击 **Save and Deploy**，等待约 1 分钟，得到 `xxx.pages.dev` 临时地址先验证。
5. 进入项目 **Custom domains** → 添加 `random.101games.cn`。
   因为域名也在同一个 Cloudflare 账号，DNS 记录和 HTTPS 证书会自动配置。
6. 以后更新：在 GitHub 网页编辑 `index.html` 并提交，Cloudflare Pages 会自动重新部署。

> 说明：本项目为纯静态页面，名单对所有访客可见（公开游戏站无影响）。
> 它不支持跨设备同步进度、自动审核投稿和全站点击量统计；如未来需要，再引入后端即可。
