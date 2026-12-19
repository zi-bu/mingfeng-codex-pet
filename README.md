# 明风 · Codex 桌宠

明风是个白发红瞳的猫耳小助手。等你回应时，他会合起双手歪歪头。遇到难题时，他会托着下巴思考，检查完再点点头。

**[下载明风桌宠 ZIP（2.91 MB）](https://raw.githubusercontent.com/zi-bu/mingfeng-codex-pet/main/dist/mingfeng-pet.zip)** · [查看完整动画](assets/all-states.gif) · [文件校验值](SHA256SUMS.txt)

| 挥手 | 眨眼与跳跃 | 视线跟随 |
| :---: | :---: | :---: |
| ![明风抬手打招呼](assets/waving.gif) | ![明风眨眼、跳起再落地](assets/idle-jump-idle.gif) | ![明风环顾四周](assets/look-loop.gif) |

## 安装

适用于支持本地自定义宠物的 Codex 桌面端。

1. 下载并解压 [mingfeng-pet.zip](dist/mingfeng-pet.zip?raw=true)，找到里面的 `mingfeng` 文件夹。
2. 把整个文件夹放入 Codex 数据目录下的 `pets` 文件夹。若已存在同名文件夹，请先备份。
3. 在 Codex 设置中打开宠物列表，刷新后选择「明风」并开启显示。

| 系统 | 安装后的文件夹位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\pets\mingfeng` |
| macOS | `~/.codex/pets/mingfeng` |

如果设置过 `CODEX_HOME`，请使用该目录下的 `pets/mingfeng`。若列表中没有出现明风，检查文件夹是否多嵌套了一层。

```text
pets/
└── mingfeng/
    ├── pet.json
    └── spritesheet.webp
```

## 动作与图集

明风有 9 组动作，包括待机、向右跑、向左跑、挥手、跳跃、失落、等待回应、思考和检查。图集还包含 16 个视线方向和 1 帧正面静止姿势。

[透明 WebP 图集](mingfeng/spritesheet.webp) 采用 v2 格式，共 8 列、11 行，尺寸为 1536 × 2288 像素。每格 192 × 208 像素。上方的 GIF 由图集逐帧导出，浅蓝色底仅用于预览。

本项目为非官方桌宠，使用 AI 辅助制作。
