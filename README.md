# CatVideo Build Shell

本仓库是 **CatVideo（极光影视）的公开 CI 打包壳**，不包含应用源代码。

- 真实源码位于私有仓库 `CatVideo-src`，仅作者可见。
- 每次推送或手动触发时，GitHub Actions（macOS）通过授权令牌拉取私有源码，编译未签名 IPA，并发布到本仓库的 [Releases](../../releases)。
- 产物仅供 TrollStore 等侧载工具安装使用。

## 手动触发

Actions → **Build CatVideo Unsigned IPA** → Run workflow，可指定源码分支或 tag（默认 `main`）。
