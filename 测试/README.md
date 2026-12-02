# 隐藏天赋测试

纯静态单文件网页，无后端、无构建步骤、无第三方依赖。

## 本地预览

```bash
python -m http.server 8000
```

然后打开 `http://127.0.0.1:8000/`。

## 发布

- 构建命令：无
- 发布目录：项目根目录
- 入口文件：`index.html`
- 需要发布的文件：`index.html`
- 源文件：`隐藏天赋测试.html`（可选，内容相同）
- 依赖服务：无

所有 CSS、JavaScript、SVG 都内联在 HTML 中，不依赖外部字体、图片、接口或数据库。

## 部署平台

可放到 Netlify、Vercel、Cloudflare Pages、GitHub Pages 或任意静态文件服务器。
构建命令留空，输出目录填 `.` 或项目根目录即可。

## 说明

登录是纯前端数字门槛，不具备真正的安全防护；如果需要对内容做访问控制，需要使用平台级密码保护、Cloudflare Access 或服务端鉴权。
