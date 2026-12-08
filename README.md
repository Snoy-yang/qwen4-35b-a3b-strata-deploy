# Qwen4-35B-A3B Strata Deploy · 千问4-35B-A3B Strata 部署技能

> 把 32.9 GB 的多模态 MoE 塞进 16 GB RX 9070 XT，冷启首请求 Decode 92.5 tok/s、热机 101.6–104.2 tok/s——全程实测，不是估算。
>
> Squeeze a 32.9 GB multimodal MoE onto a 16 GB RX 9070 XT: first-request decode 92.5 tok/s, hot decode 101.6–104.2 tok/s — measured end to end, not estimated.

这是一个面向 **AMD RX 9070 XT 16 GB** 的开源部署技能：用 **Strata** 跑 **Qwen4-35B-A3B**（Heretic v2 无审查 UD-IQ4_XS），从下载、校验、配置、启服到 S0–S6 冒烟验收，一步不落——外加七轮调优与两个根因专章，告诉你每一步为什么这样写、踩过的坑长什么样。

This is an open-source deployment skill for the **AMD RX 9070 XT 16 GB**: run **Qwen4-35B-A3B** (Heretic v2 uncensored UD-IQ4_XS) on **Strata**, from download and verification through configuration, launch, and the S0–S6 smoke suite — plus seven measured tuning rounds and two root-cause chapters explaining *why* each step is written this way and what the pitfalls actually look like.

## 速览 · At a Glance

| 维度 · Dimension | 数值 · Value |
|---|---|
| 显卡 · GPU | RX 9070 XT 16 GB（gfx1201） |
| 模型 · Model | Qwen4-35B-A3B · Heretic v2 · UD-IQ4_XS（20.5 GB + 11.5 GB PLE）+ mmproj-BF16.gguf（约 903 MB） |
| 引擎 · Engine | Strata 0.2.28（build 0.1.75.2），自编无 FP8 引擎（同源删 `STRATA_KV_FP8=1` 一行） |
| 首请求 Decode · First-request decode | **92.5 tok/s**（TTFT 3.658 s、单镜总时 5.873 s、Prefill 2726.4 tok/s） |
| 热机 Decode · Hot decode | **101.6–104.2 tok/s**（KV 命中时 TTFT 0.169 s） |
| 131K 总汇 · 131K summary | 79,195 tok / 32.44 s、Prefill 3005.3 tok/s、合法 JSON 1/1 |
| 冷启至 READY · Cold start to READY | 27.27 s |
| 显存峰值 · VRAM peak | 15,641.7 / 16,304 MiB（余 662.3 MiB） |

## 适用边界 · Who This Is For

- **适合你，如果**：你手里是 RX 9070 XT 16 GB，想在本地跑一个 35B 级多模态审查模型，并且接受「手动启停、与 ComfyUI 分时共享显存」这套玩法。
  **This fits you if**: you have a 16 GB RX 9070 XT, want a 35B-class multimodal review model running locally, and are fine with manual start/stop and time-sharing VRAM with ComfyUI.
- **不适合你，如果**：你在找「一键跑起来、不管显存」的开箱即用方案，或者你的卡是 24 GB——那份天花板在 §12，数字不可直接横比。
  **Not for you if**: you want a one-click, VRAM-agnostic setup — or you run a 24 GB card, whose ceiling lives in §12 and is not directly comparable.

## 快速开始 · Quick Start

```bash
# 1. 读总览与路线图（先看全貌，再动手）
#    Read the overview and roadmap first — then touch the keyboard.
#    → SKILL.md：总览 + §1
# 2. 按 §2–§5 走：下载 → 校验 → 配置 → systemd 启服
#    Follow §2–§5: download → verify → configure → systemd launch.
# 3. 用 §6 的 S0–S6 验收；调优与避坑见 §7–§10，生产档见 §11。
#    Gate with the S0–S6 suite in §6; tuning and pitfalls in §7–§10; the signed-off profile in §11.
```

## 运行流程 · How It Runs

1. **准备**：下载双分片模型 + mmproj，SHA256 3/3 对齐（§2）。
   **Prepare**: fetch both model shards + mmproj, SHA256 3/3 aligned (§2).
2. **配置**：Strata 0.2.28 + 自编无 FP8 引擎，`model_name` 逐字对齐、GPU 视觉三键齐改（§3–§4）。
   **Configure**: Strata 0.2.28 + rebuilt no-FP8 engine, byte-exact `model_name`, all three GPU-vision keys (§3–§4).
3. **启服**：systemd 用户级单元 + `vram-switch.sh` 与 ComfyUI 分时切换，READY 含 dummy 预热（§5）。
   **Launch**: systemd user unit + `vram-switch.sh` time-sharing with ComfyUI, warmup-gated READY (§5).
4. **验收**：S0–S6 七项硬标准，速度判定只取「READY 后首个真实请求」（§6）。
   **Accept**: the seven S0–S6 hard criteria, with speed judged only on the first real request after READY (§6).
5. **调优与避坑**：七轮实测调优（§7）、FP8 宏根因（§8）、MEMLOCK 根因（§9）、十条避坑清单（§10）。
   **Tune & avoid**: seven measured rounds (§7), the FP8-macro root cause (§8), the MEMLOCK root cause (§9), ten pitfalls (§10).

## 关键数字 · The Numbers That Matter

| 场景 · Scenario | 实测 · Measured |
|---|---|
| 冷启至 READY · Cold start to READY | 27.27 s |
| 首个真实请求（6×960 新帧） · First real request | TTFT 3.658 s、单镜总时 5.873 s、Prefill 2726.4 tok/s、Decode 92.5 tok/s |
| 热机（视觉缓存+新 KV） · Hot (vision cached, fresh KV) | Decode 101.6 tok/s、TTFT 2.484 s |
| 热机（KV 命中） · Hot (KV hit) | Decode 103.9 tok/s、TTFT 0.169 s |
| S1 抓错整镜 · S1 defect shot, end to end | 9.12 s、Decode 104.2 tok/s |
| 131K 总汇 · 131K summary | 79,195 tok / 32.44 s、Prefill 3005.3 tok/s、合法 JSON 1/1 |
| 显存峰值 · VRAM peak | 15,641.7 / 16,304 MiB（余 662.3 MiB） |
| 共存 · Coexistence | 审查进程 VmSwap 恒 0；共存服务 13/13 PID 不变、无 OOM |

完整参数与基线见 SKILL.md §11。

See SKILL.md §11 for the full profile and baseline.

## 致谢与他山之石 · Credits & Community Data

- 引擎与模型：Strata、Qwen4-35B-A3B、Unsloth UD 量化、Heretic v2 无审查构建。
  Engines and models: Strata, Qwen4-35B-A3B, Unsloth UD quantization, Heretic v2 uncensored build.
- 社区数据（他人数据）：RX 7900 XTX 24 GB（博主「玩客笔记」，同款 UD-IQ4_XS）Decode 114.8 → 145.9（关 FP8 宏 +27.1%）→ 173.2 tok/s（再把显存预留 1664→1024 MiB、10240 专家全驻留占 16.25 GiB；16 GB 卡本机槽位约 6002/10240，做不到全驻留）；9070 XT Windows 长会话配方（他人数据）Decode 均值 116.3 tok/s——口径与本项目「冷启首请求」不同，不可直接横比，详见 §12。
  Community data (third-party data): RX 7900 XTX 24 GB (blogger 「玩客笔记」, same UD-IQ4_XS) decode 114.8 → 145.9 (FP8 macro off, +27.1%) → 173.2 tok/s (then reserve 1664→1024 MiB with all 10240 experts resident at 16.25 GiB; a 16 GB card tops out around 6002/10240 slots here); a 9070 XT Windows long-session recipe (third-party data) averages 116.3 tok/s — different measurement basis from this project's "first request after cold start", not directly comparable; see §12.

## 仓库结构 · Repository Layout

```text
qwen4-35b-a3b-strata-deploy/
├── README.md            # 你正在读的这份
├── SKILL.md             # 12 章完整实测流程（中英双语）
└── LICENSE              # MIT
```

## 数字口径说明 · A Note on the Numbers

中文— 本仓库所有未标注来源的数字均为参考机实测值（原始证据日志留存于该次部署的运维目录）；凡标注「他人数据 / 社区实测」的均为第三方结果，测试口径与参考机不同，不可直接横比。换到其他显存、CU 数或内存配置时，数字会变，方法论不变。

English— Every unlabelled number in this repo was measured on the reference machine (raw evidence logs are archived in that deployment's ops directory); anything labelled "third-party data / community-measured" is someone else's result under a different setup and is not directly comparable. On different VRAM, CU counts, or memory configs the numbers will change; the method won't.

## 许可证 · License

MIT — 见 LICENSE / See LICENSE.
