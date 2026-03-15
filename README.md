# 孕期助手 - 免费部署指南

## 📱 方案一：GitHub Pages 部署（推荐）

### 步骤1：创建GitHub仓库

1. 访问 [github.com](https://github.com) 并登录
2. 点击右上角 **+** → **New repository**
3. 仓库名填写：`pregnancy-tracker`
4. 选择 **Public**（公开）
5. 点击 **Create repository**

### 步骤2：上传代码

**方法A：通过网页上传（最简单）**

1. 在仓库页面点击 **uploading an existing file**
2. 将 `pregnancy-tracker-deploy` 文件夹内的所有文件拖入
3. 点击 **Commit changes**

**方法B：使用Git命令行**

```bash
# 克隆仓库
git clone https://github.com/你的用户名/pregnancy-tracker.git
cd pregnancy-tracker

# 复制所有文件到此目录
# 然后提交
git add .
git commit -m "初始化孕期助手"
git push origin main
```

### 步骤3：开启GitHub Pages

1. 进入仓库 → **Settings** → **Pages**
2. Source 选择 **Deploy from a branch**
3. Branch 选择 **main**，文件夹选择 **/(root)**
4. 点击 **Save**
5. 等待1-2分钟，访问地址为：
   ```
   https://你的用户名.github.io/pregnancy-tracker/
   ```

---

## 📱 方案二：Vercel 部署

### 步骤1：注册Vercel

1. 访问 [vercel.com](https://vercel.com)
2. 使用GitHub账号登录

### 步骤2：导入项目

1. 点击 **New Project**
2. 选择你的GitHub仓库
3. 点击 **Deploy**
4. 等待部署完成，获得免费域名

---

## 📱 方案三：直接使用（无需部署）

如果您不想部署，可以直接在手机浏览器中使用：

1. 将 `pregnancy-tracker-deploy` 文件夹放到任意Web服务器
2. 或者发送 `index.html` 到手机，用浏览器打开

---

## 📲 添加到手机主屏幕

部署完成后，在手机上：

### iOS (iPhone/iPad)

1. 用Safari打开网站
2. 点击底部分享按钮
3. 选择 **添加到主屏幕**
4. 点击 **添加**

### Android

1. 用Chrome打开网站
2. 点击右上角菜单
3. 选择 **添加到主屏幕** 或 **安装应用**

---

## ✅ 部署检查清单

- [ ] 所有文件已上传
- [ ] `manifest.json` 在根目录
- [ ] `sw.js` 在根目录
- [ ] 图标文件夹 `icons/` 已上传
- [ ] GitHub Pages 已开启
- [ ] 网站可以正常访问
- [ ] 可以添加到主屏幕

---

## 🔧 文件结构

```
pregnancy-tracker/
├── index.html          # 首页
├── symptom.html        # 健康记录页
├── reminder.html       # 提醒页
├── settings.html       # 设置页
├── manifest.json       # PWA配置
├── sw.js              # Service Worker
└── icons/             # 应用图标
    ├── icon.svg
    ├── icon-72.png
    ├── icon-96.png
    └── ...
```

---

## 💡 使用提示

1. **数据存储**：所有数据存储在浏览器本地，清除浏览器数据会丢失记录
2. **数据备份**：定期使用"导出数据"功能备份
3. **离线使用**：首次访问后，应用会被缓存，可离线使用
4. **多设备同步**：如需多设备同步，可使用导出/导入功能

---

## 🆘 常见问题

**Q: 图标不显示？**
A: 需要生成PNG格式图标，可使用在线工具如 [realfavicongenerator.net](https://realfavicongenerator.net/)

**Q: 无法添加到主屏幕？**
A: 确保使用HTTPS访问，且manifest.json配置正确

**Q: 数据丢失了？**
A: 检查是否清除了浏览器数据，建议定期导出备份

---

## 📞 技术支持

如有问题，请在GitHub Issues中反馈。
