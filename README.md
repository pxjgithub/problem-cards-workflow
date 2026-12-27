# AI 研发工作台（自托管版）

AI 研发工作台的网页工具，可以部署在自己的服务器上。**问题卡**是工作台里的一个模块：把需求从发现、判断、方案、研发、验证、交付到关闭管起来。界面和交互与 Claude 里的版本完全一样，区别只在背后：

| | Claude 里的版本 | 自托管版 |
|---|---|---|
| AI | Claude 内置 | 服务器调用火山引擎方舟 Coding Plan（默认 `deepseek-v4.1-flash`），Key 只在服务器的 `.env` 里，不会发到浏览器 |
| 数据 | Claude 云端存储 | 服务器上的 `data/cards.json` 一个文件 |
| 登录 | Claude 账号 | 浏览器弹框输入账号密码（`APP_USER` / `APP_PASSWORD`） |

## 怎么用：问题卡主线，任务卡子流程

只有两种卡：**问题卡**（一个问题一张，从进来到关闭都是它）和**任务卡**（在问题卡的研发阶段拆出，是解决问题的手段；也可以不关联问题卡、独立存在）。

问题卡按「发现 → 判断 → 方案 → 研发 → 验证 → 交付 → 关闭」往下走；任务卡是问题卡研发阶段里拆出来的子流程，按「待处理 → 进行中 → 测试中 → 已完成」推进，全部验收后问题才进入验证。任务卡也可以不关联问题卡、独立存在。左侧菜单像邮箱文件夹一样平铺：问题卡下直接是 7 个阶段，任务卡下直接是 4 个状态。

打开工作台先到**首页 · 流转总览**：点阵画布上一块「问题卡生命周期」主流程——「发现 → 判断 → 方案 → 研发 → 验证 → 交付 → 关闭」横排，四类分支用灰线绕在外圈（判断「不做」→ 关闭、判断「转规则推动」→ 研发、方案「否定目标」→ 发现、验证「没填平」→ 发现）。「研发」和「验证」之间不画直连箭头，而是在研发下面挂一个虚线框的**任务卡生命周期**子流程：由研发拆出「待处理 → 进行中 → 测试中 → 已完成」，全部验收后从「已完成」绕回「验证」；任务卡也能独立新建。这样问题生命周期是主线，任务生命周期是研发阶段里的子流程，两张图各读各的又能看出衔接。图上只有一种亮色：已走过的边是亮色实线，正在推进的边是流动虚线，当前节点（任务进行中时会同时点亮「研发」和当前任务状态）带呼吸光晕；每个节点右上角是数量角标，下面一行是当前状态（如「2 张待拍板」「1 张该回量」「1 张待验收」「缺负责人」），点任意节点直接进入对应阶段的列表查看。配色跟随浅色 / 深色主题。桌面端自动缩放到刚好放下，手机端可左右滑动。模板在 `public/glow-flow.tpl.js`，数据在 `public/index.html` 里实时填充。

两类卡都可以手工新建：点左侧「问题卡」「任务卡」标题右边的 + 图标，在弹窗里填写内容后提交——问题卡进入「发现」，任务卡进入「待处理」。弹窗里问题卡写原话（问题名、来源选填），任务卡写要做的事（类型、验收用例、负责人、验收人选填）；配置了 AI 时，提交后会自动整理成问题陈述 / 任务说明和验收用例，整理结果可以手改，AI 自动触发失败也可以在卡片里点「AI 整理」。

问题卡按阶段往下走：

| 阶段 | 填什么 | 往下走的关口 |
|---|---|---|
| 发现 | 入口：来源、原始诉求原话；发现：谁、场景、目标、现状、差距（带数字）和数字来源、阻碍归因 | 都填齐，且没有以「推测：」开头的内容。「填了等于没填」的不算：只写「无」「待定」「暂无」「-」这类占位词的字段，现状、差距、数字来源里写「未知」「无法量化」「暂无数据」「待定」的，差距不带数字的；数字来源写「推算」「估计」这类说法、或 AI 留了核实方法而人只是删掉了「推测：」的，都要先写核实依据 |
| 判断 | 四问结论（痛不痛、多不多、能不能解决、划不划算）、价值、全周期成本、决定、谁拍板、理由；选「做」或「转规则推动」时同时定验收指标和目标值；AI 估的价值和成本带「推测：」，选「做」时要先核实（写依据）才能拍板 | 人选了决定并写了拍板人和理由；目标值必须带数字。「不做」直接关闭；「转规则推动」到「研发」拆规则落地的任务卡，再进「验证」回量。指标和目标值拍板后锁住 |
| 方案 | 选定方案、最小版本、原型链接、让用户走的真实任务、走通结果 | 用户走通了才能拆任务卡；「改细节」记入变更记录再走一遍；「否定目标」退回发现，目标和差距标成推测、原方案写进变更记录后清空 |
| 研发 | 任务卡：类型、内容、验收用例、负责人、交付批次、状态（待处理 / 进行中 / 测试中 / 已完成） | 本轮任务卡全部「已完成」，且负责人和验收用例都还在（事后把用例清空的卡不算完成；没填负责人不能开工，没写验收用例不能标测试中/已完成；负责人输入框会列出以前填过的人，按变更补的任务卡沿用本卡同类任务的负责人）。中途只改细节记一笔，再点「AI 按变更补任务」；目标本身变了点「目标变了，退回发现」 |
| 验证 | 测量日期、取数方式、结果（指标和目标值在判断时已定） | 测量日期必须是具体日期，结果要带数字；没到测量日期不能下结论；到期没回量的卡，打开页面会提醒，浏览器标签上显示张数。回量后由人选「差距抹平，进入交付」或「没抹平」：没抹平退回发现，现状、差距、阻碍标成推测，必须按回量结果重查；退回发现时旧的四问、价值、成本、指标和目标值一并清空，按新情况重新判断 |
| 交付 | 交付给谁、交付了什么、怎么交接的 | 两项都填了才能确认交付；确认后关闭这张卡（结果记为「已解决」）。重新打开会回到交付阶段 |

每张问题卡在详情面板里都保留一份**生命周期记录**：阶段走完时把该阶段的产出固化成一个只读块，退回、改细节时按轮次追加，旧内容不覆盖。判断块把「AI 建议」和「实际判断」并排展示（推荐、依据、三选项 / 决定、拍板人、理由、指标目标）；方案块记录选定方案、最小版本、原型、真实任务和走查结果；研发块记录本轮任务卡快照；验证块记录指标、测量日期、取数方式、回量结果和是否抹平；交付块记录交付给谁和交付内容；关闭块记录关闭结论、时间和说明。数据结构是卡片上的 `stages` 数组，当前阶段的可编辑字段仍照旧使用；老卡打开时会按现有字段和决定记录自动补出阶段块。

AI 只干活、不拍板：「AI 整理」把原话和变更记录里后来了解到的情况（发现、判断阶段可以「记一笔」访谈和查数）整理成发现，凭记录写出的字段不标推测、依据自动留在卡上；AI 写的数字会被机器对一遍，原话和记录里找不到（也不是由其中的数一步算出来）的退回推测；差距只并列了现状和目标两个数时，机器把差值算出来，由记录里的两个数相减得出的差距不算推测，数字来源写明两个数各自的出处；没把握的内容以「推测：」开头，核实后才能进判断。点「已核实」要写一句核实依据（问了谁、看了哪份数据），依据里查到的数没写进正文、或正文还是“推算”“估计”这类说法时会提醒，可以去改正文，也可以照样确认（会留下提醒记录）；依据显示在字段下并记进变更记录，退回发现重查时旧依据作废；人已核实的内容 AI 重新整理时保留；「AI 建议」里找不到出处的数字会自动标成「约」，回答四问，价值和成本用同一单位比出回本期，建议指标和目标值，列出拍板前要人确认的事，给出三个选项、推荐和依据，决定由人选（重新建议只覆盖 AI 上次写的，人改过的不动）；「AI 拆任务」按最小版本拆任务卡并建议交付批次，已有任务卡时只按变更补缺和返工，负责人由人定。AI 写的内容只在整段成功后才写进卡片：中途点「停止」、AI 出错、关掉页面，卡上原有内容都不动；AI 写完后 6 秒内可以撤销。每次往下走、退回、重新打开都自动记进变更记录，6 秒内可以撤销。依据里的条款号（如「第 7.3 条」）不当作数字核对。

旧版（打分排序）的卡打开时会自动迁移：原话里找不到的内容一律加上「推测：」，旧的指标、目标值、损失、绕行办法等写进变更记录，没上线的卡放回「发现」（要补来源和数字来源，推测要核实），已上线的放到「验证」，已结束的放到「已关闭」；旧的打分不再保留。

## 默认方案（以及为什么这么选）

- **单人使用，多设备同步**：数据存在服务器上，电脑、手机打开同一个地址看到的是同一份数据，页面每 5 秒自动同步一次。不做多账号。
- **存储用 JSON 文件**：卡片数量是几十到几百张，一个文件足够，备份就是复制这个文件，不需要装数据库。
- **服务器系统**：按 Linux（Ubuntu / Debian / CentOS 都可以）写。推荐 Docker 部署，不用 Docker 也可以直接用 Node.js 跑。
- **AI 服务**：默认火山引擎方舟 Coding Plan，走它兼容 Anthropic 的接口 `https://ark.cn-beijing.volces.com/api/coding`，模型 `deepseek-v4.1-flash`。国内服务器可以直连。也可以换成方舟上的其他模型，或者改回 Anthropic 官方，见「配置项」。

## 目录结构

```
problem-cards/
├── public/
│   ├── index.html        # 页面：AI 研发工作台（问题卡 + 任务卡，与 Claude 里的版本相同，只多引用了一个适配脚本）
│   └── claude-shim.js    # 适配层：把页面里的 AI / 存储调用转到本服务器的 /api
├── server.js             # 后端：静态文件、数据读写、AI 代理、登录
├── scripts/test-ai.mjs   # 检查 AI 服务能否调通：npm run test-ai
├── data/                 # 数据目录（cards.json 会自动生成）
├── .env.example          # 配置模板
├── Dockerfile
├── docker-compose.yml
└── deploy/
    ├── nginx.conf              # Nginx 反向代理示例
    └── problem-cards.service   # 不用 Docker 时的 systemd 示例
```

## 先在本地跑起来

需要 Node.js 22.9 或更新版本。

```bash
cd problem-cards
cp .env.example .env      # 填 AI_API_KEY，本地可以先不设密码
npm install
npm run test-ai           # 先确认 AI 能调通
npm start
```

打开 http://localhost:3000 。

`AI_API_KEY` 是火山引擎方舟控制台里 Coding Plan 的 API Key。不填也能用，只是三个 AI 按钮不会出现。

## 部署到云服务器

### 方式一：Docker（推荐）

服务器上装好 Docker 和 Docker Compose，然后：

```bash
# 1. 从 GitHub 拉代码到服务器（仓库是私有的，见下面「用 GitHub 管理和更新」）
cd /opt
git clone https://github.com/pxjgithub/problem-cards.git
cd problem-cards

# 2. 配置
cp .env.example .env
vi .env                   # 填 AI_API_KEY，一定要设置 APP_PASSWORD

# 3. 启动
docker compose up -d --build

# 查看日志
docker compose logs -f

# 检查 AI 能否调通
docker compose exec problem-cards node scripts/test-ai.mjs
```

默认只监听服务器本机的 3000 端口（`127.0.0.1:3000`），由 Nginx 对外，见下面「配域名和 HTTPS」。
如果只想先用 IP 访问试试，把 `docker-compose.yml` 里的 `"127.0.0.1:3000:3000"` 改成 `"3000:3000"`，再在云服务器的安全组里放行 3000 端口，然后访问 `http://服务器IP:3000`。

更新版本见下面「用 GitHub 管理和更新」。`data/` 目录和 `.env` 不在仓库里，更新不会覆盖它们。

### 方式二：直接用 Node.js

```bash
# 服务器上装 Node.js 22（Ubuntu 示例）
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs

cd /opt && git clone https://github.com/pxjgithub/problem-cards.git && cd problem-cards
cp .env.example .env && vi .env
npm ci --omit=dev
npm run test-ai           # 确认 AI 能调通
npm start                 # 先前台跑一下确认没问题
```

要让它常驻、开机自启，用 `deploy/problem-cards.service`：

```bash
sudo cp deploy/problem-cards.service /etc/systemd/system/
sudo chown -R www-data /opt/problem-cards/data
sudo systemctl daemon-reload
sudo systemctl enable --now problem-cards
sudo systemctl status problem-cards
```

## 用 GitHub 管理和更新

代码在私有仓库 https://github.com/pxjgithub/problem-cards 。`.env`（含 Key）和 `data/`（你的卡片）都在 `.gitignore` 里，不会被提交。

**服务器第一次拉取私有仓库**，任选一种：

- 用 GitHub 的 Personal Access Token：在 GitHub「Settings → Developer settings → Fine-grained tokens」建一个只对 problem-cards 有 Contents 读权限的 token，`git clone` 时用户名填 `pxjgithub`、密码填这个 token。可以执行 `git config --global credential.helper store` 让服务器记住。
- 或者用 Deploy Key：在服务器 `ssh-keygen -t ed25519`，把 `~/.ssh/id_ed25519.pub` 加到仓库「Settings → Deploy keys」，然后 `git clone git@github.com:pxjgithub/problem-cards.git`。

**之后每次更新**：

```bash
cd /opt/problem-cards
git pull
docker compose up -d --build      # Docker 部署
# 或者：npm ci --omit=dev && sudo systemctl restart problem-cards   # Node 直接部署
```

只改了 `public/index.html` 的更新，`git pull` 后刷新页面就生效（Docker 部署仍需 `up -d --build`，因为页面打包在镜像里）。

**自己改代码**：在电脑上 `git clone` 下来，改完 `git add . && git commit -m "说明" && git push`，再到服务器 `git pull`。

### 配域名和 HTTPS（Nginx）

```bash
sudo apt-get install -y nginx
sudo cp deploy/nginx.conf /etc/nginx/conf.d/problem-cards.conf
sudo vi /etc/nginx/conf.d/problem-cards.conf   # 把 cards.example.com 换成你的域名
sudo nginx -t && sudo systemctl reload nginx

# 免费 HTTPS 证书
sudo apt-get install -y certbot python3-certbot-nginx
sudo certbot --nginx -d 你的域名
```

域名要先解析到服务器 IP。国内服务器用域名访问需要先做 ICP 备案。

**一定要上 HTTPS**：登录用的是浏览器自带的账号密码框，走 HTTP 时密码是明文传输的。

## 配置项

| 变量 | 说明 | 默认 |
|---|---|---|
| `AI_BASE_URL` | AI 服务地址（兼容 Anthropic 接口）。留空表示用 Anthropic 官方 | `https://ark.cn-beijing.volces.com/api/coding` |
| `AI_API_KEY` | AI 服务的 Key，不填则没有 AI 按钮 | 空 |
| `AI_MODEL` | 模型名，可换成方舟 Coding Plan 支持的其他模型 | `deepseek-v4.1-flash` |
| `AI_EFFORT` | 思考力度，仅 Anthropic 官方有效 | `medium` |
| `AI_TEMPERATURE` | 采样温度，仅兼容服务（如方舟）有效；固定为 0 让同一张卡多次整理、建议的结论不来回变 | `0` |
| `APP_USER` | 登录账号 | `admin` |
| `APP_PASSWORD` | 登录密码，不填则不需要登录（只建议本地用） | 空 |
| `PORT` | 监听端口 | `3000` |
| `DATA_DIR` | 数据目录 | `./data`（Docker 里是 `/app/data`） |

## 数据和备份

- 所有卡片都在 `data/cards.json`。备份就是复制这个文件，恢复就是放回去再重启。
- 可以加一个每天的定时备份，例如 `crontab -e` 里加：
  `0 3 * * * cp /opt/problem-cards/data/cards.json /opt/backup/cards-$(date +\%F).json`
- 第一次打开时会自动放入 3 张「示例」问题卡（分别在发现、研发、关闭）和 3 张示例任务卡，看完可以删掉。
- 浏览器里也会缓存一份，服务器暂时连不上时改动先存在本地，页面左下角会提示。

## 常见问题

**「AI 整理 / AI 建议 / AI 拆任务」按钮不见了**：服务器没有读到 `AI_API_KEY`。检查 `.env`，改完要重启（Docker：`docker compose up -d`）。

**点 AI 按钮后提示没成功**：先跑 `npm run test-ai`（Docker 里是 `docker compose exec problem-cards node scripts/test-ai.mjs`）看具体报错。常见原因：Key 填错或过期、Coding Plan 额度用完、模型名写错。如果改用 Anthropic 官方，国内服务器通常直连不了，需要海外服务器或者配置出口代理：在 `.env` 里加 `HTTPS_PROXY=http://代理地址:端口` 和 `NODE_USE_ENV_PROXY=1`（需要 Node.js 22.21 或更新版本，Docker 镜像已满足）。

**AI 填写不是逐字出现，而是最后一下子出来**：Nginx 缓冲没关，确认配置里有 `proxy_buffering off;`。

**字体和 Claude 里看到的不一样**：页面从 Google Fonts 加载 Inter 和思源黑体，国内网络可能加载不到，会自动退回系统字体（苹方 / 微软雅黑），不影响使用。

**手机上怎么用**：浏览器打开你的域名即可，界面会自动切到手机布局。可以用浏览器的「添加到主屏幕」当 App 用。

## 安全提醒

- 公网部署必须设置 `APP_PASSWORD` 并开启 HTTPS。
- `.env` 里有 API Key，不要提交到代码仓库，也不要发给别人。如果 Key 曾经在聊天、截图里出现过，建议到方舟控制台重新生成一个。
