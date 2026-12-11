# 🎄 Christmas Tree · v17.6

一棵会呼吸的 3D 粒子圣诞树。纯前端单文件，零依赖、零构建、离线可用。

## 效果

- 约 4000 个粒子组成的螺旋灯串 + 针叶体积，实时 3D 透视投影
- 顶点金色五角星：呼吸脉动 + 8 道旋转光芒
- 动态极光夜空、飘雪、地面雪光、柔光 bloom
- 交互：拖动旋转 / 滚轮（双指）缩放 / 点击撒出一把雪花 / 双击复位
- 右下角拍立得照片：**点击即可放大细看**，大图点击空白处或按 ESC 关闭
- 树身挂满 3D 头像吊饰：人像抠图 + 金色描边 + 厚度层 + 球面明暗 + 摆动挂绳
- 响应式适配桌面与手机，支持 `prefers-reduced-motion`

## 文件

```
index.html              # 页面（HTML + CSS + Canvas JS）
assets/photo-frame.jpg  # 拍立得小图 480×640
assets/photo.jpg        # 大图 1100×1467（点击放大时加载）
assets/head.webp        # 抠出的头像（400×550，透明底，底部渐隐）
```

## 换照片

把新照片覆盖 `assets/photo-frame.jpg` 与 `assets/photo.jpg`（建议 3:4 竖版），再改 `<figcaption>` 里的文字即可。

## 本地预览

直接用浏览器打开 `index.html` 即可，无需服务器。

## 部署（GitHub Pages）

1. 把本仓库推送到 GitHub
2. Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
3. 稍等片刻，访问 `https://<your-name>.github.io/christmas-tree-v17.6/`

## 定制

`index.html` 顶部的 `LIGHTS` / `NEEDLES` 是配色数组（RGB），`TREE_H`、`TREE_R` 控制树的尺寸比例，`state.auto` 控制自动旋转速度。

---

Merry Christmas ✨
