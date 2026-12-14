# gba-build-toolchain

供 PokeBuiltinCheater 使用的 Windows x64 构建工具链，挂载在主项目的 `tools/` 目录。

## 快速开始

安装 Python 3.9 或更高版本。以默认的绿宝石为例，将 `bpee0.gba` 放在 PokeBuiltinCheater 根目录，然后在该目录执行：

```powershell
git submodule update --init
python build.py
```

构建成功后，项目根目录会生成 `bpee0_cheater.gba` 和 `bpee0_cheater.map`，不会修改原始的 `bpee0.gba`。其他目标和构建参数见主项目 README。本仓库不附带游戏 ROM 或存档。

如果 armips 启动时提示缺少 `msvcp140.dll` 或 `vcruntime140.dll`，请安装 Microsoft Visual C++ x64 运行库。

## 工具清单

| 目录 | 用途 |
| --- | --- |
| `devkitARM/` | 提供构建 GBA 代码所需的 ARM 编译器、汇编器和链接器 |
| `armips/` | 将编译后的代码写入目标 GBA 副本 |
