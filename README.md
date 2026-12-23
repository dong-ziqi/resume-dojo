# Resume Dojo

Bilingual résumé editor · 中文简历与英文 résumé，各自排版，独立保存。

**[在线体验](https://dong-ziqi.github.io/resume-dojo/)** · [下载项目](https://github.com/dong-ziqi/resume-dojo/archive/refs/heads/main.zip) · [更多作品](https://github.com/dong-ziqi)

英文版需要一段 Profile，中文版想多留一行项目经历。切换语言后，分区、文字和版式都能单独调整，返回时继续上一次编辑。

![Resume Dojo 操作预览](preview.png)

## 试着做一份双语简历

1. 打开「全文目录」，在教育背景下增加学校，填入专业、学位和起止年月。按需要显示 GPA 与排名。
2. 增加一段项目经历，点击右侧纸面修改文字。用对齐行把项目名、职责和日期排在同一行。
3. 切换到 English，按英文模板填写 Profile 和经历。中英文分别编辑，切换语言不会自动翻译或覆盖另一份草稿。
4. 在「页面布局」调整间距和边距，核对分页，再导出 PDF。

## 选择交付格式

| 用途 | 操作 |
| --- | --- |
| 投递 | 导出 PDF，或使用浏览器打印另存 |
| 换设备继续写 | 分别导出中英文 JSON 草稿，在目标浏览器中导入 |
| 继续精排 | 导出 LaTeX ZIP，上传到 Overleaf，使用 XeLaTeX 编译 |

## 本地使用

解压后双击 `index.html`，推荐桌面版 Chrome 或 Edge。应用、样式和导出依赖内嵌在 HTML 中，无需构建。`preview.png` 使用虚构资料，首次打开提供空白模板。

草稿保存在当前浏览器。清除站点数据、更换浏览器或移动本地文件前，请分别备份两种语言的草稿。照片、备份、PDF 和 LaTeX 压缩包应存放在仓库之外。

第三方组件包括 html2canvas、jsPDF、JSZip，相关声明随源文件保留。
