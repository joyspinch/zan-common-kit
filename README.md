# zan-common-kit

Zan 小游戏公共组件库（从《炸翻天》抽出），供同一工作区的十余款游戏共用：

| 文件 | 内容 |
|---|---|
| `G.zan` | 绘图门面 |
| `Ui.zan` | 即时模式 UI |
| `Fx.zan` | 粒子、飘字、震屏 |
| `Sfx.zan` | 程序化合成音效与配乐 |
| `Store.zan` | 存档 |
| `Snap.zan` | 窗口 / 离屏截图 |
| `Boot.zan` / `KitWin.zan` | 启动与窗口约定 |
| `Tr.zan` | 多语言运行时 |
| `Rng.zan` | 随机数 |

## 用法

游戏仓库与本仓库放在同一工作区：本仓库克隆到 `<工作区>/common/kit`，游戏在 `<工作区>/<游戏>`。游戏的 `build.sh` 把 `../common/kit` 作为额外源码目录传给 `zanc`。部分功能依赖同级的 `../common/platform`（仓库 `zan-common-platform`）。
