# sign-node（xm921008）

网易云签到买家池跑批薄壳节点（2026-11-22 建；2026-12-05 由 xm921009 迁来——
009 当日被 GitHub 封禁）。本仓**不含任何代码、CK 或买家数据**：

- 北京 00:40 由 CF worker（cron-relay `dispatchSignBatch`）按买家数动态 dispatch
  `sign.yml`（inputs i/n，350 买家/片，上限 40 片）；本仓无 schedule（防双跑）。
- 运行时 checkout public 的 xm921016/cron-relay → `bootstrap.py` 解密包取 `signin.py`
  → 从 worker /api/sign/assign 实时领号 → 签到 → 回传，结果落 worker 侧 D1。
- Secrets：ASSIGN_PASS / PAYLOAD_KEY / SIGN_PASS（=ASSIGN_PASS 同值）。

改签到口径只改主仓 xm921016/cron-relay，本仓不动。
