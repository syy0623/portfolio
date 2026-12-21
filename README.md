# 数据分析作品集 · Data Analytics Portfolio

一个**零后端**的静态作品集站点，把两个数据分析项目汇到一个可分享的链接下。

## 站点结构

```text
portfolio/
├── index.html                      # 首页：简介 + 两个项目卡片
├── it-support-analytics/
│   └── index.html                  # IT 服务台工单分析 —— 自包含 Plotly 交互看板
├── credit-card-fraud/
│   ├── index.html                  # 信用卡反欺诈 —— 项目主页（结果 / 方法 / 建议）
│   ├── report.html                 # 完整分析报告（Jupyter Notebook 导出）
│   └── assets/roc_pr_curves.png    # ROC / PR 曲线
├── assets/style.css                # 公共样式
├── .nojekyll                       # 关闭 GitHub Pages 的 Jekyll 处理
└── README.md
```

两个子页都是**自包含**静态页面，可离线打开，无需服务器或数据库。

## 本地预览

在项目根目录执行，然后浏览器访问 <http://localhost:8000/>：

```powershell
py -m http.server 8000
```

## 部署上线（二选一）

### 方式 A：GitHub Pages（推荐）

1. 在 GitHub 新建一个仓库（例如 `portfolio`），**不要**勾选初始化 README。
2. 在本目录执行：

```powershell
git init
git add .
git commit -m "feat: 数据分析作品集静态站点"
git branch -M main
git remote add origin https://github.com/<你的用户名>/portfolio.git
git push -u origin main
```

3. 打开仓库 **Settings → Pages**：
   - Source 选 `Deploy from a branch`；
   - Branch 选 `main`、目录选 `/ (root)`，保存。
4. 约 1 分钟后访问：`https://<你的用户名>.github.io/portfolio/`

> 想让地址更短（`https://<你的用户名>.github.io/`），可把仓库名设为 `<你的用户名>.github.io`。

### 方式 B：Cloudflare Pages / Vercel / Netlify

- 把仓库连到这些平台，构建命令留空、输出目录设为根目录（`/`）即可；推送后自动部署，并自带免费域名。
- 也可直接把本目录拖动到 Netlify 的 "Deploy manually" 上传。

## 自定义

- **名字**：编辑 `index.html`，把 `你的名字` 换成实际姓名（文件内已有注释标记）。
- **更新 IT 看板**：把源项目 `it-support-analytics/docs/index.html` 复制覆盖到 `it-support-analytics/index.html`。
- **更新反欺诈报告**：在 notebook 所在目录执行

```powershell
py -m nbconvert --to html --embed-images --output-dir "<本目录>\credit-card-fraud" --output report "fraud_analysis.ipynb"
```

## 数据声明

- IT 服务台项目使用**合成数据**（seed = 42，可复现），不含任何真实企业或个人数据。
- 信用卡反欺诈项目使用**公开脱敏数据集**，结论仅代表该数据集场景。
