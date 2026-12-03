# IELTS Study 精读工作台
独立静态网页，不修改 ZYZ 源站，不复制题库内容。打开 index.html 即可使用；浏览器本机存储，JSON 备份可迁移。支持原项目生成的 HTML（#passage-content / #question-content），也支持手动粘贴或 TXT。原始题目仅提取文字，复杂图表和答题交互不保留。原网站继续负责机考训练。

## iPad 使用
1. 在 Safari 使用原站完成阅读题。若有原始 HTML 文件，在工具中选择文件；否则复制正文和题目到工具。
2. 点击打印 / 导出 PDF。iPad Safari 打印预览中双指放大，点分享，存储到文件或导入 Goodnotes。也可使用系统分享菜单中的打印功能（不同版本操作略有差异）。
3. PDF 适合 Apple Pencil 手写。网页内可打字批注。
4. 每次迁移设备前导出 JSON 备份。

## 云端部署
在自己的 GitHub 创建一个全新的公开仓库 `ielts-study`，上传本目录的 index.html 和 README.md（不要上传任何题库或笔记数据）。Settings → Pages → Deploy from a branch → main / (root) → Save。等待 GitHub 显示实际网址。此工具无需后端，也不需要原仓库 Fork。部署后仅公开工具代码，学习资料仍留在各设备浏览器。当前并未部署。
