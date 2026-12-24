# XDKPool 历史数据

[XDKPool](https://xdkpool.github.io/) 读取这里的 BSC 主网快照。矿池为 [0x574d15D6253a109F2478F3Ddb5ECd8369A3A648F](https://bscscan.com/address/0x574d15D6253a109F2478F3Ddb5ECd8369A3A648F)，链 ID 为 56。

从 [current.json](https://raw.githubusercontent.com/xdkpool/pool-history/main/pool-history/current.json) 读取区块高度和 SHA-256 校验值。其余文件都在同一目录，文件名中的 N 取该高度。

- `history-N.json` 包含已确认的矿池事件及对应区块哈希。
- `preview-N.json` 包含团队和收益预览。
- `rewards-N-p.json` 按钱包地址去掉 `0x` 后的第一个十六进制字符 p 分组，包含最近 25 笔质押及最近 5 笔结算。更早的第 6 至 25 笔结算在对应的 `-older.json` 文件中。

定期核验已最终确认的区块、矿池事件和总算力。发现新增记录时发布，空闲时也会推进快照高度。网页会继续查询快照区块之后的链上记录。余额、领取资格和交易参数由合约提供。
