# DirMerge

把两个文件夹合并到一起的桌面小工具，附带文件夹搜索。支持 macOS、Windows 和 Linux，基于 Tauri 2（Rust + TypeScript）。

- [下载安装](#下载安装)
- [使用方式](#使用方式)
- [工作原理](#工作原理)
- [本地开发](#本地开发)
- [自动打包发版](#自动打包发版)

## 下载安装

到 [Releases](https://github.com/fuyaojiu/dirMerge/releases) 页面，按系统下载对应的文件：

| 系统 | 文件 |
| --- | --- |
| macOS（M 系列芯片） | `aarch64` 的 `.dmg` |
| macOS（Intel 芯片） | `x64` 的 `.dmg` |
| Windows（64 位） | `-setup.exe` 或 `.msi`，任选一个 |
| Debian / Ubuntu | `.deb` |
| Fedora / RHEL | `.rpm` |
| 其他 Linux（x64） | `.AppImage`，加上可执行权限后直接运行 |

安装包没有购买开发者证书签名，首次打开时系统会拦截。请确认文件是从本仓库下载的，再按下面的方法放行。

**macOS**：把应用拖进“应用程序”，打开一次，被拦截后到“系统设置 → 隐私与安全性”点“仍要打开”。也可以在终端执行：

```sh
xattr -dr com.apple.quarantine /Applications/DirMerge.app
```

**Windows**：出现 SmartScreen 提示时，点“更多信息 → 仍要运行”。

## 使用方式

### 合并文件夹

1. 选择“原始文件夹”。它是合并的目标，内容最终都会放到这里。
2. 选择“要合并的文件夹”。它是来源。
3. 选择操作方式，默认是**移动**：
   - **移动**：文件从来源转移到目标，来源里不再保留。
   - **复制**：来源保持不变。
4. 决定是否打开“生成重复文件”，默认关闭。
5. 点“开始合并”，完成后查看合并结果。

> [!WARNING]
> 合并没有撤销功能。第一次使用，或者数据很重要时，建议选“复制”，或先备份。

目标里已有的文件不会被覆盖。遇到同名内容时这样处理：

| 情况 | 关闭“生成重复文件” | 打开“生成重复文件” |
| --- | --- | --- |
| 同名文件 | 跳过，来源文件留在原处 | 放进目标中同级的 `重复文件` 目录 |
| 同名文件夹 | 递归合并里面的内容 | 同左 |
| 一边是文件，另一边是文件夹 | 跳过，记为“路径类型冲突” | 同左 |
| 符号链接等特殊文件 | 跳过 | 同左 |

“重复”只按**文件名**判断，不比较内容。两个同名但内容不同的文件，也会被当作重复文件。

例如，打开“生成重复文件”后合并：

```text
原始文件夹/            要合并的文件夹/          合并后的原始文件夹/
└── 照片/              └── 照片/                └── 照片/
    └── a.jpg              ├── a.jpg                ├── a.jpg        ← 原来的
                           └── b.jpg                ├── b.jpg        ← 新增
                                                    └── 重复文件/
                                                        └── a.jpg    ← 来源里的
```

如果 `重复文件` 里已经有 `a.jpg`，新文件会命名为 `a (1).jpg`，依此类推。

两个文件夹不能相同，也不能互相包含。

### 文件夹搜索

1. 选择要搜索的文件夹。
2. 输入关键词，按文件名或文件夹名匹配，不区分大小写。留空会列出全部内容。
3. 勾选要搜索的类型：文件、文件夹，或两者都要。
4. 点“开始搜索”，中途可以点“停止”，已找到的结果会保留。

结果最多显示 10,000 条。点表头可以排序，按住 Shift 再点其他表头可以叠加排序条件。每条结果可以“打开位置”或“删除”；“删除”会把它移到系统回收站，**点击后立即执行，不会再次确认**。

## 工作原理

### 整体结构

```text
界面（index.html、src/main.ts）
   │  invoke：发起合并、搜索等操作
   ▼
Rust 后端（src-tauri/src/lib.rs）── 读写文件系统
   │  emit：推送进度事件
   ▼
界面更新进度条，结束后显示报告
```

界面只负责交互和展示，文件操作都在 Rust 里完成。合并和搜索在后台线程中执行，不会卡住窗口。进度事件大约每 100 毫秒最多推送一次，避免文件很多时拖慢界面。

### 合并流程

1. **校验**：确认两个路径都是可访问的文件夹，解析出真实路径，再检查是否相同或互相包含。
2. **扫描**：统计来源里的条目数，用来计算进度。
3. **递归合并**：逐项检查目标中是否有同名内容，没有就转移，有就按上面的规则处理。
4. **清理**：移动模式下，删除来源中已经搬空的子文件夹。还有文件留下的子文件夹会保留，你选中的来源文件夹本身也会保留。
5. **报告**：汇总处理数量、重复文件和跳过的条目。

移动文件时先尝试直接重命名，同一磁盘内几乎不耗时。重命名失败时（例如跨磁盘），改为先复制，成功后再删除来源文件。

合并中途出错会立即停止，例如磁盘空间不足。**已经处理的文件不会回滚**，解决问题后可以重新合并。

### 搜索流程

先统计总条目数，再递归匹配名称。没有权限读取的内容，搜索阶段会跳过并计数。文件夹的大小只在它匹配时才计算，符号链接指向的文件夹不会进入。

## 本地开发

需要先安装：

- [Node.js](https://nodejs.org/) LTS
- [Rust](https://rustup.rs/) stable
- 所在系统的 [Tauri 依赖](https://v2.tauri.app/start/prerequisites/)

```sh
npm install
npm run tauri dev      # 启动开发版
npm run tauri build    # 打包当前系统的安装包
```

运行后端测试（需要先构建一次前端）：

```sh
npm run build
cd src-tauri && cargo test
```

## 自动打包发版

配置在 [`.github/workflows/release.yml`](.github/workflows/release.yml)，由 GitHub Actions 执行，不需要额外配置密钥。

### 发布新版本

在 `main` 分支上，确认改动都已提交，然后执行：

```sh
npm version patch
git push --follow-tags
```

第一条命令会更新 `package.json` 和 `package-lock.json` 里的版本号，创建一个提交，并打上对应的 tag。第二条把提交和 tag 一起推送，触发发版。

版本号按改动大小选择：

| 命令 | 用途 | 示例 |
| --- | --- | --- |
| `npm version patch` | 修复问题 | 0.1.0 → 0.1.1 |
| `npm version minor` | 新增功能 | 0.1.0 → 0.2.0 |
| `npm version major` | 不兼容的改动 | 0.1.0 → 1.0.0 |

如果想直接发布 `package.json` 里现有的版本（例如首个版本 0.1.0），只打 tag 即可：

```sh
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0
```

进度在 [Actions](https://github.com/fuyaojiu/dirMerge/actions) 页面查看，完成后安装包会出现在 [Releases](https://github.com/fuyaojiu/dirMerge/releases) 页面。

### 只打包，不发版

想先确认能否打包时，打开 Actions → Release → Run workflow，选择一个分支运行。安装包会放在这次运行页面底部的 Artifacts 里，不会创建 Release。

### 发版流程的工作原理

```text
推送 v* tag
   ▼
prepare   检查版本号 → 构建前端 → 运行 Rust 测试 → 创建 Release 草稿
   ▼
build     四个任务并行打包，各自上传到草稿
          macOS Apple Silicon / macOS Intel / Windows x64 / Linux x64
   ▼
publish   全部成功后，把草稿公开为最新版本
```

- **版本号只有一处**：`package.json`。`tauri.conf.json` 直接引用它，所以应用和安装包的版本始终一致。`src-tauri/Cargo.toml` 里的版本号不影响发版，不用修改。
- **先检查再打包**：tag 与 `package.json` 版本不一致，或测试不通过，流程会直接停止。
- **先草稿后公开**：任何一个平台打包失败，Release 都会停在草稿状态，用户不会看到缺少安装包的版本。
- **更新说明自动生成**：由 GitHub 根据两个版本之间的变化生成，发布后可以在 Releases 页面修改。
- **权限**：使用 GitHub 自动提供的 `GITHUB_TOKEN`，只在这次运行中有效。

tag 只支持 `v1.2.3` 这种格式，不支持 `v1.2.3-beta.1`，因为 Windows 的 `.msi` 不接受这类版本号。

### 发版失败怎么办

- **网络等临时问题**：在这次运行的页面点“Re-run failed jobs”，已成功的平台不用重新打包。
- **代码或配置有问题**：修复并提交后，重新执行 `npm version patch` 和 `git push --follow-tags`，发布一个新版本。失败版本留下的草稿可以在 Releases 页面删除。

### 关于签名

目前 macOS 使用临时签名（`signingIdentity: "-"`），Windows 没有签名，所以首次打开会被系统拦截。要去掉提示，需要购买 Apple 开发者账号和 Windows 代码签名证书，再按 Tauri 的 [macOS](https://v2.tauri.app/distribute/sign/macos/) 和 [Windows](https://v2.tauri.app/distribute/sign/windows/) 签名文档，把证书配置到仓库的 Secrets。
