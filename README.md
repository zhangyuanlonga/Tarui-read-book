# Tauri + Vue 3

This template should help get you started developing with Tauri + Vue 3 in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/) + [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)

---

## 常用命令

```bash
# ============================================================
# macOS（桌面端）
# ============================================================

# 开发调试
npm run tauri dev

# 构建生产包
npm run tauri build

# 构建 dmg 安装包
npm run tauri build -- --bundle dmg

# 查看详细日志
npm run tauri dev -- --verbose


# ============================================================
# Linux（桌面端）
# ============================================================

# 开发调试（需在 Linux 系统上运行）
npm run tauri dev

# 构建生产包（deb / AppImage）
npm run tauri build

# 指定打包格式（deb / rpm / appimage）
npm run tauri build -- --bundles deb

# 注意：Linux 构建需要在 Linux 系统上执行，不支持交叉编译


# ============================================================
# Windows（桌面端）
# ============================================================

# 开发调试（需在 Windows 系统上运行）
npm run tauri dev

# 构建生产包（msi / exe）
npm run tauri build

# 指定打包格式
npm run tauri build -- --bundles msi

# 注意：Windows 构建建议在 Windows 系统上执行，
# Linux/macOS 上交叉编译 Windows 有限制，稳定性较低[citation:6]


# ============================================================
# Android
# ============================================================

# 首次初始化（仅一次）
npm run tauri android init

# 开发调试（真机/模拟器）
npm run tauri android dev

# 构建 APK
npm run tauri android build

# 构建 AAB（Google Play）
npm run tauri android build -- --bundle aab

# 查看连接的设备
adb devices

# 指定设备运行
npm run tauri android dev -- --device <设备ID>


# ============================================================
# iOS
# ============================================================

# 首次初始化（仅一次）
npm run tauri ios init

# 开发调试（需选模拟器）
npm run tauri ios dev

# 构建 IPA
npm run tauri ios build

# 在 Xcode 中打开
open src-tauri/gen/apple/tarui-book.xcodeproj

# 列出可用模拟器
xcrun simctl list devices


# ============================================================
# 全平台
# ============================================================

# 构建所有平台
npm run tauri build -- --all-targets

# 构建当前平台
npm run tauri build


# ============================================================
# 辅助命令
# ============================================================

# 查看 Tauri 版本
npm run tauri --version

# 查看 Rust 版本
rustc --version

# 清理 Rust 构建缓存
cd src-tauri && cargo clean && cd ..

# 清理 Xcode 缓存（iOS）
rm -rf ~/Library/Developer/Xcode/DerivedData

# 清理 Android 构建缓存
cd src-tauri/gen/android && ./gradlew clean && cd ../../..

# 更新 Tauri CLI
npm install -g @tauri-apps/cli@latest
```

---

## 构建产物位置

```bash
# macOS
src-tauri/target/release/bundle/dmg/

# Linux
src-tauri/target/release/bundle/deb/   # .deb 包
src-tauri/target/release/bundle/appimage/   # .AppImage

# Windows
src-tauri/target/release/bundle/msi/   # .msi 安装包

# Android APK
src-tauri/gen/android/app/build/outputs/apk/

# Android AAB
src-tauri/gen/android/app/build/outputs/bundle/

# iOS
src-tauri/gen/apple/build/
```

---

## 平台命令对照表

| 平台 | 初始化 | 开发运行 | 生产构建 |
|------|--------|---------|---------|
| macOS | 无需初始化 | `npm run tauri dev` | `npm run tauri build` |
| Linux | 无需初始化 | `npm run tauri dev` | `npm run tauri build` |
| Windows | 无需初始化 | `npm run tauri dev` | `npm run tauri build` |
| Android | `npm run tauri android init` | `npm run tauri android dev` | `npm run tauri android build` |
| iOS | `npm run tauri ios init` | `npm run tauri ios dev` | `npm run tauri ios build` |
| 全平台 | 分别初始化 | 分别运行 | `npm run tauri build -- --all-targets` |

---

## 项目结构

```
tarui-book/
├── src/                    # Vue 前端源码
│   ├── components/         # Vue 组件
│   ├── views/              # 页面视图
│   ├── stores/             # Pinia 状态管理
│   ├── App.vue             # 根组件
│   └── main.ts             # 入口文件
├── src-tauri/              # Rust 后端
│   ├── src/
│   │   ├── main.rs         # Rust 入口
│   │   └── lib.rs          # Rust 库
│   ├── Cargo.toml          # Rust 依赖配置
│   ├── tauri.conf.json     # Tauri 配置文件
│   └── gen/                # 各平台生成文件
│       ├── android/        # Android 项目
│       └── apple/          # iOS 项目
├── index.html
├── package.json
├── vite.config.ts
└── README.md
```
