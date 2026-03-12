# GitHub Pages 一键部署指南

## 🎯 5分钟部署到 GitHub Pages

---

## 📦 准备工作

你需要：
1. ✅ 一个 GitHub 账号（没有的话去 github.com 注册）
2. ✅ 我发给你的部署包（github-pages-deploy.tar.gz）

---

## 🚀 部署步骤（网页版 - 最简单）

### 第1步：创建 GitHub 仓库

1. 访问 https://github.com/new
2. 填写信息：
   ```
   仓库名: city-quiz
   描述: 趣味测试 - 理想生活城市
   类型: Public（公开）
   
   ⚠️ 不要勾选任何选项！
   - 不要勾选 "Add a README file"
   - 不要勾选 "Add .gitignore"
   - 不要勾选 "Choose a license"
   ```
3. 点击绿色按钮 "Create repository"

### 第2步：上传文件

1. **解压部署包**
   - 下载我发的 `github-pages-deploy.tar.gz`
   - 解压（Windows: 右键解压，Mac: 双击）
   - 得到 `github-pages-deploy` 文件夹

2. **上传到 GitHub**
   - 在刚创建的空仓库页面
   - 找到 "uploading an existing file" 链接并点击
   - 或者直接访问：
     ```
     https://github.com/你的用户名/city-quiz/upload/main
     ```
   - 把 `github-pages-deploy` 文件夹里的 **所有文件** 拖到页面
   - ⚠️ 重要：要包括 `.github` 文件夹（显示隐藏文件）
   - 填写提交信息：`Initial commit`
   - 点击 "Commit changes"

### 第3步：启用 GitHub Pages

1. **进入设置**
   - 点击仓库顶部的 "Settings" 标签
   - 在左侧菜单找到 "Pages"

2. **配置部署源**
   ```
   Source: GitHub Actions
   （不是 Deploy from a branch）
   ```
   - 保存

3. **等待部署**
   - 点击顶部的 "Actions" 标签
   - 看到一个工作流正在运行（黄色圆点）
   - 等待 1-2 分钟，变成绿色勾号 ✅

### 第4步：访问网站

部署成功后，访问地址：
```
https://你的GitHub用户名.github.io/city-quiz/
```

例如，如果你的用户名是 `jeneyzhang`：
```
https://jeneyzhang.github.io/city-quiz/
```

---

## 💻 命令行部署（进阶）

如果你会用 Git：

```bash
# 解压部署包
tar -xzf github-pages-deploy.tar.gz
cd github-pages-deploy

# 添加远程仓库（替换为你的用户名）
git remote add origin https://github.com/你的用户名/city-quiz.git

# 推送代码
git push -u origin main
```

如果推送需要身份验证：
1. 去 GitHub Settings → Developer settings → Personal access tokens
2. 创建新 token，勾选 `repo` 权限
3. 使用 token 作为密码推送

---

## ✅ 验证部署

部署成功的标志：
1. ✅ Actions 页面显示绿色勾号
2. ✅ Settings → Pages 显示部署地址
3. ✅ 访问地址能看到测试页面

---

## 🔧 故障排查

### 问题1: Actions 部署失败（红色叉号）

**解决方法**：
1. 进入 Settings → Actions → General
2. Workflow permissions 选择 "Read and write permissions"
3. 保存后重新运行 Actions

### 问题2: 页面显示 404

**解决方法**：
1. 确认文件名是 `index.html`（不是 `city-quiz.html`）
2. 检查 Settings → Pages 是否正确配置
3. 等待 5 分钟，清除浏览器缓存重试

### 问题3: 看不到 .github 文件夹

**解决方法**：
- Windows: 文件资源管理器 → 查看 → 勾选"隐藏的项目"
- Mac: Finder → Command + Shift + . (显示隐藏文件)
- 或者直接打开终端/命令行上传

### 问题4: 推送时要求密码

**解决方法**：
- GitHub 不再支持密码登录
- 需要使用 Personal Access Token
- 或者使用 GitHub Desktop 图形化工具

---

## 📱 手机访问

部署成功后：
1. 复制网站地址
2. 在手机浏览器打开
3. 添加到主屏幕（像 App 一样使用）

---

## 🎨 自定义修改

### 修改测试内容
编辑 `index.html` 中的 `questions` 和 `cityResults` 数组

### 修改样式
编辑 `<style>` 标签中的 CSS 变量

### 更新部署
修改后重新上传文件，或者推送新代码，自动触发部署

---

## 🌟 成功案例

部署后你将拥有：
- ✅ 专业的测试网站
- ✅ 完全免费的托管
- ✅ 自动 HTTPS 加密
- ✅ 全球 CDN 加速
- ✅ 可以分享给任何人

---

## 🆘 需要帮助？

如果遇到问题：
1. 截图错误信息
2. 告诉我你在哪一步
3. 我来帮你解决

---

**开始部署吧！只需 5 分钟！** 🚀
