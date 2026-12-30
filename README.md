# Lightweight Bookmarks · 网址收藏夹

轻量级网址收藏夹，下载一个 HTML 文件即可使用。支持卡片拖拽排序、浏览器本地保存和 Liquid Glass 切换动效。

**[下载 v1.5（HTML，约 101 KB）](https://github.com/yizhilks/Lightweight-Bookmarks/releases/download/v1.5/Lightweight.Bookmarks.html)** · [查看所有版本](https://github.com/yizhilks/Lightweight-Bookmarks/releases)

## 快速上手

1. 下载 `Lightweight.Bookmarks.html`，放到一个固定的文件夹，双击用浏览器打开。无需安装扩展或搭建服务器。
2. 在「添加收藏」中填写网站名称和网址，例如 `GitHub` 和 `github.com`。省略协议时，页面会自动补上 `https://`。
3. 按 **Enter** 或点击 **+ 添加**。新卡片会出现在「我的收藏」最前面。

## 整理常用网站

每张卡片显示网站图标、名称和网址。你可以把每天都要打开的网站拖到前排。

| 操作 | 使用方法 |
| --- | --- |
| 打开网站 | 点击卡片或网址，在新标签页打开 |
| 调整顺序 | 按住卡片空白处约 0.4 秒，拖到目标位置后松开，顺序自动保存 |
| 删除收藏 | 点击卡片上的「删除」，操作立即生效，没有撤销功能 |

## 书签保存在哪里？

添加、删除和排序都会自动保存到当前浏览器的本地存储（`localStorage`）。书签不会写回 HTML 文件，也不会自动同步到其他设备。

> [!IMPORTANT]
> **复制 HTML 文件不能备份书签。** 建议始终用同一个浏览器、同一个用户配置打开原路径下的文件。移动或重命名文件后，浏览器可能会显示空列表。遇到这种情况，可以先恢复原文件名和路径再打开。清除浏览器本地数据可能导致收藏丢失。

## 网络请求

页面从 [glass.goose.cc.cd](https://glass.goose.cc.cd/liquid-glass.js) 加载 Liquid Glass 脚本，用于在「名称」和「网址」之间切换。显示卡片时，浏览器还会向对应网站请求 `/favicon.ico`。离线时，切换动效和网站图标可能无法正常显示。
