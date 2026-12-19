# ArkToken 隐私政策 / Privacy Policy

这是方舟令 ArkToken 的隐私政策静态页面，用于 Microsoft Store 提交。

## 公开地址

```
https://findingsunduo.github.io/arktoken-privacy/
```

把这个 URL 填到 Partner Center 的 **Privacy policy URL**。

## 发布方式

- 仓库：`https://github.com/findingsunduo/arktoken-privacy`
- 托管：GitHub Pages（`main` 分支根目录）
- 页面：`index.html`，无外部依赖，支持深色模式

首次发布步骤（已完成）：

```powershell
cd "C:\Users\duosu\Opencode Project\arktoken-privacy"
git init -b main
git add .
git commit -m "Add ArkToken privacy policy"
git remote add origin https://github.com/findingsunduo/arktoken-privacy.git
git push -u origin main
```

然后在 GitHub 仓库 **Settings → Pages** 选择 **Deploy from a branch → main → / (root)**。

## 联系方式

隐私问题通过 GitHub Issues：

```
https://github.com/findingsunduo/arktoken-privacy/issues
```

如果以后想改用专门的支持邮箱，替换 `index.html` 里两处联系方式，并在 Partner Center 同步更新 Support contact。

## 更新政策

```powershell
git add index.html
git commit -m "Update privacy policy"
git push
```

GitHub Pages 会自动重新发布，通常 1–2 分钟生效。