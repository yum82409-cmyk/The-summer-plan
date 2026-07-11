# GitHub 仓库建议结构

下面这套结构适合你的 STM32 项目做“作品集 + 复盘”用途。

```text
STM32-Cat-Dance/
├── README.md
├── GITHUB_STRUCTURE.md
├── docs/
│   ├── hardware-setup.md
│   ├── debug-notes.md
│   ├── wiring-diagram.png
│   └── project-screenshot.png
├── notes/
│   └── learning-log.md
├── source/
│   ├── Hardware/
│   ├── Library/
│   ├── Start/
│   └── User/
└── assets/
    ├── images/
    └── diagrams/
```

## 各目录用途

### `README.md`
仓库首页说明，放项目简介、功能、接线、效果展示和复盘总结。

### `docs/`
放正式文档。
- `hardware-setup.md`：接线说明
- `debug-notes.md`：调试记录
- 图片文件：硬件接线图、运行截图

### `notes/`
放学习过程和阶段性思考，偏个人记录。

### `source/`
放源码。  
如果你愿意，也可以直接保留 Keil 工程原始目录结构。

### `assets/`
放 README 和文档里引用的素材图。

## 推荐上传策略

1. 先确保 `README.md` 在仓库根目录
2. 再把接线图、截图放到 `assets/images/` 或 `docs/`
3. 调试过程写到 `docs/debug-notes.md`
4. 如果后面还有新的小项目，就继续沿用这套结构

