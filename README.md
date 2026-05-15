# luci-theme-3gforum

`luci-theme-3gforum` 是一个面向 OpenWrt 24.x / LuCI 的复古 3G 论坛风格主题。它基于现代 LuCI 主题目录结构，保留经典论坛时代的蓝灰渐变、紧凑信息布局和带有边框层次感的面板视觉。

## 预览

![LuCI 3G Forum 主题预览](docs/overview.png)

## 特性

- 适配 OpenWrt 24.x 的 LuCI 主题结构
- 复古蓝灰色渐变、描边和论坛式面板
- 覆盖 `openwrt.org` 官方主题的基础布局
- 包含登录页、页眉、页脚、桌面样式和移动端样式
- 可通过本地脚本打包为 `.ipk`

## 目录结构

```text
htdocs/luci-static/3gforum/       # 静态资源与 CSS
ucode/template/themes/3gforum/    # LuCI ucode 模板
root/etc/uci-defaults/            # 安装后主题注册脚本
scripts/build_ipk.py              # 本地 .ipk 打包脚本
```

## 在 OpenWrt feed 中使用

将本目录放到 LuCI feed 路径下，然后执行：

```sh
./scripts/feeds update -a
./scripts/feeds install luci-theme-3gforum
make menuconfig
```

在菜单中启用：

```text
LuCI -> Themes -> luci-theme-3gforum
```

安装后可在 LuCI 主题设置中切换到 `ThreeGForum`。

## 本地打包

仓库内提供了一个不依赖 OpenWrt buildroot 的本地打包脚本：

```sh
python scripts/build_ipk.py
```

默认产物会输出到 `dist/` 目录。也可以显式指定输出路径：

```sh
python scripts/build_ipk.py --out dist/luci-theme-3gforum.ipk
```

## GitHub Actions

仓库包含 GitHub Actions workflow，会在 push、pull request 或手动触发时运行本地打包脚本，并上传 `.ipk` 构建产物。
