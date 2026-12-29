# V5 原始上传包与回滚
本 ZIP 为原始 V5 Cloudflare 静态上传包，根目录含 index.html。它不是 Node 源码或可收款后台。
SHA256 见同目录 SHA256SUMS.txt。
release.json SHA256：16a4fa001b5803c791237d796224aedd79d100046cf15785ad066377a1bc8ed6。
源码稳定基线：Git 标签 v5.0.0；原源码 ZIP SHA256：0cbd8160d2dd08a699f1ff95201cf2ae4dc3c4e3d31d7737ec2bc272e59d4987。

需恢复 V5 时，在既有 Cloudflare 项目 <cloudflare-project-name> 创建部署并上传此 ZIP；既有 preview.example.com 绑定不变。部署操作须在当次任务得到授权。部署完成后实际检查版本、图片及购物袋。
旧历史文档里提及的 V4 上传 ZIP 已按用户要求删除，不再把它视为可用回滚备份。
