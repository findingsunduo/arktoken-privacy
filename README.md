# ArkToken 隐私政策 / Privacy Policy

这是方舟令 ArkToken 的隐私政策静态页面，用于 Microsoft Store 提交。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个 **Public** 仓库，例如 `arktoken-privacy`（不要初始化 README）。
2. 在本目录执行：

```powershell
cd "C:\Users\duosu\Opencode Project\arktoken-privacy"
git init -b main
git add .
git commit -m "Add ArkToken privacy policy"
git remote add origin https://github.com/<你的用户名>/arktoken-privacy.git
git push -u origin main
```

3. GitHub 仓库 → **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**，目录 **/ (root)**
   - Save

4. 等待 1–2 分钟，访问：

```
https://<你的用户名>.github.io/arktoken-privacy/
```

把这个 URL 填到 Partner Center 的 **Privacy policy URL**。

## 替换占位符

`index.html` 里有两处 `{{SUPPORT_EMAIL}}`，替换成真实支持邮箱，例如：

```html
<a href="mailto:support@example.com">support@example.com</a>
```

建议使用专门的支持邮箱，不要用个人主邮箱。

## 更新政策

修改 `index.html` 后：

```powershell
git add index.html
git commit -m "Update privacy policy"
git push
```

GitHub Pages 会自动重新发布。

## 说明

- 页面不依赖 JavaScript 或外部资源，离线也能看
- 中英文在同一页，顶部有锚点切换
- 支持系统深色模式