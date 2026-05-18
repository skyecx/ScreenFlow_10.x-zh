# ScreenFlow 10.x 中文汉化包

适用于 `ScreenFlow 10.x`，当前基于 `ScreenFlow 10.5.2` 整理。

本仓库只包含中文语言资源文件，仓库结构对应：

```text
Contents/Resources/zh_CN.lproj
Contents/Resources/zh_Hans.lproj
```

可直接用于覆盖 `ScreenFlow.app` 包内的资源目录。

## 适用版本

- 推荐：`ScreenFlow 10.5.2`
- 兼容尝试：`ScreenFlow 10.x`

如果你的版本不是 `10.5.2`，可以自行测试，但不保证所有界面完全匹配。

## 仓库内容

- `Contents/Resources/zh_CN.lproj`
- `Contents/Resources/zh_Hans.lproj`

这两套目录都是简体中文资源。

## 安装方法

1. 退出 `ScreenFlow`
2. 打开 `/Applications/`
3. 找到 `ScreenFlow.app`
4. 右键 `ScreenFlow.app`，选择“显示包内容”
5. 进入 `Contents/Resources/`
6. 将本仓库中的以下目录复制进去并替换：

- `zh_CN.lproj`
- `zh_Hans.lproj`

最终应为：

```text
/Applications/ScreenFlow.app/Contents/Resources/zh_CN.lproj
/Applications/ScreenFlow.app/Contents/Resources/zh_Hans.lproj
```

## 切换中文

如果你的 macOS 已将简体中文排在前面，通常重新打开 `ScreenFlow` 后就会自动显示中文。

如果没有自动切换，可在终端执行：

```bash
defaults write net.telestream.screenflow10 AppleLanguages '("zh-Hans","zh_CN")'
```

执行后重新打开 `ScreenFlow`。

## 恢复英文

如需恢复默认语言设置，可执行：

```bash
defaults delete net.telestream.screenflow10 AppleLanguages
```

然后重新打开 `ScreenFlow`。

如果还想彻底移除汉化文件，可删除：

- `/Applications/ScreenFlow.app/Contents/Resources/zh_CN.lproj`
- `/Applications/ScreenFlow.app/Contents/Resources/zh_Hans.lproj`

## 说明

- 本仓库只提供本地化资源，不包含程序本体
- 不修改授权数据
- 主菜单、欢迎页、录制入口、权限页等主要界面已支持中文
- 个别运行时动态文本仍可能显示英文，这通常是程序内部字符串未从 `.lproj` 资源读取

## 备份建议

安装前建议至少备份：

- `ScreenFlow.app`

或：

- `ScreenFlow.app/Contents/Resources/`

## License

本仓库仅整理中文资源文件，供学习、研究和个人使用。

请自行确认对 `ScreenFlow` 软件本体的使用方式符合原软件许可条款。
