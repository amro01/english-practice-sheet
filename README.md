# 📝 English Practice Sheet Generator (英文四线格练习纸生成器)

一个简单、高效的工具，用于生成标准的英文四线格（四线三格）书写练习纸。支持生成 PDF，完美适配 A4 纸打印。

**Offering two modes for different needs:**
提供两种模式，满足不同需求：

| 特性 | 🌐 **Web 网页版** | 🚀 **Pro LaTeX 版** |
| :--- | :--- | :--- |
| **核心优势** | **即开即用**，无需安装任何软件 | **极致画质**，印刷级矢量线条 |
| **适合人群** | 家长、老师、不想折腾环境的用户 | 极客、对排版有完美要求的用户 |
| **输出格式** | 浏览器打印 -> 另存为 PDF | .tex 源码 -> 编译为 PDF |
| **字体支持** | 自动调用本地字体 (需先安装) | 需在源码中指定字体路径 |
| **难度** | ⭐ (有浏览器就行) | ⭐⭐ (需要 TeX 环境) |

## 📊 效果对比

![Web版 vs LaTeX版效果对比](https://amro01.github.io/english-practice-sheet/assets/demo.png)

---

## 🌐 方法一：使用 Web 网页版 (推荐)

👉 **[点击这里在线使用 (Live Demo)](https://amro01.github.io/english-practice-sheet/)**

1. 打开网页。
2. 在左侧输入单词（格式灵活，支持 `单词 中文` 或 `单词:中文`）。
3. 确保电脑上已安装 **衡水体 (HengShui)** 或其他手写字体（如果没有，网页会自动使用系统手写体，效果依然不错）。
4. 点击"打印 / 导出 PDF"，在打印设置中勾选 **"背景图形"**。
5. 另存为 PDF 或直接打印。

> **Note:** 网页版使用了高级 CSS 技术模拟印刷效果，但受限于浏览器渲染机制，屏幕上看到的细线可能会有锯齿，**请以最终打印/PDF效果为准，打印出来非常清晰。**

---

## 🚀 方法二：使用 LaTeX 版 (极致画质)

如果你追求**矢量级的锐利线条**和**完美的字距调整**，可以使用网页版生成 LaTeX 源码，然后本地编译。

### 准备工作
1. 安装 TeX 发行版 (推荐 **TeX Live 2024** 或 MiKTeX)。
2. 准备好英文字体文件 (如衡水体)。

### 关于字体
⚠️ **重要提示：** 
- 衡水体字体可能存在版权问题，本仓库不提供字体文件下载
- 用户需要自行搜索并下载合适的英文字体
- 推荐使用衡水体或其他英文字迹字体以获得最佳效果
- 如果没有合适字体，也可以使用系统默认字体

### 使用步骤
1. 打开 LaTeX 版网页。
2. 在"字体设置"输入框中修改字体路径，例如：
   ```
   \setmainfont{HengShui}[Path=C:/Windows/Fonts/, Extension={.ttf}]
   ```
   或
   ```
   \setmainfont{HengShui}[Path=/usr/share/fonts/, Extension={.ttf}]
   ```
3. 在左侧输入单词列表。
4. 点击"生成预览"查看 LaTeX 代码。
5. 点击"下载 .tex 文件"保存到本地。
6. 使用 XeLaTeX 或 LuaLaTeX 编译生成的 .tex 文件：
   ```bash
   xelatex ENG_practice20241122.tex
   ```

---

## 📁 项目结构

```
english-practice-sheet/
├── docs/                          # GitHub Pages 部署文件
│   ├── Words_latex.html          # LaTeX 代码生成器
│   └── Words_web.html            # 网页版直接生成
├── assets/                       # 资源文件
│   └── demo.png                  # 效果对比图
├── README.md                     # 项目说明
└── LICENSE                       # 开源协议
```

---

## 🛠️ 技术实现

- **Web 版**: 纯 HTML + CSS + JavaScript，使用 SVG 绘制四线格
- **LaTeX 版**: 使用 TikZ 包绘制精确的四线格，支持矢量输出

---

## 📄 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## ⭐ Star History

如果这个项目对你有帮助，请给个 Star 支持一下！