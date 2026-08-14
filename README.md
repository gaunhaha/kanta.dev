# kanta.dev

Kanta Chen 的個人網站與履歷。這個網站本身就是作品的一部分：設計系統、捲動動畫與雙語切換全部手刻，沒有使用現成的模板或 UI Kit。

**技術**：Vue 3（Composition API / `<script setup>`）、TypeScript、Vite、Tailwind CSS、SCSS、Pinia、Vue Router、vue-i18n

## 內容

- **首頁** — 自我介紹、專注領域、技術堆疊與聯絡方式
- **履歷** — 技能、工作經歷、專案、Side Project、其他經歷與學歷
- **小遊戲** — 打地鼠、走迷宮

## 特點

- 自訂設計 token 與語意化色彩，深淺色主題即時切換
- 自製 `v-reveal` 指令搭配 IntersectionObserver，統一處理捲動進場動畫
- 繁體中文 / 英文雙語，所有文案集中於 i18n 資源檔
- 響應式版面，桌機、平板與手機各自最佳化

## 開發

```bash
npm install
npm run dev      # 開發伺服器
npm run build    # 型別檢查 + 打包
npm run preview  # 預覽打包結果
```

---

# kanta.dev

Kanta Chen's personal site and résumé. The site is a portfolio piece in itself — the design system, scroll choreography and bilingual support are all hand-rolled, with no template or UI kit.

**Built with**: Vue 3 (Composition API / `<script setup>`), TypeScript, Vite, Tailwind CSS, SCSS, Pinia, Vue Router, vue-i18n

## Contents

- **Home** — introduction, focus areas, stack and contact
- **Résumé** — skills, work experience, projects, side projects, other experience and education
- **Games** — Whack-a-Mole and a maze game

## Highlights

- Custom design tokens and semantic colours, with instant light/dark theme switching
- A hand-written `v-reveal` directive over IntersectionObserver, driving every scroll-in animation
- Traditional Chinese / English, with all copy centralised in i18n resource files
- Responsive layout tuned separately for desktop, tablet and mobile

## Development

```bash
npm install
npm run dev      # dev server
npm run build    # type-check + build
npm run preview  # preview the build
```
