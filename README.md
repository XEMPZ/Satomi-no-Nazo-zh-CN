> **项目已迁移至 [PS1 两作简体中文汉化合集](https://github.com/XEMPZ/PS1-Satomi-AncientRoman-zh-CN)。**
> 最新统一发布包：[合集 Releases](https://github.com/XEMPZ/PS1-Satomi-AncientRoman-zh-CN/releases/tag/r10-v13-experimental-mitnc)。本仓库仅保留原有版本与历史资料。

# 里见之谜（SLPS-00613）简体中文实验版 r10

这是爱好者实验性质的 PS1 汉化补丁，非官方发行，未完整通关、仍有漏译和显示问题。请自行准备与校验值一致的日版原盘。仓库不提供游戏镜像、BIOS、原始音轨或原始资源包。

## 应用补丁

安装 Python 3.11+ 和 xdelta3（命令在 PATH 中）。将两轨按原盘标准命名放在同一目录，然后运行：

```powershell
python apply_patch.py "原盘两轨文件夹"
```

脚本自动校验两轨与合并源 SHA-256，生成一个独立的 applied 文件夹，核验目标 SHA-256，不覆盖已有结果。加载 applied/satomi-cn-r10.cue（不要单独加载 BIN）。原始第二轨逐字节保留；无需另行下载游戏素材。

## 资料

- [详细攻略](guide/walkthrough.html)
- [工程交接](PROJECT_MAP.md)
- [已知问题](KNOWN_ISSUES.md)
- [r10验收记录](docs/r10-acceptance.md)
- [原生字幕研究交接](docs/native-subtitle-handoff.md)
- [开场对白试译](docs/opening-transcript-experimental.md)

原作知识产权归其原权利人；本项目仅含差分修改及自行产生的技术资料。对原有第三方工具、字体、原作数据不授予额外许可。

## 校验

| 内容 | SHA-256 |
|---|---|
| 原盘 Track 1 | 6fae755c9baf8266e838f37c2d990b2302a6decdd600f5c262538ffacd744ee8 |
| 原盘 Track 2 | 7d97afd3daa5ce8bb77adcdb1f88baff8f52f4b838d6c4570bdd0f9cfe9dd54b |
| 顺序拼接原盘 | 8815942a62d6c7d022cf0937fd3de9a2f9e7f0e35944b1730c05002ee30d1889 |
| r10 差分补丁 | 0ce3c674f7e6dfb286c95f295900111ac29a4df974b977184809ae3416decabf |
| r10 目标合并 BIN | c0594706a0e337f5cebd913fd2f9a96079838caed202f32f316a45ac01c0ae61 |

## 硬件测试

[MiSTer FPGA 短测](docs/mister-smoke-test.md)：实测冷启动至游戏标题通过，非完整通关或 Sony 原机验证。

## 源代码许可范围

项目有权许可的原创成果采用 [MITNC-1.0（MIT + NO CLAUDE）许可证](LICENSE)，适用范围及历史版本说明见 [LICENSE-SCOPE.md](LICENSE-SCOPE.md)。原作游戏、游戏画面、音视频、字体、外部项目及第三方资料仍归各自权利人；差分补丁和研究资料不代表原作授权。
