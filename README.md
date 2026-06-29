# 西安建筑科技大学华清学院高考志愿填报助手

这是一个纯静态网页项目，可直接部署到 GitHub Pages。

## 项目文件

- `index.html`：网站入口
- `assets/css/style.css`：页面样式
- `assets/js/app.js`：核心数据和交互逻辑
- `_shared/js/echarts.min.js`：图表库
- `.nojekyll`：防止 GitHub Pages 忽略 `_shared` 目录

## GitHub Pages 部署

1. 在 GitHub 新建仓库，例如 `huaqing-volunteer-helper`。
2. 将本文件夹内的所有文件上传到仓库根目录。
3. 进入仓库 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择：
   - Source：`Deploy from a branch`
   - Branch：`main`
   - Folder：`/ (root)`
5. 保存后等待 1-3 分钟，GitHub 会生成访问地址。

## 本地预览

可以直接双击 `index.html` 打开，也可以在当前目录运行：

```bash
python -m http.server 8080
```

然后访问：

```text
http://localhost:8080/index.html
```

## 数据说明

本工具仅供志愿填报参考，不构成填报建议。2024年、2025年录取数据以西安建筑科技大学华清学院招生官网为准，一分一段表以陕西省教育考试院发布为准。
