<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
    <img src="brand/logo.svg" width="420" alt="Vulcan">
  </picture>
  <h1>Anvil-D · 多头潜在注意力（MLA）、稀疏混合专家与投机解码芯片家族</h1>
  <p><strong>DeepSeek 潜在低秩 KV 压缩、共享/路由稀疏专家与草稿树并行验证硬件加速 · Intel Arria 10 GX 平台</strong></p>
  <p>
    <img src="https://img.shields.io/badge/目标器件-Intel_Arria_10_GX_(10AX115N3F40E2SG)-0f766e?style=flat-square" alt="FPGA">
    <img src="https://img.shields.io/badge/全壳时序签核-四温度角_100_MHz%2B_闭合-0f766e?style=flat-square" alt="STA">
    <img src="https://img.shields.io/badge/物理板卡_HIL-PCIe_Gen3x8_%2B_DDR4-1d4ed8?style=flat-square" alt="HIL">
    <img src="https://img.shields.io/badge/异构对标-同口径_EPYC_CPU_与_V100_GPU-334155?style=flat-square" alt="Benchmarks">
    <img src="https://img.shields.io/badge/开源协议-MIT-64748b?style=flat-square" alt="License">
  </p>
  <p>
    <a href="https://github.com/aHappend/vulcan-showcase"><strong>Vulcan 总览</strong></a> · <a href="https://github.com/aHappend/anvil-q">Anvil-Q (LLM)</a> · <a href="https://github.com/aHappend/anvil-e">Anvil-E (编码器)</a> · <a href="https://github.com/aHappend/anvil-en">Anvil-EN (Gemma)</a> · <a href="https://github.com/aHappend/anvil-d">Anvil-D (MLA/MoE)</a> · <a href="https://github.com/aHappend/anvil-qn">Anvil-QN (Qwen3)</a> · <a href="https://github.com/aHappend/bellows-l">Bellows-L</a> · <a href="https://github.com/aHappend/bellows-n">Bellows-N</a> · <a href="https://github.com/aHappend/billet-f">Billet-F</a> · <a href="https://github.com/aHappend/billet-t">Billet-T</a> · <a href="https://github.com/aHappend/crucible-g">Crucible-G</a> · <a href="https://github.com/aHappend/furnace-x">Furnace-X</a> · <a href="https://github.com/aHappend/hammer-v">Hammer-V</a> · <a href="https://github.com/aHappend/rivet-a">Rivet-A</a> · <a href="https://github.com/aHappend/rivet-h">Rivet-H</a> · <a href="https://github.com/aHappend/swage-s">Swage-S</a> · <a href="https://github.com/aHappend/sable">SABLE</a> · <a href="README.md"><strong>English</strong></a>
  </p>
</div>

---

**Anvil-D** 专注于 DeepSeek 系列多头潜在注意力（MLA 低秩压缩 KV）、共享与路由稀疏混合专家（MoE）以及硬件级投机草稿并行验证（`DSpark`）加速器设计。

## 在研高并行硅片流水线（`512-MAC` 与原生 `266.67 MHz ddr_clk` 极限压榨批次）

严格遵循真机签核发布准则，以下高并行芯片正处于全模型仿真、Quartus 17.1 全壳四角静态时序收敛或物理上板阶段，完成真机签核后将第一时间入列 `chips/`：

| 芯片代号 | 代际与时钟域 | 硬件极限压榨规格 |
| :--- | :--- | :--- |
| **`ANVIL-D1-HT`** | 潜在 MLA + 稀疏 MoE 高并行版（`512 MACs @ 100 MHz`） | 512-MAC 阵列、低秩压缩 KV 缓存、`T=32..64` Prefill 分块与 8 笔 DDR4 突发流控 |
| **`ANVIL-DSPARK1-HT`** | 投机解码一阶段版（`128 MACs @ 100 MHz`） | `k=0 / k=4` 无损贪心回滚与多 Token 并行投机验证引擎 |
| **`ANVIL-DSPARK1-HT2`** | 投机解码极限版（`512 MACs @ 266.67 MHz`） | 原生 `ddr_clk` `273 GOPS` 并行 `k=4..8` 草稿树分块验证与零跨时钟域气泡 DDR4 直连 |

## 仓库目录结构

```text
anvil-d/
├── README.md               # 正式英文技术文档
├── README.zh-CN.md         # 正式简体中文技术文档
├── brand/                  # 浅色/深色自适应矢量品牌标识
├── archive-v2/             # 3.0 之前历史探索版本归档
└── LICENSE                 # MIT 开源协议
```

---
<p align="center"><sub>作者：<strong>郭苏峰（Sufeng Guo）</strong> · <a href="https://github.com/aHappend/vulcan-showcase">Vulcan 硅片成果总览</a> · <a href="LICENSE">MIT 开源协议</a></sub></p>
