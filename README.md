# 中国联通每日签到与任务（GitHub Actions）

基于 `xbwlgzs1/unicom-daily-tasks` 改造的无界面 CLI 部署方案，通过 GitHub Actions 定时运行联通签到与每日任务。

> ⚠️ 本项目属于违反中国联通用户协议的自动化操作，可能触发风控导致限号/封号。请自行评估风险，凭证仅存入 GitHub Secrets，切勿提交到仓库。

---

## 功能（11 个任务模块，可开关）

| 开关 | 对应任务 | 默认 |
|---|---|---|
| `enable_sign` | 首页签到（六宫格转盘 / 连签 / 月签礼包） | 开 |
| `enable_ltzf` | 联通助手（星座配对 / 大转盘 / 盲盒抽奖） | 开 |
| `enable_ttlxj` | 天天领现金（每日打卡 / 抽奖） | 开 |
| `enable_ttxc` | 通通乡村（农场种植 / 新手引导） | 开 |
| `enable_market` | 权益超市（做任务 / 积分抽奖 / 自动领奖） | 开 |
| `enable_aiting` | 联通爱听（JF 积分签到 / 模拟阅读） | 开 |
| `enable_security` | 安全管家（日常任务 / 安全分） | 开 |
| `enable_ltyp` | 联通云盘（海岛逐浪 / 芒果 AI 入戏 / 家乡打卡） | 开 |
| `enable_wostore` | 沃云手机（签到 / 积分抽奖 / 积分兑换） | 开 |
| `enable_regional` | 区域专区（安徽超级星期五 / 辽宁 / 新疆 / 河南 / 云南） | 开 |
| `enable_woread` | 联通阅读（自动读书 / 心跳 / 抽奖） | 关 |

其他可选项：`run_grab_coupon` 抢话费券（默认关，需配 9/17 点 58 分定时）、`pushplus_token` 微信推送、`query_only` 仅查询试跑。完整字段见 `settings.example.json`。

---

## 第一步：获取凭证（关键）

**只能用 `token#appId`，纯密码登录已被联通停用**（要求短信验证码叠加，无法自动完成）。

| 格式 | 说明 |
|---|---|
| `token#appId` | ✅ 唯一稳定方式（推荐） |
| `token` | 可以，appId 自动生成 |
| `18600000000` | 纯手机号，读本地 12h 缓存（需先用 token 登录过） |
| `手机号#密码` | ❌ 已失效，不要用 |

获取方法：在 Windows 上运行本项目程序（GUI）→「账号管理」→「📱 手机号验证码登录」→ 填手机号 → 收 6 位短信码 → 若要求安全验证会在浏览器打开腾讯验证码（必须在浏览器完成）→ 登录成功后导出 `token#appId`。

> 注：短信登录流程未在真机端到端验证，能否成功请自行实测。

---

## 第二步：配置 Secrets

仓库 → **Settings → Secrets and variables → Actions → New repository secret**

| 名称 | 必填 | 值 |
|---|---|---|
| `UNICOM_ACCOUNTS` | ✅ | `token#appId`，多账号用 `&` 连接，如 `token1#appid1&token2#appid2` |
| `UNICOM_SETTINGS` | 可选 | 一段 JSON；不填则默认 11 个模块全开（阅读关） |

**最小化配置**（只签到 + 核心任务，整段粘贴到 `UNICOM_SETTINGS`）：

```json
{"enable_sign":true,"enable_ttlxj":true,"enable_market":true,"enable_aiting":true,"enable_security":true,"enable_woread":false,"enable_ltyp":false,"enable_wostore":false,"enable_regional":false,"enable_ttxc":false,"enable_ltzf":false,"enable_notify":true}
```

**开启微信推送**：在 JSON 里加 `"pushplus_token": "你的token"`。

---

## 第三步：试跑 → 正式运行

1. 进 **Actions** 页 → 点 **Run workflow** 手动跑一次。
2. **首次建议安全试跑**：编辑 `.github/workflows/daily.yml`，把底部这行取消注释：
   ```yaml
   # UNICOM_TEST_MODE: query
   ```
   改为 `UNICOM_TEST_MODE: query`，只查询不执行任务，确认日志里 token 有效。
3. 日志正常后把该行注释回去，正式执行签到和任务。之后按 cron 自动运行。

---

## 定时时间说明

workflow 第 10 行的 cron 用 **UTC**（比北京时间慢 8 小时）：

- `0 0 * * *` = 北京 08:00
- 要北京 08:00 + 20:00 两次，改成两行：
  ```yaml
  - cron: '0 0 * * *'    # 北京 08:00
  - cron: '0 12 * * *'   # 北京 20:00
  ```

---

## 常见问题

- **登录失败 / 提示 token 无效**：token 过期，需重新走短信登录获取新的 `token#appId` 并更新 Secret。
- **`Expecting value: line 1 column 1`**：多为请求被风控拦截，或出口 IP 异常。GitHub Actions 出口是数据中心 IP，命中率偏高。
- **Actions 不触发**：确认仓库的 Actions 已启用（Settings → Actions → General）；定时有 3~15 分钟随机延迟属正常。
- **某模块报错**：在 `UNICOM_SETTINGS` 里把对应 `enable_*` 设为 `false` 关闭。

---

## 风险提示

- 违反联通用户协议，可能触发风控导致限号/封号。
- 凭证（`token#appId`）是敏感信息，仅存 GitHub Secrets，建议仓库保持 **Private**。
- token 会过期，需定期手动更新。
- 本项目仅供学习交流，请自行确认是否符合运营商条款。
