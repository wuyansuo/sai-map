# sai-map

Concrete Core 的自由相机版本，可在浏览器中查看。

## 操作

- 左键拖动环视，右键拖动平移
- 滚轮推进和拉远，Alt 加拖动绕中央塔旋转
- WASD 飞行，Q/E 升降，Shift 加速
- 按钮切换昼夜或重置视角

开场约 16 秒后进入自由视角。需要支持 WebGL 2 的浏览器。

## 发布到 GitHub Pages

将此目录中的文件上传到仓库根目录。在仓库 Settings → Pages 中，将 Build and deployment 的 Source 设为 Deploy from a branch，选择 main 和 / (root)。

## 源码与许可

source/ 保存对应的 TypeScript 源码及构建配置。进入该目录后运行 npm install 和 npm run dev 可开发，npm run build 可重新构建。

原项目 https://github.com/kuik82281-arch/concrete-core

原项目及修改版本采用 AGPL-3.0-or-later，见 LICENSE。
