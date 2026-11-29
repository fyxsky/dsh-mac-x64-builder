# dsh-mac-x64-builder

在 GitHub 托管的 Intel Mac runner 上编译 DeepSeek Harness 的 macOS x86_64 产物。

- 源码运行时从 `deepseek-ai/deepseek-harness` 按 tag 克隆，本仓库只放流水线
- 产物以 release 形式发布，tag 与上游一致
- 本地更新器（`~/Documents/Github/dsh-upgrade/local/check-update.sh`）读取本仓库的 release
