# dsh-status-badges

三个对话顶栏状态胶囊合并成一个插件，各自带开关。

| 胶囊 | 数据来源 | 顺序 | 开关 |
| --- | --- | --- | --- |
| Antigravity 额度 | `/plugins/agy-link/status` | 11 | `agy` |
| 千问代金券余额 | 本插件宿主侧（阿里云 BSS） | 12 | `qwen` |
| WorkBuddy 积分 | `/plugins/dsh-connect-workbuddy/usage?region=global` | 13 | `workbuddy` |

> Codex 额度胶囊已拆到独立插件 `dsh-codex-quota-badge`。

## 为什么合并

原先三个胶囊分别由 `dsh-agy-quota-badge`、`dsh-qwen-voucher`、
`dsh-workbuddy-credits` 各自注册。合并后顶栏胶囊只有一个归属。

## 开关

开关状态存在 `$DSH_HOME/dsh-status-badges/badges.json`：

```json
{ "agy": true, "qwen": true, "workbuddy": true }
```

宿主侧路由：`GET/POST /plugins/dsh-status-badges/state`。关掉的胶囊不再渲染
（组件返回 `null`）。

## 千问数据

千问胶囊的余额由本插件宿主侧直接读取：阿里云 BSS `QueryCashCoupons`
（RPC v1、HMAC-SHA1、零第三方依赖）。凭据只存在
`$DSH_HOME/dsh-qwen-voucher/config.json`，仅用于给 business/sts.aliyuncs.com
签名，不会写进日志。相关路由仍沿用原路径：

- `GET  /plugins/dsh-qwen-voucher/status`
- `POST /plugins/dsh-qwen-voucher/refresh`
- `POST /plugins/dsh-qwen-voucher/prefs`

## 多账户（v1.3.0）

config.json 支持 `accounts` 数组：每项 `{ label, accessKeyId, accessKeySecret, couponNo }`。
宿主侧对每个账户独立签名查询 BSS `QueryCashCoupons`，状态按账户分组返回
（`state.accounts[]`，顶层 `coupons`/`selected` 保留为第一个账户以兼容旧客户端）。
胶囊仍是一枚 pill：内部按账户分段显示（首段文案"千问AI平台可用 ¥xx"，其余段为"label ¥xx"），
段间留 10px 间隔；弹窗按账户分块展示明细。无 `accounts` 字段时回退顶层旧字段（单账户），
旧版 qwenState.json 启动时自动迁移。

## 说明

三个组件的实现与原插件逐字一致，仅在槽位注册处加了一层开关判断；
每段代码包在独立作用域里，避免同名变量互相干扰。

## 顶栏弹层被裁剪的兼容处理（v1.5.1）

配合 `dsh-claude-style` 使用时，胶囊按钮点击后只有高亮、弹层不出现。

原因是该皮肤把会话顶栏抬进窗口标题栏，产生了一个仅约 33px 高、`overflow: clip`
的容器。胶囊弹层定位为 `top: calc(100% + 6px)`，落在这个容器的裁剪范围之外，
被整块裁掉。

实测数据：

```
rect=877,65 385x421          # 弹层位置正常，在视口内
display=block vis=visible    # 没有被隐藏
clippingAncestors 含 div[ovf=clip] 296,30 1383x33
popoverOnTop=false           # 被裁掉，露出下方内容
```

处理方式：点击胶囊后等待 React 提交，取弹层真实 DOM，沿**真实祖先链**逐层检查
`overflow`，只放开「尺寸装不下弹层」的容器。装得下的容器（如聊天滚动区）保持
原样，不破坏滚动。用内联样式直接修改元素本身，不依赖类名或 `data-*` 属性猜测。

> 这是针对皮肤裁剪的本地兼容处理。若上游 `dsh-claude-style` 修复了顶栏容器的
> `overflow`，可移除本段逻辑。

## 更新记录

### 1.5.1
- 修复：`dsh-claude-style` 顶栏裁剪导致胶囊弹层不显示（运行时解裁剪祖先链）

### 1.4.7
- 间距紧凑化：多账户/双区中点间距收紧；顶栏胶囊之间间距由 10px 收至 6px

### 1.4.6
- 千问多账户胶囊：统一为单状态圆点 + 中点分隔（对齐 AGY 胶囊的 `·` 风格），圆点颜色取所有账户中最需关注的状态（红 > 琥珀 > 绿）
- WorkBuddy 双区胶囊：`│` 竖线分隔改为 `·` 中点，间距收紧至与 Gemini 一致
### 1.4.5
- WorkBuddy 国际区标识 `GL` 更名为 `GLOBAL`
- ZCode 胶囊文本前缀补充 `ZCode`
### 1.4.4
- ZCode 聚合过滤：跳过企业账号、无名模型、零额度桶，不再显示「未知模型 0」