# 个人主页 · Personal Homepage

一个单页个人主页 / 简历站点，手写 HTML + CSS + 原生 JS，零依赖、零构建步骤。

**线上地址**：https://lang-up.github.io/

---

## 结构

```
.
├── index.html            # 页面结构（关于我 / 技能栈 / 联系方式）
├── assets/
│   ├── css/style.css     # 全部样式
│   ├── js/main.js        # 滚动渐显、导航高亮
│   └── favicon.svg       # 站点图标
├── .nojekyll             # 让 GitHub Pages 跳过 Jekyll 处理
└── README.md
```

## 本地预览

直接用浏览器打开 `index.html` 即可。或者起一个本地服务：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 修改指引

| 想改什么 | 改哪里 |
| --- | --- |
| 姓名、简介、角色 | `index.html` 中 `hero` 区块 |
| 关于我段落、个人信息 | `index.html` 中 `about` 区块 |
| 技能标签 | `index.html` 中 `skills` 区块，增删 `<li>` 即可 |
| 联系方式 / 社交链接 | `index.html` 中 `contact` 区块 |
| 配色、字体、间距 | `assets/css/style.css` 顶部 `:root` 变量 |

换成真人头像：把 `hero__visual` 里的 `.portrait` 内容替换为

```html
<img class="portrait" src="assets/avatar.jpg" alt="头像">
```

## 部署

仓库名必须是 `lang-up.github.io`，推送后自动发布：

```bash
git init
git add .
git commit -m "init: personal homepage"
git branch -M main
git remote add origin git@github.com:lang-up/lang-up.github.io.git
git push -u origin main
```

然后到仓库 **Settings → Pages**，Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`，保存后等 1–2 分钟即可访问。
