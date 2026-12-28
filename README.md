# 在线工具集合

一个托管在 GitHub Pages 上的纯静态「实用工具导航」站点。无需后端、无需构建，所有页面均为静态 HTML，打开即用。

## 体验地址

部署后访问：`https://<你的用户名>.github.io/`

（将 `<你的用户名>` 替换为你的 GitHub 账号名。若仓库名为 `chiangwanyi.github.io`，则地址即为 `https://chiangwanyi.github.io/`）

## 项目结构

```
.
├── index.html         # 首页：在线工具集合导航（卡片式入口）
├── srt-extract.html   # SRT / VTT 字幕文本提取（去时间轴，只留台词）
├── calculator.html    # 报销记账计算器（四则运算 + 人民币大写 + 历史记录）
├── clash-verge.html   # Clash Verge 全局扩展脚本生成器（优选 IP → vless+ws 节点）
├── teleprompter.html  # 简易提词器（口播稿平滑滚动、镜像翻转、字号/速度调节）
└── README.md
```

## 功能一览

### 🛠️ 首页（index.html）
- 基于 Vue 3 + Tailwind CSS（CDN 引入）的卡片式导航页
- 「点击卡片进入对应工具」的入口聚合页

### 📝 SRT 字幕文本提取（srt-extract.html）
- 上传 / 拖拽 `.srt`、`.vtt` 文件（支持多选合并），或直接粘贴字幕内容
- 自动识别 UTF-8 / GBK / UTF-16 编码
- 只保留台词文本：去掉序号行与 `00:00:01,000 --> 00:00:02,000` 时间轴行
- 可选清洗：去除 HTML / VTT 标签（`<i>`、`<font>`、`<v>` 等）、去除 ASS 特效标签（`{\an8}` 等）
- **合并相邻重复行**：处理滚动字幕中上一条末尾行在下一条重复出现的问题
- **按句合并为段落**：按句末标点拼接成整段，段间空一行；输出中英文按语言习惯自动决定是否加空格
- 显示字幕条数 / 字符数；一键复制、下载 TXT（以原字幕文件名命名），纯前端、文件不上传

### 🔢 报销记账计算器（calculator.html）
- 简易四则运算（加、减、乘、除、小数点）
- 实时显示计算表达式与结果
- **人民币大写**：结果自动转换为「壹贰叁…元角分」中文大写金额（财务报销友好）
- **计算历史**：保存最近 20 条记录，点击可恢复输入
- 键盘支持：数字 / 运算符直接输入，`Enter` 或 `=` 计算结果，`Backspace` 删除，`C` 清空
- 浮点数处理：结果四舍五入到 2 位小数，规避 `0.1 + 0.2` 类精度问题

### 🧩 Clash Verge 全局扩展脚本生成器（clash-verge.html）
- 填写节点域名（Host）、UUID、WS 路径、端口等基础参数
- **快捷录入**：把 CloudflareST 的测试结果整段粘贴进来，自动解析 IP / 下载速度 / 地区码
- 解析时可设置：这批 IP 的宽带标识（电信 / 移动 / 联通）、最低下载速度阈值、跳过速度为 0、跳过已存在的 IP
- **优选 IP 列表**：按速度降序插入，每行可单独编辑 IP / 宽带 / 备注 / 速度，可增删行、清空
- 生成 **Clash Verge 全局扩展脚本**：为每个 IP 输出一个 `vless + ws + tls` 节点，自动去重注入到 `proxies`，并把它们追加进名称含「节点选择」的代理组
- 附带自定义规则注入示例（`lucidtrading.com` 直连），并先去重同域规则再前置
- 节点名格式：`【优选·电信】202610291430 DEN 57.92 MB/s`（时间戳取生成时刻）
- 一键复制（含非 HTTPS 环境降级方案），纯前端、数据不上传

### 🎙️ 简易提词器（teleprompter.html）
- 在「编辑文稿」模式下输入或粘贴口播稿，点击「完成编辑」进入提词模式
- **平滑滚动**：按 `Space` 或点击「开始」开始/暂停，支持手动滚动后从当前位置继续；滚动到底部自动停止
- **回到顶部**：一键停止并重置滚动位置
- 实时调节滚动速度（1.0–3.0，粒度 0.1）与字号（24–120px）
- **镜像翻转**：水平镜像显示，适配分光镜式物理提词器
- 屏幕上方 1/3 处有绿色虚线视线参考线，便于保持镜头视线
- **标点自动换行**：识别中文和英文、全角与半角的分割标点（`，。；：！？、,.;:!?…` 等），在标点后自动换行；连续标点合并为一次换行，标点保留在行尾，小数（如 `3.14`）不会被拆开，原稿中的手动换行照常保留
- **本地持久化**：文稿内容、滚动速度、字号、镜像状态自动保存到浏览器 `localStorage`，刷新或下次打开自动恢复
- 纯前端、数据不上传

## 技术栈

- 纯静态 HTML / CSS / JavaScript
- Vue 3 与 Tailwind CSS **全部本地化**（`assets/` 目录），不依赖任何外部 CDN，国内访问无跨境请求、可离线使用
  - `assets/vue.global.prod.js`：Vue 3.5.44 生产版（取自 npmmirror）
  - `assets/tailwind.css`：用 Tailwind CLI 3.4.17 预编译并按现有页面裁剪后的静态样式（约 16 KB，替代原来的浏览器端 JIT 版 `cdn.tailwindcss.com`，省掉 ~400 KB 脚本和运行时编译）
- 计算器与脚本生成器为原生 JS / Vue 实现，均无第三方依赖
- 部署平台：[GitHub Pages](https://pages.github.com/)

### 改样式后如何重新生成 assets/tailwind.css

新增/修改 HTML 里的 Tailwind 类名后，需要重新编译一次（只需一次，产物提交进仓库）：

```bash
npx tailwindcss@3.4.17 -i /dev/stdin -o assets/tailwind.css --content "./*.html" --minify
# 输入内容为三行：@tailwind base; @tailwind components; @tailwind utilities;
```

或用临时 input.css：

```bash
printf '@tailwind base;\n@tailwind components;\n@tailwind utilities;\n' > /tmp/in.css
npx tailwindcss@3.4.17 -i /tmp/in.css -o assets/tailwind.css --content "./*.html" --minify
```

## 本地预览

由于是纯静态站点，任选一种方式即可：

**方式一：直接打开**
双击 `index.html` 用浏览器打开即可。

**方式二：本地起一个静态服务器**（推荐，避免个别浏览器对本地文件的限制）

```bash
# Python（任意版本均可）
python -m http.server 8000
# 然后访问 http://localhost:8000
```

```bash
# 或使用 Node
npx serve .
```

## 部署（GitHub Pages）

1. 将本仓库推送到 GitHub
2. 进入仓库 **Settings → Pages**
3. Source 选择 **Deploy from a branch**，Branch 选择 `main`（或你的默认分支），目录选 `/ (root)`
4. 保存后等待几分钟，即可得到访问地址

## 待办 / 可扩展

- [ ] 增加更多工具卡片（如：时间戳转换、JSON 格式化、Base64 编解码等）
- [ ] 计算历史持久化（当前仅保存在内存，刷新即丢失）
