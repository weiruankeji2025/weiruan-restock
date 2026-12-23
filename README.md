# 威软科技 · VPS 补货 / 优惠聚合（公开版）

纯前端静态聚合页：展示 DMIT、搬瓦工、Vmiss、绿云、VMRack、HostDare 六家热门 VPS 的公开补货状态，带商家 / 状态筛选、关键词搜索、月均价排序和订阅说明。无后端、无构建依赖、无第三方脚本，深色终端风。

> 状态：本地开发版，未发布。数据为 2026-12-23 公开页面观测快照，库存随时变化，下单前以商家官网为准。

## 文件结构

```
weiruan-restock/
├── index.html          # 聚合页（筛选 / 搜索 / 订阅 / 补货记录）
├── data.json           # 数据源（唯一需要手改的文件）
├── data.js             # 由 data.json 生成的内置快照（勿手改）
├── feed.xml            # RSS 占位（部署后换域名、随补货增补）
├── assets/
│   ├── style.css       # 深色终端风样式
│   └── app.js          # 渲染与筛选逻辑
└── tools/
    ├── build_data_js.py  # data.json -> data.js（含数据校验）
    └── check.py          # 静态自检
```

## 本地预览

直接双击 `index.html` 即可（走内置 `data.js` 快照）；或起静态服务：

```bash
cd weiruan-restock
python3 -m http.server 8000   # 打开 http://localhost:8000
```

通过 http(s) 访问时页面会尝试拉取最新 `data.json`，拉不到自动回退内置快照。

## 更新数据

1. 编辑 `data.json`：改套餐的 `status` / `stock_count` / `checked_at`，并更新 `meta.updated_at`。
2. 重新生成快照并自检：

```bash
python3 tools/build_data_js.py
python3 tools/check.py
node --check assets/app.js && node --check data.js
```

3. 有真补货（售罄 / 未上架 → 在售）时，在 `data.json` 的 `events` 头部加一条，并同步往 `feed.xml` 加一个 `<item>`。

## 数据结构

```jsonc
{
  "meta": { "title": "...", "updated_at": "ISO8601+08:00", "timezone": "Asia/Shanghai",
            "disclaimer": "...", "source_note": "..." },
  "status_labels": { "in_stock": "在售", "out_of_stock": "售罄",
                     "not_listed": "未上架", "unverified": "未核实" },
  "vendors": [{ "id": "dmit", "name": "DMIT", "homepage": "https://…",
                "order_url": "https://…", "note": "…" }],
  "plans": [{
    "id": "hostdare-cssd2", "vendor_id": "hostdare", "name": "CSSD2",
    "location": "", "line": "CN2 GIA 优化 NVMe",
    "specs": "2C2G · 50GB NVMe · 1000GB/月 · 60Mbps",
    "price": { "amount": 115.99, "currency": "USD", "period": "year", "label": "$115.99/年" },
    "status": "in_stock",           // in_stock | out_of_stock | not_listed | unverified
    "stock_count": 17,              // 不知道就填 null，不要猜
    "checked_at": "2026-12-23T20:43:00+08:00",
    "order_url": "https://…", "tags": ["年付"], "note": "…"
  }],
  "events": [{ "date": "2026-12-22", "vendor_id": "hostdare", "plan_id": "hostdare-cssd2",
               "type": "restock", "title": "…", "detail": "…", "url": "https://…" }],
  "subscriptions": { "rss": {"label":"RSS","url":"…","note":"…"},
                     "telegram": {"…": "…"}, "ntfy": {"…": "…"} }
}
```

约定：

- `price` 未知填 `null`（页面显示「价格以官网为准」，排序时排最后）；`period` 取 `month|quarter|half_year|year`，月均价由前端换算。
- `unverified`（未核实）只表示观测时未能确认，**不代表有货**；定价页有「Order」按钮不算在售证据。
- 只记录公开库存信息；不要把内部监控方式、账号、推送主题等写进本仓库。

## 订阅（占位，待部署时替换）

`data.json` 的 `subscriptions` 与 `feed.xml` 里是占位地址，正式上线前替换：

- **RSS**：`feed.xml` 换成本站公开域名后即可订阅；补货时增补 `<item>`。
- **Telegram**：换成公开频道链接。
- **ntfy**：请用自建服务或随机主题名，不要用可猜测的公共主题（知道主题名的人都能看能发）。

## 部署（未执行）

任意静态托管均可（GitHub Pages / Cloudflare Pages / 自有服务器静态目录）：把整个目录上传即可，无需后端与数据库。部署后记得把 RSS / TG / ntfy 占位换成真实公开地址，并确认 `data.json` 能被公开访问（页面会自动拉最新版）。
