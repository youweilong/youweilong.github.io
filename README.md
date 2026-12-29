# 长征决策

《长征决策》是一款以红军长征为背景的网页互动策略游戏，也是软件工程课程项目。玩家沿长征路线经历 16 个历史关卡，通过选择行军方案管理兵力、粮草和士气，并在推进过程中解锁历史图鉴和成就。

**[在线试玩](https://youweilong.github.io/longmarch/)**

## 游戏玩法

- 选择难度，点击「开始行军」。
- 阅读关卡背景并选择行动。部分关卡包含小游戏，途中还会遇到随机事件。
- 使用战术锦囊应对困难。兵力、粮草或士气任一归零时，战役结束。
- 进度、成就和试玩反馈保存在当前浏览器。可以在同一浏览器里继续战役。

## 本地运行

项目使用 React、TypeScript 和 Vite。请使用 Node.js 22.12 或更高版本的 Node.js 22，或 Node.js 24。

在本地项目目录中，Windows 用户可双击 `Start-LongMarch.bat`，也可在 PowerShell 中运行：

```powershell
npm.cmd install
npm.cmd run dev -- --host 127.0.0.1
```

打开 [http://127.0.0.1:3000/](http://127.0.0.1:3000/)。依赖已安装时，可直接运行第二条命令。游戏运行无需配置 Gemini API 密钥。

## 构建与部署

```powershell
npm.cmd run build -- --base=/longmarch/
```

构建产物位于 `dist/`。此 GitHub Pages 仓库将构建产物发布到 `longmarch/`，站点首页会跳转到游戏。
