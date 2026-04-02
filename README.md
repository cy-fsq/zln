# 郑利娜个人主页

## 项目介绍

这是广东科学技术职业学院商学院商务数据分析与应用专业教师郑利娜的个人主页，采用科技风格设计，展示个人信息、技能、项目和联系方式。

## 技术栈

- **前端**：纯静态 HTML、CSS、JavaScript
- **样式**：自定义 CSS，科技风格设计
- **交互**：原生 JavaScript，包含粒子效果和滚动动画
- **部署**：GitHub + Cloudflare Pages

## 项目结构

```
├── index.html          # 主页面
├── css/
│   └── style.css       # 样式文件
├── js/
│   └── script.js       # JavaScript 交互效果
├── images/             # 图片文件夹
└── README.md           # 项目说明
```

## 部署步骤

### 1. 初始化 Git 仓库

```bash
# 初始化 git 仓库
git init

# 添加远程仓库
git remote add origin <your-github-repo-url>

# 添加文件
git add .

# 提交代码
git commit -m "Initial commit"

# 推送到 GitHub
git push -u origin main
```

### 2. 部署到 Cloudflare Pages

1. 登录 Cloudflare 账户
2. 导航到 "Pages"
3. 点击 "Create a project"
4. 选择 "Connect to Git"
5. 选择你的 GitHub 仓库
6. 配置构建设置：
   - 构建命令：`None`（纯静态网站不需要构建）
   - 构建输出目录：`/`（根目录）
7. 点击 "Save and Deploy"
8. 等待部署完成，获取部署 URL

## 功能特点

- **科技风格设计**：深色背景、蓝色渐变、粒子效果
- **响应式布局**：适配不同屏幕尺寸
- **交互动画**：平滑滚动、粒子浮动、悬停效果
- **内容模块**：个人信息、技能展示、项目案例、联系表单

## 自定义修改

1. **个人信息**：编辑 `index.html` 中的个人信息和联系方式
2. **技能和项目**：修改 `index.html` 中的技能卡片和项目卡片内容
3. **样式调整**：修改 `css/style.css` 中的颜色、字体和布局
4. **交互效果**：修改 `js/script.js` 中的动画参数和行为

## 预览

部署完成后，你可以通过 Cloudflare Pages 提供的 URL 访问个人主页。

## 联系方式

- 邮箱：lina.zheng@gdtech.edu.cn
- 电话：138****5678
- 地址：广东省珠海市金湾区广东科学技术职业学院