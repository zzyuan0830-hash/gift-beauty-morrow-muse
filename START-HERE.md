# 从这里开始 — V5

本轮主工程：`/workspace/gift-beauty-studio-commercial`。

1. 先看 `evidence/v5/static-desktop-the-little-thank-you-full.png` 和 `static-mobile-the-evening-edit-full.png`，对照 `01-before-desktop-gift.png`。
2. 查看 `VALIDATION-V5.md`，区分云端本地测试、模拟 Shopify 与未完成的线上验收。
3. 要更新 Cloudflare，使用 `delivery/v5/morrow-muse-v5-cloudflare.zip`，按 `docs/v5/RELEASE-AND-ROLLBACK.md` 上传到已有项目。无需重绑域名。
4. 日后修改仅从本工程开始，运行 `npm run build:showcase` 生成新的静态包，不分别修改旧 Sites 目录。

本轮完成设计与工程交付，但未替换 `preview.example.com` 的线上版本，也未接通支付。概念图不能作为实物已存在的证据。品牌暂名的商标和域名权利仍需核验。
