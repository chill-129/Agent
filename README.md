# 网页小游戏集合

这是一个包含多个经典网页小游戏的在线游戏集合。

## 游戏列表

### 1. 贪吃蛇 (Snake Game)
- **文件**: [snake.html](snake.html)
- **玩法**: 控制蛇移动，吃到食物得分，撞墙或撞自己游戏结束
- **操作**:
  - 方向键 ↑ ↓ ← → 控制移动
  - 空格键 暂停/继续
  - 点击"开始游戏"按钮开始

### 2. 五子棋 (Gomoku)
- **文件**: [gomoku.html](gomoku.html)
- **玩法**: 双人对弈，黑方先行，五子连珠获胜
- **操作**:
  - 点击棋盘交叉点落子
  - 支持悔棋功能

## 运行方式

1. 使用Python启动本地服务器：
```bash
python -m http.server 8000
```

2. 在浏览器中打开：
- 贪吃蛇: http://localhost:8000/snake.html
- 五子棋: http://localhost:8000/gomoku.html

## 技术栈

- HTML5
- CSS3
- JavaScript (原生)

## 项目结构

```
game/
├── README.md      # 项目说明文档
├── snake.html     # 贪吃蛇游戏
└── gomoku.html    # 五子棋游戏
```

## 许可证

MIT License
