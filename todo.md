# TODO — 使用 rigtorp SPSCQueue 做实验

> 背景：rigtorp/SPSCQueue 是生产级（HFT 场景）的 SPSC 队列，219 Mops/s、比 boost/folly/DPDK 都快。
> 目标：用它对照我们 S4 自己写的 `spsc_queue.hpp`，理解"生产级"和"教学级"的差距。

## 实验目标

```
1. 把 rigtorp/SPSCQueue.h 集成进 trading-systems-lab
2. 写 benchmark：你的 spsc_queue vs rigtorp 的 SPSCQueue
3. 测 cache miss / 伪共享（用 W1 的方法）
4. 对比不同容量、不同元素类型（int / 大对象）
5. 结果写进 docs/results/s4/
```

## 待办清单

- [ ] **集成**：把 `~/learning-lab/rigtorp-spsc/include/rigtorp/SPSCQueue.h` 拷到 `src/s4-market-data/` 或建一个 `src/bench-spsc/`
- [ ] **benchmark 1（吞吐）**：单线程 push/pop 循环，测两者的 ops/s（吞吐量）
- [ ] **benchmark 2（延迟）**：每条消息的 round-trip 延迟直方图（对照 S4 第 3 轮的直方图）
- [ ] **benchmark 3（伪共享）**：用 W1 的方法测 cache miss（perf c2c / cache miss 计数），验证 rigtorp 的 alignas(128) 效果
- [ ] **benchmark 4（容量/类型）**：不同容量（16 / 1024 / 65536）、不同元素类型（int / 64 字节结构体）的对比
- [ ] **结果文档**：把数字和结论写进 `docs/results/s4/spsc-rigtorp-vs-ours.md`

## 对照要点（学过的知识都能用上）

| 维度 | 你 S4 的 | rigtorp 的 | 看什么 |
|------|---------|-----------|--------|
| 防伪共享 | alignas(64)（Mac 上不够） | alignas(128)（= cache line） | cache miss 差多少 |
| 内存屏障 | acquire/release | acquire/release | 一样的机制 |
| 索引缓存 | 无 | readIdxCache/writeIdxCache | 减少原子读，差多少 |
| 容量 | 2 的幂 | 任意容量 | 影响 |
| 验证 | 自己测 | GenMC 形式化验证 | 正确性 |

## 参考

- rigtorp 源码：`~/learning-lab/rigtorp-spsc/include/rigtorp/SPSCQueue.h`（382 行）
- 你的 S4：`src/s4-market-data/spsc/spsc_queue.hpp`
- W1 伪共享：`docs/results/s4/w1-false-sharing.md`
- S4 第 3 轮测量：`docs/results/s4/latency-round3.md`

## 状态

⏸ 待开始（需要 linux 环境跑 benchmark，和 B8 perf 环境一起做）