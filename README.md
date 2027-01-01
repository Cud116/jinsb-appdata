# AppData · jinsb 源

## 这是什么
jinsb 的「源」是一个放在 web 服务器上的文件夹：里面是 `repo.json` + `packages/`。在 App 的 **Sources** 标签里填这个文件夹的网址，就能看到并开启里面的 tweak。

要点：**jinsb 用户源里的 tweak 只能是 JavaScript**（脚本跑在 SpringBoard 里），装不了 AppData 原来的 `.deb` 插件本体。所以这个源是把 AppData 的**核心能力用 jinsb 的 JS 接口重写**，不是原版 deb 的搬运。

## 要上传的目录
`public/` 整个目录就是要放到服务器上的东西：

```
public/
  repo.json                 # 源清单
  icon.png                  # 源的图标
  packages/
    com.fouadraheb.appdata.jinsb-1.0.json   # 这个 tweak 的脚本与设置
  icons/
    com.fouadraheb.appdata.jinsb.png
```

`AppDataSource/` 是可编辑的源工程（改完重新编译用），发布时用不着。

## 怎么发布（GitHub Pages）
1. 新建一个仓库，把 `public/` 里的内容放到仓库根目录。
2. 仓库 Settings → Pages → 选分支根目录，发布。
3. 得到地址形如 `https://<用户名>.github.io/<仓库>/`。
4. jinsb → Sources → 添加这个网址 → 打开 AppData 开关。

## 这版能做什么
- 长按任意 App 图标，菜单里出现 **AppData** 一项。
- 点它：读取该 App 的 bundle id、**数据容器路径**、App 包路径。
- 打开时把数据目录**复制到剪贴板**（可关），并可弹窗显示，窗内可再复制/关闭（可关）。
- 设置项三个开关：菜单显示、复制路径、弹窗显示。

拿到路径后交给 **Filza** 或「文件」App 打开，就能像原版一样翻 App 的数据目录。

## 限制（说清楚，别指望它能全搬）
- jinsb 用户源是 JS，原版 AppData 那一整套 UIKit 界面——改图标名、清缓存、卸载保数据、重置权限、容器组浏览——都依赖原生代码，**没法整体搬过来**；这版只保留「取用数据容器」这条最核心的能力。
- 菜单注入用的是 `SBIconView` 的 `setApplicationShortcutItems:` 和 `activateShortcut:withBundleIdentifier:forIconView:` 这套私有接口。iOS 27 上若名字有变，装了之后先看 **jinsb 的日志**里有没有 `setItems:` / `activate:` 之类的报错，再按需改。
- 弹窗依赖 jinsb 的 block 回调是否对用户源开放；若不可用会自动降级为「只复制路径 + 写日志」，不影响取路径。

## 调试
jinsb 以 `inject cmd` 启动，把 `js <代码>` 写进它的 `Documents/rl_cmd.txt`，就能在 SpringBoard 里直接试一段脚本、看结果。

## 来源
- AppData 原项目：https://github.com/FouadRaheb/AppData （Fouad Raheb，GPL 部分以原仓库许可为准）
- jinsb 与源格式：https://github.com/34306/jinsb
