# 猫猫在家

实时陪伴型养猫。从小猫养起，按现实时间慢慢长大、变老（约 20 年）；超过一个月不出现猫会离家出走，之后有一半概率回来，超过三个月就不再回来。

线上地址：`https://shiyubeihai.github.io/mycats/`

## 手机上安装（PWA）

1. 用手机浏览器打开上面的网址（iPhone 用 Safari，安卓用 Chrome）
2. iPhone：分享 → 「添加到主屏幕」；安卓 Chrome：菜单 → 「安装应用」
3. 之后从主屏幕图标打开，全屏、无地址栏，断网也能打开
4. 第一次在手机上打开后：点「备份」→「导入备份」，把电脑上导出的 `catgame-….json` 选进来

## 更新

- 游戏本体正本：`~/Desktop/html/猫在家.html`，改完复制一份覆盖 `index.html`（两边逐字节一致）
- **改完 `index.html` 必须把 `sw.js` 里的 `VERSION` 加一**，否则手机上还是旧缓存
- 没改文件清缓存时，iPhone 可在「设置 → Safari → 高级 → 网站数据」里删掉本站，或在电脑上把 `VERSION` 加一后重新打开两次

## 文件

| 文件 | 作用 |
|---|---|
| `index.html` | 游戏本体（单文件，无外部依赖） |
| `manifest.json` | 应用名、图标、全屏设置 |
| `sw.js` | 离线缓存（页面先走网络，断网回退缓存；其余资源先走缓存） |
| `icons/` | 橘猫头像图标（192 / 512 / maskable / apple-touch / favicon） |
| `.nojekyll` | 让 GitHub Pages 原样发布 |
