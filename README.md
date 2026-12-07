# Resume — 郭健 (Guo Jian)

**Senior Mobile & Cross-Platform Engineer (React Native · Android · HarmonyOS · AOSP)**  
**高级移动端 / 跨平台开发工程师（React Native · Android · HarmonyOS · AOSP）**

---

## Project Structure / 目录结构

```text
.
├── .gitignore
├── .nojekyll            # Disable Jekyll processing on GitHub Pages
├── README.md
├── index.html           # Auto-redirects to /zh/ or /en/ by browser language
├── assets/
│   └── resume.css       # Shared screen & @media print A4 stylesheet
├── zh/
│   ├── index.html       # Chinese print-ready HTML (/zh/)
│   └── resume.md        # Chinese Markdown source
└── en/
    ├── index.html       # English print-ready HTML (/en/)
    └── resume.md        # English Markdown source
```

## Quick Links / 快速访问

| Language | Markdown | Print-ready HTML | GitHub Pages Path |
| --- | --- | --- | --- |
| 中文 | [zh/resume.md](./zh/resume.md) | [zh/index.html](./zh/index.html) | `/zh/` |
| English | [en/resume.md](./en/resume.md) | [en/index.html](./en/index.html) | `/en/` |
| Auto | — | [index.html](./index.html) | `/` |

---

## Export to PDF / 导出 PDF

1. Open `zh/index.html` or `en/index.html` in Chrome, Edge, or Safari (or visit the GitHub Pages URL).
2. Click **打印 / 导出 PDF** (**Print / Export PDF**) in the top bar, or press `Cmd + P` / `Ctrl + P`.
3. Recommended print settings:
   - **Destination**: Save as PDF
   - **Paper size**: A4
   - **Headers and footers**: Unchecked / 取消勾选
   - **Background graphics**: Checked / 勾选（保留技术标签配色）

---

## GitHub Pages Deployment / 在线预览部署

1. Push this repository to `main`.
2. In **Settings → Pages**, set **Source** to **Deploy from a branch** (`main` / `/ (root)`).
3. Your live resume will be available at:
   - `https://janegwaww.github.io/resume/` *(auto-detects browser language)*
   - `https://janegwaww.github.io/resume/zh/` *(Chinese)*
   - `https://janegwaww.github.io/resume/en/` *(English)*
