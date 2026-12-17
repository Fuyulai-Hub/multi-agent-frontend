# multi-agent-frontend

多 Agent 协作系统（`Fuyulai-Hub/multi_agent`）的**前端运行面板**：纯静态页面，无框架、无构建工具、无 `package.json`，浏览器直接加载。

后端仓库：`https://github.com/Fuyulai-Hub/multi_agent`

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面骨架：运行流水线 / 经验库 / 自学习报告三个视图 + 模型配置弹窗 |
| `app.js` | 全部前端逻辑（原生 DOM + `fetch` 轮询，1.5s） |
| `style.css` | 样式 |

本仓库只有页面，**不含接口层**。接口由后端仓库的 `frontend/server.py` 提供（它进程内直接 `import mas.*`，脱离后端无法运行）。

## 用法

### 方式一：前后端分离（页面由本仓库提供）

在后端仓库根目录启动只提供 `/api/*` 的服务：

```bash
MAS_PANEL_ORIGINS="http://127.0.0.1:8001" \
  python frontend/server.py --port 8000 --no-static
```

再在本仓库根目录起一个静态宿主：

```bash
python -m http.server 8001 --bind 127.0.0.1
```

浏览器打开：

```text
http://127.0.0.1:8001/index.html?api=http://127.0.0.1:8000
```

`MAS_PANEL_ORIGINS` 必须显式列出前端宿主地址，否则跨源请求被 403 拒绝（失败关闭，默认只允许同源）。

### 方式二：由后端托管本仓库的页面

```bash
python frontend/server.py --port 8000 --dist <本仓库路径>
```

浏览器打开 `http://127.0.0.1:8000/`，接口同源，不需要 `?api=`。

## 查询参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `api` | 空串 = 同源 | 接口基址，如 `http://127.0.0.1:8000` |
| `static` | 空 | 后端可见的路径根。上传接口返回的是后端视角的绝对路径；前后端不同机时填后端上的项目根，如 `/home/ops/multi_agent` |

不要把 `localhost` 写死成默认值：局域网/手机访问时它指向访问者自己的机器。

## 访问令牌（重要限制）

页面**不会**携带面板令牌：`app.js` 只读 `api` 与 `static` 两个参数，既不读 URL 里的 `token`，`fetch` 也不带 `credentials`，所以拿不到后端 `/?token=...` 换发的 Cookie。

实测结论（后端启用 `MAS_PANEL_TOKEN` 时）：

- 分离模式（方式一）：页面所有 `/api/*` 请求返回 **401**，页面无法使用。
- 后端托管（方式二）：浏览器先打开 `http://127.0.0.1:8000/?token=<令牌>` 换取 Cookie 后正常工作。

需要令牌的部署请用方式二。

## 与后端仓库的关系

建库时三个文件取自后端仓库工作区的最新版，文本内容与 `frontend/` 下的同名文件一致；git 内统一按 LF 存储（后端仓库同样如此）。两边各有一份副本，本仓库不设自动同步。
