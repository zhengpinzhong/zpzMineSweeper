# 扫雷 Minesweeper

经典 Windows 风格扫雷游戏，10×10 共 100 格，10 个地雷。

## 玩法

- **左键点击**：翻开格子
- **右键点击**：插旗/取消插旗（标记疑似地雷）
- **数字 1–8**：表示周围 8 格内地雷数量
- **空白格**：周围无地雷，会自动展开
- **目标**：翻开所有非地雷格子即获胜

## 运行方式

用浏览器直接打开 `index.html` 即可：

```bash
open index.html
```

或使用本地服务器：

```bash
npx serve .
```

## GitHub Pages 部署

1. 在 GitHub 创建新仓库（如 `zpzMineSweeper`）
2. 在本地执行：

```bash
git remote add origin https://github.com/你的用户名/zpzMineSweeper.git
git branch -M main
git push -u origin main
```

3. 仓库 **Settings → Pages** → Source 选 **Deploy from a branch**
4. Branch 选 `main`，Folder 选 `/ (root)`，保存
5. 几分钟后访问：`https://你的用户名.github.io/zpzMineSweeper/`

## 特性

- 首次点击必为安全格（若为地雷会自动交换）
- 经典 3D 凸起按钮风格
- 计时器与剩余地雷数显示
- 胜利/失败弹窗提示
