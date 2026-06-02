# 致叶小叶 · 蜡笔小新主题专属网站 💛

一个为喜欢《蜡笔小新》的活泼女孩「叶小叶」定制的小网站。**只有一个 `index.html` 文件**（CSS 和 JS 都内联在里面），双击就能打开，零依赖、可离线、手机也好看。

## 目录结构

```
for-you-shinchan/
├── index.html    # 全部内容（结构 + 样式 + 脚本，单文件）
└── README.md     # 本说明
```

## 怎么改成你想要的

所有可改内容都在 `index.html` 底部 `<script>` 里的 `CONFIG` 区：

```js
const CONFIG = {
  herName: "叶小叶",            // 名字
  letter: "亲爱的小叶：\n\n...", // 情书内容，\n 是换行
  fortunes: [ "..." ],          // 今日运势随机句子
};
```

### 换照片

在 `index.html` 找到 `class="gallery"` 区域，把占位的：

```html
<div class="photo-ph">📸 照片 1</div>
```

换成你的图片（图片放进同目录）：

```html
<img src="你的照片.jpg" alt="我们的合照" />
```

### 背景音乐：队长《碎碎念》

网页已经接好背景音乐，会自动播放同目录下的「队长 - 碎碎念」音频，右上角 🎵 可开关，第一次点击页面时也会自动开始。

> 你下载的原文件是 `队长 - 碎碎念.mflac`，是 QQ 音乐的**加密格式**，浏览器无法直接播放，需要先解密成 `flac` 或 `mp3`：

**解密步骤（在你自己电脑浏览器里完成，文件不会上传）：**

1. 打开 Unlock Music 网页版：<https://demo.unlock-music.dev/>
2. 把 `C:\Users\Ricardo\Music\VipSongsDownload\队长 - 碎碎念.mflac` 拖进网页。
3. 等它解密好，点下载，得到一个 `队长 - 碎碎念.flac`（或 mp3）。
4. 把这个文件复制到本目录（`for-you-shinchan` 文件夹），文件名保持 **`队长 - 碎碎念`** 即可（`.flac` 或 `.mp3` 都支持）。

完成后双击 `index.html`，点一下页面就会开始放歌啦 🎵

> 想换别的歌：把音频放进目录，改 `index.html` 底部 `<audio>` 里的 `<source src="...">` 文件名即可。

## 内置彩蛋

- 全屏点击任意处会撒小爱心 💕
- 「屁屁舞」按钮会让小新跳舞
- 「撒爱心」按钮会爱心暴击
- 「今日运势」随机抽签
- 情书会自动逐字打出来（打字机效果）

## 上线（发给她看）

因为是单文件，上传特别方便：

- **GitHub Pages**：新建公开仓库 → 上传 `index.html` → Settings → Pages → 选 main 分支 /(root) → 得到 `https://用户名.github.io/仓库名/`
- 或把 `index.html` 拖到 [Netlify Drop](https://app.netlify.com/drop)

为活泼可爱的叶小叶定制 ✨
