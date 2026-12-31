# atomic-v1 · 收到后·包装 原子库（测版挂接）

可挂测版的原子话术目录：每个 `.txt` 内容 = 发出全文，每文件一句，运行时原样发送、不现编。

## 目录约定

```
atomic-v1/
  README.md
  route.json                          # 本线路由：查单门闩 + 序列 id
  lib/business/packaging/             # 合照三句 + 短序列共情三句
  lib/business/claim/                 # 理赔口径
  lib/gate/no_order/                  # 无单门闩
  lib/emotion/surprise/               # 惊讶短句
  lib/emotion/apology/                # 道歉短句
  sequences/
    packaging_damage_*.json           # 先情绪、再业务的固定序列
```

- `lib/business/packaging/`：`ask_photo_01`～`03`、`empathy_01`～`03`（短序列共情池读这三份，见该目录 README）
- `sequences/`：编排「先情绪、再业务」的固定序列；有单短句直接点名 `emotion/surprise` 与 `emotion/apology`

## 与旧 Pack 差异

| | 旧 Pack（scripts 整段） | atomic-v1 |
|---|---|---|
| 粒度 | 一条脚本多句/整段 | 一文件一句，可多气泡 |
| 合照 | 易夹杂订单号等 | 权威三句只要合照，禁订单号 |
| 情绪 | 常写死在业务文案里 | 独立 `emotion/surprise`、`emotion/apology`，由序列点名 |
| 发送 | 一次拼好再发 | 按 sequence：情绪 → 同理 → 合照 |
| 来源 | Pack 内嵌/覆盖 | 话术 md 拆出 |

旧 Pack「请先发订单号」对本线作废；权威合照见 `ask_photo_01~03`。

## 测法

1. 刷新测版会话（清会话 / epoch++，当新客）。
2. 顾客侧发：「包裹被摔坏了」。
3. 预期出泡：先惊讶短句（如「啊？」）→ 再同理一句 → 再三条合照权威句（三气泡依次发）。

来源：`topics/收到后-包装.md`、`docs/04` 惊讶段。原子 `.txt` 与序列由 `rewrite/cloud/build.mjs` 经 `scripts/bundle-cs-atomic.mjs` 打进 kfCallback 的 `csAtomicAssets.generated.json`，随该云函数部署；运行时读打包资产。

## 演进 · 查单门闩 + 优先级组装（2026-09-19）

- 有近期订单 + short：`sequences/packaging_damage_priority_short.json`  
  预期：惊讶 → 道歉/共情 → 合照（≤3气泡）（严重可再挂理赔 P3）
- 无近期订单：`sequences/packaging_damage_no_order.json`  
  预期：澄清（可选转人工），**不发合照**
- 新增原子：`lib/emotion/apology`、`lib/business/claim`、`lib/gate/no_order`
