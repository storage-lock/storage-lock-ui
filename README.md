# storage-lock 管理界面

静态页面，每 3 秒读取一次 HTTP 管理接口并展示持有者、剩余租约和等待队列。

```bash
python3 -m http.server 8090 --bind 127.0.0.1
```

默认请求同源的 `/locks`。指向其他管理服务时使用 `index.html?api=http://host:8080/locks`。

## 无 CI 说明

本仓是纯静态页面（`index.html` 单文件，无构建步骤、无 `go.mod`/`package.json`、无依赖安装），
所以未配置 GitHub Actions workflow。改动的校验方式是手工两步：

1. **语法自检**：`python3 -c "import html.parser,sys; html.parser.HTMLParser().feed(open('index.html').read())"`
   不抛异常即 HTML 可解析；
2. **本地预览**：`python3 -m http.server 8090 --bind 127.0.0.1`，浏览器打开
   `http://127.0.0.1:8090/`，确认页面能取到 `/locks` 并渲染持有者 / 租约剩余 / 等待队列三块内容，
   以及 `index.html?api=http://host:8080/locks` 的跨源地址仍生效。

工作区覆盖率可用 `bash scripts/ci-coverage.sh` 复核：非 Go 仓中只有本仓显示「无 CI」，其余 Go 模块仓 102/102 均有 workflow。
