# 七原罪｜官網更新表

客戶專屬更新申請表，靜態 HTML，部署於 Vercel。

## 部署方式

1. 建立 GitHub repo 並 push：
```bash
cd ~/codes/web-deploy/sin7-update-form
git init
git add .
git commit -m "init: 七原罪官網更新表"
gh repo create sin7-update-form --public --source=. --push
```

2. Vercel 手動操作（需 James）：
   - 開啟 https://vercel.com/new
   - Import GitHub repo: sin7-update-form
   - Framework Preset: Other
   - Root Directory: ./（不用改）
   - 按 Deploy

3. 取得 URL 後填入：
```bash
# ~/codes/web-admin/client-registry.json
"update_form_url": "https://sin7-update-form.vercel.app"
```

## 更新流程
直接編輯 index.html → git push → Vercel 自動重新部署
