房屋尺记 V2（PWA 网页 APP）

部署：
1. 解压 ZIP。
2. 将 index.html、manifest.json、sw.js、icon.svg 上传到 GitHub 仓库 house-measure 根目录，覆盖同名旧文件。
3. 保持 GitHub Pages 设置为 Deploy from a branch / main / root。
4. 等待 Pages 发布后，用 iPhone Safari 打开原网址 https://huixjiaozi-sudo.github.io/house-measure/ 。
5. 点分享按钮 → 添加到主屏幕。

功能：
- 相册选择、直接拍照两个入口
- 尺寸线：依次点击起点和终点，显示放大镜辅助；选择/移动模式下可拖动尺寸线端点
- 插座：标准五孔、斜五孔、三孔10A、三孔16A、四孔、带开关三孔、带开关斜五孔
- 网口标记、文字备注
- 撤销、删除选中、清空标注
- 导出 JPG、本机保存和读取项目

说明：
尺寸数值需用卷尺实测后填写，APP 不会从普通照片自动推算真实长度。
项目保存在当前浏览器本机；请导出 JPG 备份。浏览器清除网站数据可能导致项目丢失。
这是 PWA 网页 APP，不是原生 IPA。
