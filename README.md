# 東鐵工程 室內設計形象網站（tonteih-design）

桃園地區室內設計／統包工程公司的房屋設計與空間規劃形象網站。對外給潛在屋主瀏覽服務、作品並留下諮詢需求；對內提供一個以密碼保護的後台，讓業主查看網站收到的諮詢紀錄。

線上網址：https://tonteih-design.vercel.app

## 主要頁面

**前台**

- `/` 首頁：Hero、實績數字、服務 Bento Grid、六大優勢、施工流程、品牌承諾
- `/about` 關於我們：品牌故事、創辦人信
- `/services` 服務項目：木工、水電、鐵工鋁門窗、泥作油漆、軟裝設計，加上施工流程與 CTA
- `/portfolio` 精選作品：實際案例照片，可依風格（現代／北歐／工業／日式）在前端篩選（`PortfolioGrid.tsx`）
- `/contact` 聯絡我們：聯絡資訊與諮詢表單（`ContactForm.tsx`，Server Action 寫入資料庫）

**後台**

- `/admin/login` 密碼登入（HMAC-SHA256 cookie，HttpOnly、7 天有效）
- `/admin` 諮詢紀錄列表（`force-dynamic`，讀取 `contacts` 資料表）

## 技術棧

- Next.js 16.2.3（App Router、Server Components、Server Actions）
- React 19.2.4、TypeScript 5
- Tailwind CSS v4（design tokens 寫在 `src/app/globals.css` 的 `@theme {}`）
- Neon Postgres（`@neondatabase/serverless` ^1.1.0）
- 圖示：Google Material Symbols；字型透過 `next/font` 載入

## 專案結構

```
src/
  app/          # 各頁面、admin/（登入與列表）、globals.css
  components/   # Navbar、Footer、ContactForm、PortfolioGrid
  lib/          # db.ts（lazy 初始化 Neon client）、actions.ts（submitContact）、auth.ts（HMAC token）
public/         # Logo、QR Code、作品集照片（public/portfolio/）
reference/      # 業主提供的原始素材與舊版靜態網站（不會被部署使用）
```

## 本機開發

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
npm run lint
```

目前沒有設定測試。

環境變數（放在 `.env.local`，不要提交）：

| 名稱 | 用途 |
|------|------|
| `DATABASE_URL` | Neon Postgres 連線字串（Vercel Marketplace Neon 整合會自動佈建） |
| `ADMIN_PASSWORD` | `/admin` 後台登入密碼，也是 cookie HMAC 的金鑰 |
| `NEXT_PUBLIC_SITE_URL` | 選填，作為 `metadataBase` |

`getSql()` 只在第一次查詢時才讀 `DATABASE_URL`，所以 `next build` 不需要資料庫連線。

## 資料庫與部署

- 資料庫：Neon Postgres，只有一張 `contacts` 表（姓名、電話、物件類型、需求、預算、說明、建立時間）。建表 SQL 見 `CLAUDE.md` 的「Database Schema」，需在 Neon SQL Editor 手動執行一次。
- 後端原本用 Supabase，2026-05 已遷移到 Neon。
- 部署：Vercel，推上 GitHub 即自動部署；環境變數在 Vercel 專案設定。
- 注意：這是 Next.js 16，請求攔截要用 `proxy.ts` 而非 `middleware.ts`。

## 相關文件

- `CLAUDE.md`、`AGENTS.md`：架構、設計系統與開發注意事項
- `docs/project_status.md`：各頁功能現況與待辦
- `docs/optimization_checklist.md`：優化待辦清單
- `docs/code_review_2026-04-28.md`：程式碼審查紀錄（已全數修復）
- `docs/uiux_review_2026-05-02.md`：UI/UX 審查紀錄
