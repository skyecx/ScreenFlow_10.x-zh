# ScreenFlow 10.5.2 汉化包使用说明

## 适用版本

本汉化包基于 `ScreenFlow 10.5.2` 制作。

建议仅用于：

- `ScreenFlow 10.x`
- 优先推荐 `10.5.2`

如果你的版本不是 `10.5.2`，仍可尝试，但不保证所有界面都完全匹配。

## 汉化包位置

本目录中的汉化资源位于：

- `ScreenFlow_10.5.2_汉化软件包/Contents/Resources/zh_CN.lproj`
- `ScreenFlow_10.5.2_汉化软件包/Contents/Resources/zh_Hans.lproj`

## 使用前准备

1. 先退出 `ScreenFlow`。
2. 打开应用程序目录：
   `/Applications/`
3. 找到：
   `ScreenFlow.app`
4. 右键 `ScreenFlow.app`，选择“显示包内容”。
5. 进入：
   `Contents/Resources/`

## 安装步骤

将本汉化包中的以下两个文件夹复制到 `ScreenFlow.app/Contents/Resources/` 中：

- `zh_CN.lproj`
- `zh_Hans.lproj`

如果系统提示是否替换同名文件夹，选择替换即可。

最终结构应为：

```text
/Applications/ScreenFlow.app/Contents/Resources/zh_CN.lproj
/Applications/ScreenFlow.app/Contents/Resources/zh_Hans.lproj
```

## 切换为中文

### 方法一：系统已优先使用简体中文

如果你的 macOS 语言顺序里，简体中文排在英文前面，重新打开 `ScreenFlow` 后通常会直接显示中文。

### 方法二：使用终端强制指定语言

打开“终端”，执行：

```bash
defaults write net.telestream.screenflow10 AppleLanguages '("zh-Hans","zh_CN")'
```

然后重新打开 `ScreenFlow`。

## 恢复英文

如果要恢复英文界面，可执行：

```bash
defaults delete net.telestream.screenflow10 AppleLanguages
```

然后重新打开 `ScreenFlow`。

如果还想彻底移除汉化文件，可删除：

- `/Applications/ScreenFlow.app/Contents/Resources/zh_CN.lproj`
- `/Applications/ScreenFlow.app/Contents/Resources/zh_Hans.lproj`

## 建议先备份

虽然本汉化包只添加中文语言资源，不修改授权数据，但仍建议在安装前自行备份原程序。

最简单的方法是先复制一份：

- `ScreenFlow.app`

或者至少备份：

- `ScreenFlow.app/Contents/Resources/`

## 已知说明

- 当前主菜单、欢迎页、录制入口、权限页等主要界面已支持中文。
- 个别运行时动态文本仍可能显示英文，这通常不是汉化包安装失败，而是程序内部有部分字符串并不来自 `.lproj` 资源。
- 本汉化包不会清除已激活状态；授权信息与本地化资源是分开的。

## 分发说明

如果你要分发给其他用户，建议直接发送整个目录：

- `ScreenFlow_10.5.2_汉化软件包`
- `使用说明.md`

这样对方只需要按本文步骤复制 `zh_CN.lproj` 和 `zh_Hans.lproj` 即可。
