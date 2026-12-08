# VerseScreen 协议网站

纯静态 HTML / CSS，无需安装依赖或构建。页面内容包括英文和简体中文的隐私政策、使用协议，支持手机、深色模式、章节目录及打印。不包含分析 SDK、外部字体、Cookie 或浏览器存储。

首页为英文应用介绍，展示应用图标、订阅页、Bible 阅读及首次设置中的真实插图素材。英文页面暂时隐藏中文切换入口，与 App 当前仅支持英文的状态一致；中文页面文件保留，方便后续启用。将生成器中的 `SHOW_CHINESE_SWITCH` 改为 `True` 并重新生成后可恢复切换入口。

首页图片为项目已有素材的 WebP 导出，保留透明背景；没有使用壁纸主题插画，也没有伪造应用截图。设备边框来自 App 自带的介绍插图。

- 运营者：YamiaoYan
- 联系邮箱：yanyamiao37@163.com
- 生效日期：2026-12-08
- 目标仓库：https://github.com/YanYaMiao37/versescreen-legal

## 上传和发布

1. 使用 YanYaMiao37 账号打开目标仓库。
2. 选择 **Add file → Upload files**。把本目录内的文件及目录放到仓库根目录，保留 `assets/`、`privacy/`、`terms/`、`zh/` 的层级。不要把整个 `legal-site` 外层文件夹上传进去，也不需要上传 App 项目。
3. `.nojekyll` 是空的隐藏文件。如果系统文件选择器没有显示它，可在 GitHub 中通过 **Add file → Create new file** 新建同名文件，内容填写一行注释后提交即可。
4. 提交到 `main` 后，进入 **Settings → Pages**。
5. Source 选择 **Deploy from a branch**，Branch 选择 **main**，目录选择 **/ (root)**，点击 **Save**。
6. 等待 Actions 中 Pages 部署任务成功。在 **Settings → Pages → Visit site** 检查实际地址。
7. 确认页面均可访问后，再更新 App 的 Privacy / Terms 链接，以及 App Store Connect 中的隐私政策 URL。

## 发布后的地址

- 首页：https://yanyamiao37.github.io/versescreen-legal/
- 中文首页：https://yanyamiao37.github.io/versescreen-legal/zh/
- 英文隐私政策：https://yanyamiao37.github.io/versescreen-legal/privacy/
- 英文使用协议：https://yanyamiao37.github.io/versescreen-legal/terms/
- 中文隐私政策：https://yanyamiao37.github.io/versescreen-legal/zh/privacy/
- 中文使用协议：https://yanyamiao37.github.io/versescreen-legal/zh/terms/

这些是预期发布地址，上传文件和开启 Pages 前不会自动生效。页面使用相对路径，兼容项目子路径；如果更换账号、仓库名或绑定域名，应同步修改 HTML 中的 canonical 和 hreflang 地址。

## 本地预览

在本目录运行：

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

浏览器打开 http://127.0.0.1:8765/ 。按 Ctrl+C 停止。

## 更新内容

在 VerseScreen 源码项目中，两份原始文档位于 `docs/上架文档/VerseScreen_Privacy_Policy.md` 和 `docs/上架文档/VerseScreen_Terms_of_Service.md`。

修改文档后，在 VerseScreen 项目根目录运行：

```bash
python3 tools/build-legal-site.py
```

生成器只使用 Python 标准库，生成的页面可直接部署。标题、生效日期、运营者与邮箱在生成器首页/页眉中也有展示；修改这些信息时需要同步更新生成器。把更新后的本目录内容上传到协议仓库即可重新发布。单独维护协议仓库时，也可直接编辑对应的 HTML 文件。

## 托管信息

隐私政策按 GitHub Pages 托管方式披露网页访问信息。根据 GitHub 官方说明，访问 Pages 网站时，GitHub 会出于安全目的记录和保存访问者 IP 地址：

- https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection
- https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement
