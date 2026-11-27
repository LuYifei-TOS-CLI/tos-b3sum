# b3sum for TerraMaster TOS

使用 `b3sum` 生成和校验 BLAKE3 文件摘要。上游开发者为 The BLAKE3 Team，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-b3sum/releases)

在备份目录中生成文件的摘要清单，稍后在同一目录复核。

```sh
b3sum 备份.tar > 备份.BLAKE3
b3sum --check 备份.BLAKE3
```

## 隐私与来源

命令在 TNAS 上读取文件并计算摘要。示例把文件名和摘要保存到本地清单。

可以通过应用中心卸载命令。TOS 安装包使用 PkgForge 构建的双架构静态版，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [PkgForge 构建](https://github.com/pkgforge/builds/releases/tag/b3sum-1.8.7) [上游项目](https://github.com/BLAKE3-team/BLAKE3) · [对应上游源码](https://github.com/BLAKE3-team/BLAKE3)
