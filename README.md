# 英文诗篇 3D 数字博物馆 · English Poetry 3D Museum

从「古诗文 3D 数字博物馆」中单独提取英文诗篇，独立建馆部署。

## 展品

- 第壹境 · 《水仙花》I Wandered Lonely as a Cloud — William Wordsworth
  - 入口：`works/daffodils.html`（英格兰湖区 Ullswater 万朵金黄水仙、碎金碧波、双天时氛围与中英双语研习之境）
  - 纹理：原馆 1024×1024 PNG 纹理已转 WebP 内嵌于 `works/textures/daffodils/textures.js`（base64），场景优先加载内嵌纹理、失败时回退 Canvas PBR；如需恢复 PNG 文件结构，把原 PNG 放回同目录即可，代码会自动回退到文件路径。

## 部署

GitHub Pages 静态部署：仓库根目录 `index.html` 为博物馆总展厅，`.nojekyll` 已包含。
后续新增英文诗篇时，将场景 HTML 放入 `works/`、纹理放入 `works/textures/<id>/`，并在 `index.html` 的 `EXHIBITIONS` 数组追加一条即可。
