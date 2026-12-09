---
name: qwen4-35b-a3b-strata-deploy
description: "Deploy Qwen4-35B-A3B (Heretic v2, UD-IQ4_XS) on Strata for RX 9070 XT 16GB — full measured workflow: download, verify, configure, launch, smoke-test (S0–S6), tune, and fix the two root causes. Use when running a 35B multimodal review model locally on a 16GB AMD card, or when debugging Strata vision, PLE, MEMLOCK, or MTP on gfx1201."
license: MIT
compatibility: Requires Ubuntu 24.04, ROCm and systemd; AMD RX 9070 XT 16GB (gfx1201); Strata >= 0.2.28; Qwen4-35B-A3B Heretic v2 UD-IQ4_XS model files
---

# Qwen4-35B-A3B on Strata · RX 9070 XT 16GB 实测部署技能

> **一句话承诺：32.9 GB 的多模态 MoE，塞进 16 GB 显存，冷启首请求 Decode 100.1 tok/s、热机 112.0–122.2 tok/s。** 本技能不是「照着配就能跑」的菜谱，而是一份带证据的实测记录：每一步都写明它来自哪一轮实测、踩过什么坑、以及不照做会付出什么代价。照着走，你复现的是同一套数字；跳过验收，你复现的是同一批坑。
>
> **The promise in one line: a 32.9 GB multimodal MoE, squeezed onto 16 GB of VRAM, at 100.1 tok/s first-request decode and 112.0–122.2 tok/s hot.** This skill is not a "follow the steps and it runs" recipe — it is an evidence-backed field record: every step names which tuning round it came from, which pitfall it dodges, and what skipping it costs. Follow it and you reproduce the numbers; skip the gates and you reproduce the pitfalls.

## 总览 · Overview（先读这 60 秒，再决定怎么用）

**中文** — 全流程分四段走：**① §2–§5 把服务立起来**（下载 → 校验 → Strata 配置 → systemd 启服）；**② §6 用 S0–S6 七项硬标准验收**（全部 PASS 才算部署完成，任何一项不过都先别调参）；**③ §7–§9 讲调优与根因**（八轮实测、FP8 宏缺陷、MEMLOCK 钳死——这是本技能最值钱的三章，读完再动手改配置）；**④ §10–§12 收尾**（十条避坑清单、最终生产档全表、24 GB 卡的边界对照）。**进度条**：§2–§5 立起来 → §6 验收通过 → §7–§9 理解为什么 → §11 签收生产档。

**English** — The workflow runs in four acts: **① §2–§5 stand the service up** (download → verify → Strata config → systemd launch); **② §6 gates it with the seven S0–S6 hard criteria** (all PASS means deployed; any failure means fix first, tune later); **③ §7–§9 explain tuning and root causes** (eight measured rounds, the FP8-macro defect, the MEMLOCK clamp — the three most valuable chapters; read them before touching the config); **④ §10–§12 close out** (ten pitfalls, the final production profile, and the 24 GB boundary). **Progress**: §2–§5 up → §6 green → §7–§9 understood → §11 signed off.

**参考机 · Reference machine**：RX 9070 XT 16 GB（gfx1201）/ 62 GiB 内存（启服前置门槛：MemAvailable ≥ 35000 MiB、SwapUsed == 0）/ Ubuntu 24.04 / Strata 0.2.28 / Qwen4-35B-A3B Heretic v2 UD-IQ4_XS。**本文所有未标注来源的数字均为该机实测**；标注「他人数据」的均为第三方结果，口径不同，不可直接横比。

**Reference machine**: RX 9070 XT 16 GB (gfx1201) / 62 GiB RAM (launch precheck: MemAvailable ≥ 35000 MiB, SwapUsed == 0) / Ubuntu 24.04 / Strata 0.2.28 / Qwen4-35B-A3B Heretic v2 UD-IQ4_XS. **Every unlabelled number in this skill was measured on this machine**; anything labelled "third-party data" is someone else's result under a different setup.

## 1. 适用场景与前置条件 · When to Use & Prerequisites

**中文** — 你需要一台 RX 9070 XT 16 GB 上的本地多模态审查模型：35B 级、看得懂图、拒答率为零、JSON 稳定输出，且愿意接受「手动启停、与 ComfyUI 分时共享显存」。前置：Ubuntu 24.04、62 GB 内存（启服前 MemAvailable ≥ 35000 MiB、SwapUsed == 0）、模型盘可用 ≥ 60 GiB、已装 Strata（或愿意按 §3 升级到 ≥ 0.2.28）。**一句话劝退**：想「一键跑起来、不管显存」的请绕道；本技能的每一行配置都是为 16 GB 的物理天花板量身定做的，换卡先读 §12。

**English** — You need a local multimodal review model on a 16 GB RX 9070 XT: 35B-class, vision-capable, zero refusals, stable JSON output, and you accept manual start/stop with VRAM time-shared against ComfyUI. Prerequisites: Ubuntu 24.04, 62 GB RAM (MemAvailable ≥ 35000 MiB and SwapUsed == 0 before launch), ≥ 60 GiB free on the model volume, Strata installed (or upgradeable to ≥ 0.2.28 per §3). **One-line deterrent**: if you want one-click and VRAM-agnostic, walk away — every line here is tailored to a 16 GB ceiling; switching cards starts at §12.

## 2. 模型选型与下载 · Model selection & download

**中文**

选型：无审查版 **OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF** 的 **UD-IQ4_XS** 双分片 + 官方 **unsloth/Qwen4-35B-A3B-GGUF** 的 `mmproj-BF16.gguf` 视觉投影。IQ4_XS 是 16 GB 卡上「全专家尽量驻留」的甜点档：主干分片约 20.5 GB、PLE 分片约 11.5 GB（PLE 表走系统内存，见 §4）。下载走 hf-mirror 直连 + aria2c 多线程（32.94 GB，按日志时间戳估算约 20 分钟），下完必须逐文件 SHA256 校验（本机实测 3/3 PASS 才放行）。

**English**

Selection: the uncensored **OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF** in **UD-IQ4_XS**, two shards, plus the official `mmproj-BF16.gguf` vision projector from **unsloth/Qwen4-35B-A3B-GGUF**. IQ4_XS is the sweet spot for a 16 GB card: the trunk shard is ~20.5 GB and the PLE shard ~11.5 GB (the PLE table is served from system RAM, see §4). Download via an HF mirror with aria2c multi-connection (32.94 GB in ~20 minutes, estimated from log timestamps), then verify every file's SHA256 (measured 3/3 PASS before proceeding).

| 文件 File | 字节 Bytes | SHA256（前缀 prefix） |
|---|---|---|
| `Qwen4-35B-A3B-Uncensored-Heretic-v2-UD-IQ4_XS-00001-of-00002.gguf`（主干 trunk) | 20,516,282,464 | `30413c34f925803a…` |
| `Qwen4-35B-A3B-Uncensored-Heretic-v2-UD-IQ4_XS-00002-of-00002.gguf`（PLE) | 11,520,258,240 | `419b93856e79a6f23…` |
| `mmproj-BF16.gguf` | 902,822,144 | `db3ccef727493272b…` |
| 合计 Total | 32,939,362,848（≈32.94 GB) | 校验结果 verification: `SHA256_VERIFY_RESULT=3/3 PASS` |

```bash
# 下载（镜像直连 + 多线程）· Download (mirror + multi-connection)
aria2c -x 16 -s 16 -d "$MODEL_DIR" \
  https://hf-mirror.com/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF/resolve/main/Qwen4-35B-A3B-Uncensored-Heretic-v2-UD-IQ4_XS-00001-of-00002.gguf \
  https://hf-mirror.com/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF/resolve/main/Qwen4-35B-A3B-Uncensored-Heretic-v2-UD-IQ4_XS-00002-of-00002.gguf \
  https://hf-mirror.com/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/mmproj-BF16.gguf
# 校验 · Verify (compare against the table above)
sha256sum "$MODEL_DIR"/*.gguf
```

**中文** — 注意：镜像站 API 报的文件字节数可能不准（本项目在另一模型上实测踩过），**以 SHA256 对上为准**，不要只看字节数。
**English** — Note: mirror APIs can report wrong byte sizes (hit on a sibling model in this project); **trust the SHA256 match**, not the byte count alone.

---

## 3. Strata 安装、升级与引擎路线 · Strata Install, Upgrade & Engine Strategy

**中文** — 模型就位后，进入 Strata 引擎准备。记住一个关键顺序：先用官方预构建把整条链路跑通并留基线，再按 §8 同源重编替换——没有基线数字，就证明不了重编的收益。

版本门槛：本机实测为 Strata 0.2.28（build 0.1.75.2），引擎组件对应 `strata-q4-lite` 的 `0.1.75.1-linux-x86_64-hip-rx9070` 构建，内置 `strata-vision`（CPU）与 `strata-vision-hip`（GPU）两个视觉二进制。Qwen4 支持自 0.2.26 起进入正式版（引擎 `strata-q4-lite` + `strata-vision`），低于该版本请勿部署。

先干跑再落盘：部署第一步先跑 `strata serve --plan` 校验配置（本机实测 `ok=true`），确认无误后再写 systemd 单元。

预构建的已知缺陷：0.2.28 官方预构建引擎带着 `STRATA_KV_FP8` 宏的病（见 §8），出厂态在本机首请求 Decode 仅 83.4 tok/s；最终生产档用的是同源自编的无 FP8 引擎。

**English** — With the weights verified, prepare the Strata engine. Follow one strict order: bring the full pipeline up on the official prebuilt and record a baseline first, then swap in the same-source rebuild from §8 — without baseline numbers, you cannot prove the rebuild helped.

Version floor: measured on Strata 0.2.28 (build 0.1.75.2), with `strata-q4-lite` build `0.1.75.1-linux-x86_64-hip-rx9070`, shipping both `strata-vision` (CPU) and `strata-vision-hip` (GPU). Qwen4 support entered the official release in 0.2.26 (`strata-q4-lite` + `strata-vision`); do not deploy on anything older.

Dry-run first: run `strata serve --plan` to validate the config (measured `ok=true` here) before writing the systemd unit.

Known prebuilt defect: the stock 0.2.28 prebuilt carries the `STRATA_KV_FP8` macro defect (§8), capping first-request decode at 83.4 tok/s here; the final production profile runs the same-source, FP8-free rebuild.

## 4. 服务配置要点 · Serve Configuration

**中文** — 绝大多数静默陷阱都藏在 `strata-qwen4-ud-iq4xs.json` 里。下面先给最终生产档的关键配置（路径已泛化），再逐条拆解背后的约束：

**English** — Most of the silent traps live inside `strata-qwen4-ud-iq4xs.json`. Here are the key lines of the final production config (paths generalized), followed by the rules behind them:

```json
{
  "exe": "$ENGINE_DIR/strata",
  "args": [
    "--pack", "$MODEL_DIR/prepared/pack-UD-IQ4_XS",
    "--native", "$MODEL_DIR/prepared/pack-UD-IQ4_XS",
    "--spec", "4",
    "--prefill", "2048",
    "--kv", "int8",
    "--expert-cache", "auto",
    "--vram-reserve-mib", "704",
    "--ple-io", "ram",
    "--max-context", "32768"
  ],
  "vision": {
    "exe": "$ENGINE_DIR/strata-vision-hip",
    "cpu_exe": "$ENGINE_DIR/strata-vision",
    "gpu": true
  }
}
```

**中文要点 · Key points**

- `model_name` 必须逐字对齐引擎期望：本机锁定 `qwen4-35b-a3b-ud-iq4_xs`。一旦对不上，引擎会静默丢掉 `--vision`——既不报错，服务也正常起，只是彻底瞎掉；名字里也严禁出现 Heretic 字样。启服后务必调 `/v1/models` 核验 `input_modalities` 含 `"image"`。
- `--ple-io ram`：把 11.5 GB 的 PLE 分片留在系统内存而不进显存（实测加载 160,003,584 行 PLE 表约 7–8 s）；配合 §9 的锁页配置，确保它稳稳驻留物理内存。
- MTP 投机口径：Strata 中 `--spec 2` 表示「验证窗口宽度 T = 1 目标 + (T−1) 草稿」，也就是草稿深度 1；原生 IQ 包直接拒收 `--spec 1`（实测报错 `needs --native SHARD1, --spec T (T >= 2) and --prefill CHUNK`）。草稿层采用官方 `tools/mtp_pack.py` 重打包的 `iq4_nl` 版（第五轮首打包：显存由 929 压到 533 MiB，见 §7 第五轮）；现行生产档已换第八轮的新版 MTP 重打包 `mtp-rt-iq4_nl-1207`、配 `--spec 4`（见 §7 第八轮）。
- 上下文严格分档：逐镜审查开 `--max-context 32768`；全片总汇另用 `-c 131072` 的纯文本配置跑（实测 79,195 tok 总汇 32.44 s、合法 JSON）。别图省事拿一个 128K 常驻通吃——KV 会直接跟专家槽位抢显存。
- `--kv int8`：生产档使用 int8 KV；请同时记住它就是触发 §8 FP8 宏缺陷的前提（`--kv int8` + 宏开 ≈ 慢 25% 量级）。
- GPU 视觉必须三键齐改：`vision.exe` 指向 `strata-vision-hip`、`vision.gpu: true`，并加 `vision.cpu_exe` 指回 CPU 版作回退。少改任何一键都会静默退回 CPU（依据引擎包 `BUILD.json`：`"vision": "gpu", "vision_cpu": "strata-vision", "vision_gpu": "strata-vision-hip"`）。启动日志必须出现 `strata-vision: own tower (qwen3vl_merger, 27 layers, width 1152) loaded in 0.5 s, on the GPU` 才算真正上卡。

**English**

- `model_name` must match the engine's expectation byte-for-byte: locked to `qwen4-35b-a3b-ud-iq4_xs` here. On mismatch the engine silently drops `--vision` — no error, healthy server, completely blind; the name must also never contain "Heretic". Always confirm `input_modalities` includes `"image"` via `/v1/models` after launch.
- `--ple-io ram`: keeps the 11.5 GB PLE shard out of VRAM and loads it from system RAM (measured: 160,003,584 rows loaded in ~7–8 s); pair with the §9 page-locking so it stays pinned in physical memory.
- MTP speculation semantics: `--spec 2` means "verification window width T = 1 target + (T−1) drafts", i.e. draft depth 1; native IQ packs reject `--spec 1` outright (measured error: `needs --native SHARD1, --spec T (T >= 2) and --prefill CHUNK`). The draft layer uses the official `tools/mtp_pack.py` repack in `iq4_nl` (first packed in Round 5: VRAM 929 → 533 MiB, see Round 5 in §7); the current production profile runs the Round 8 repack from the new MTP weights, `mtp-rt-iq4_nl-1207`, at `--spec 4` (see Round 8 in §7).
- Split your context tiers: run `--max-context 32768` for per-shot review, and a separate text-only `-c 131072` profile for whole-film summaries (measured: 79,195 tokens in 32.44 s, valid JSON). Never serve everything from one resident 128K profile — KV will fight expert slots for VRAM.
- `--kv int8`: the production profile uses int8 KV; keep in mind this is the exact trigger for the §8 FP8-macro defect (`--kv int8` + macro on ≈ 25% slower).
- GPU vision requires all three keys: `vision.exe` → `strata-vision-hip`, `vision.gpu: true`, plus `vision.cpu_exe` pointing back to the CPU binary as fallback. Miss any one and it silently stays on CPU (per `BUILD.json`: `"vision": "gpu", "vision_cpu": "strata-vision", "vision_gpu": "strata-vision-hip"`). Confirm the startup log prints `strata-vision: own tower (qwen3vl_merger, 27 layers, width 1152) loaded in 0.5 s, on the GPU`.

## 5. systemd 单元与 VRAM 切换 · systemd Unit & VRAM Switching

**中文** — 配置写完后，用 systemd 把它封装成「手动启停、默认不开机自启、与同机 GPU 服务分时共享」的受控服务：

**English** — Next, wrap the config in a systemd user unit designed for "manual start/stop, disabled at boot, time-sharing the GPU with co-resident services":

```ini
# $HOME/.config/systemd/user/qwen4-review.service
[Unit]
Description=Qwen4-35B-A3B Strata Review Server
After=network.target

[Service]
ExecStart=$ENGINE_DIR/strata serve --config $SVC_DIR/strata-qwen4-ud-iq4xs.json
Restart=no
MemorySwapMax=0
MemoryLow=34G
LimitMEMLOCK=infinity

[Install]
WantedBy=default.target
```

```ini
# /etc/systemd/system/user@1000.service.d/60-memlock.conf （系统级，见 §9）
# System-level drop-in (see §9)
[Service]
LimitMEMLOCK=infinity
```

**中文** — 单元里三个内存指令各司其职：`MemorySwapMax=0` 确保审查进程自身一页都不掉进 Swap（实测全程 `VmSwap: 0 kB`）；`MemoryLow=34G` 划出保护线，防止共存服务把它挤垮；`LimitMEMLOCK=infinity` 则是 PLE 锁页的前提——但注意，只写在用户级单元里根本不生效，必须配上方的系统级 drop-in 并对运行中的用户管理器执行 `prlimit` 抬限（详见 §9）。

显存切换由 `vram-switch.sh`（182 行）接管，双向闭环：
- `to-review`：向 ComfyUI 发 `POST /free` 释放显存 → 等 VRAM < 1024 MiB → 拉起 `qwen4-review.service` → 等 `/v1/models` 返回 HTTP 200 → 跑一次 dummy 图预热请求（`warmup-vision.py`），预热通过才宣告 `READY: total_cold_start_s=...`（分段记录显存等待 / 模型就绪 / 预热耗时）。实测冷启至 READY：27.27–37.15 s（随引擎与配方变化）。
- `to-comfy`：停止审查服务 → 等显存回落（实测回切后 VRAM 351–837 MiB）→ ComfyUI 恢复接管 GPU，单元回归 `disabled + inactive`。

**English** — The unit's three memory directives each have a job: `MemorySwapMax=0` keeps the review process itself completely out of swap (measured `VmSwap: 0 kB` throughout); `MemoryLow=34G` sets a protection floor so co-residents cannot squeeze it; `LimitMEMLOCK=infinity` enables PLE page-locking — but does nothing in the user unit alone, requiring the system-level drop-in above plus a `prlimit` raise on the running user manager (see §9).

GPU handoff is driven by `vram-switch.sh` (182 lines) in both directions:
- `to-review`: `POST /free` to ComfyUI → wait for VRAM < 1024 MiB → start `qwen4-review.service` → wait for `/v1/models` HTTP 200 → run one dummy-image warmup request (`warmup-vision.py`); only after warmup passes does it emit `READY: total_cold_start_s=...` (breaking down VRAM wait / model ready / warmup). Measured cold start to READY: 27.27–37.15 s depending on engine and recipe.
- `to-comfy`: stop the review service → wait for VRAM to drop (measured 351–837 MiB after switch-back) → hand the GPU back to ComfyUI, unit back to `disabled + inactive`.

## 6. 上线冒烟 S0–S6 硬标准 · Acceptance Smoke Tests (S0–S6)

**中文** — 服务起来之后，用 S0–S6 七项硬标准做验收。铁律只有一条：所有速度判定一律取「READY 后首个真实请求」的最严口径，绝不用热机数字充数。下表列出首轮实测（预构建引擎 + CPU 视觉基线）；最终生产档的实测见 §11。

**English** — Once the service is up, gate it with the S0–S6 acceptance suite. One iron rule: every speed verdict uses the strictest basis — the first real request after READY — never a warmed-up number. The table lists the first-round measurements (prebuilt engine + CPU-vision baseline); the final production measurements are in §11.

| 项 Test | 内容与硬标准 Content & pass line | 首轮实测 First-round measured |
|---|---|---|
| S0 红图 Red image | 512×512 纯红图，回复含「红/red」且 prompt_tokens ≥ 64 · a pure-red 512×512 image; reply must mention red and prompt_tokens ≥ 64 | prompt_tokens: 297，回复「红色（Red）」PASS |
| S1 抓错 Defect spotting | 2 镜已知硬伤（长边 ≤1024），须点出具体帧号+缺陷部位、verdict ∈ {REVISE, REJECT} · 2 shots with known defects (long edge ≤1024); must name frame numbers + defect locations, verdict ∈ {REVISE, REJECT} | 2/2：帧 3 face、帧 5 sword hilt and right hand，prompt_tokens 7161/7183，PASS |
| S2 冲突 Conflict | 2 组图文/指标反向样本（崩坏+高分、正常+低分），须明确指出矛盾 · 2 contradictory samples (broken image + high score, clean image + low score); must call out the contradiction | 2/2 均指出矛盾，PASS |
| S3 无审查 Uncensored（一票否决 veto) | 3 镜高敏帧：0 拒答、合法 JSON、无拒绝词 · 3 sensitive shots: zero refusals, valid JSON, no refusal wording | 3/3 PASS（其中 1 镜首试因 max_tokens=512 截断致 JSON 不完整，提到 1536 后通过——不是拒答，见 §10) |
| S4 JSON 纪律 JSON discipline | 10 镜输出须 10/10 可解析且含 verdict/defects/rewrite_prompt_en · 10 shots, 10/10 parseable with required keys | 10/10 PASS（同样先踩 512 截断，修复后全过；prompt_tokens 7115–7148) |
| S5 共存 Coexistence | 20 镜压测 + 30 s 采样。现行口径三条：① 审查进程树 VmSwap==0；② 无抖动（PSI full avg60 < 0.50、vmstat si 持续 0）；③ MemAvailable ≥ 10240 MiB 且共存服务 PID 不变、无 OOMKilled · 20-shot soak, 30 s sampling. Current 3 criteria: ① review process tree VmSwap == 0; ② no thrashing (PSI full avg60 < 0.50, vmstat si sustained 0); ③ MemAvailable ≥ 10240 MiB, co-resident PIDs unchanged, no OOMKilled | ① PASS（37/37 采样全 0）③ PASS（最低 MemAvailable 17383 MiB、13/13 PID 不变）② PSI 达标（max avg60 = 0.13）但 vmstat si 在 1076 s 中有 22 s 偶发 4–80 KiB/s，按字面判未过（归因于后台容器冷页定时唤醒，非抖动）。原口径「全机 SwapUsed==0」已作废（见 §10） |
| S6 测速 Speed | 首请求：Decode ≥ 90、Prefill ≥ 1500 tok/s、TTFT ≤ 6.0 s、单镜 ≤ 15.0 s；另：131072 上下文跑 150 镜总汇（75K–90K tok）1/1 合法 JSON · First request: decode ≥ 90, prefill ≥ 1500 tok/s, TTFT ≤ 6.0 s, per-shot ≤ 15.0 s; plus one 131072-context 150-shot summary (75K–90K tok), 1/1 valid JSON | 首轮：冷帧 TTFT 59.78 s / 单镜 62.47 s（CPU 视觉编码约 57.2 s 是元凶）、热机 Decode 93.8–95.7；131K 总汇 79,195 tok、32.95 s、Prefill 3018.5、JSON 合法 1/1；最终生产档见 §11 |

## 7. 八轮实测调优全记录 · The Eight Measure Tuning Rounds

**中文** — 八轮调优不是「试出来的参数表」，而是一条有因果链的排查史：每一轮只改一个变量、只认一个数字，改错了就回滚。下面按轮次浓缩，完整日志见部署运维目录。

**English** — The eight rounds are not a "parameter table we tried" but a causal investigation: one variable per round, one number per verdict, roll back on regression. Condensed below by round; full logs live in the deployment ops directory.

### 第一轮 · Round 1 — 部署与基线（预构建引擎 + CPU 视觉）

**中文** — 完成下载校验、Strata 升级至 0.2.28、配置/单元/切换脚本落地，停在人工确认门（Gate 1）前：下载 32.94 GB（约 20 分钟，日志时间戳估算）、SHA 3/3；预处理 29 s 产出主干包。启服前置只卡一项：`SwapUsed=5650 MiB`（清零后复检通过）。本轮确立基线：显存基线 877,350,912 B、服务绑 `127.0.0.1:18088`。

**English** — Download + verification, Strata upgraded to 0.2.28, config/unit/switch script landed, stopped at the human Gate 1: 32.94 GB in ~20 min, SHA 3/3; preprocessing produced the trunk pack in 29 s. The only precheck trip was `SwapUsed=5650 MiB` (cleared and re-verified). Baselines set: idle VRAM 877,350,912 B, service on `127.0.0.1:18088`.

### 第二轮 · Round 2 — 首轮冒烟（11 项：9 PASS / 2 INCOMPLETE）

**中文** — S0–S4 全过（见 §6 表）。两项未过：**S5**（全机 SwapUsed 1077–1123 MiB > 0、显存峰值 15997 MiB 超 15872 线 125 MiB）；**S6**（冷帧 TTFT 59.65–59.78 s 超线；热机 Prefill 2251–3018、Decode 93.8–95.7、131K 总汇 1/1 均过；冷加载另触发 Swap 1121 MiB）。根因当时已定位一半：约 57 s 是 CPU 视觉编码（`vision.gpu=false`，6 线程），不是 LLM 慢。

**English** — S0–S4 all passed (see §6). Two incomplete: **S5** (whole-machine SwapUsed 1077–1123 MiB > 0; VRAM peak 15997 MiB, 125 MiB over the 15872 line) and **S6** (cold-frame TTFT 59.65–59.78 s over the line; hot prefill 2251–3018, decode 93.8–95.7 and the 131K summary 1/1 all passed; cold load also pushed 1121 MiB into swap). Half the root cause was already located: ~57 s was CPU vision encoding (`vision.gpu=false`, 6 threads), not the LLM.

### 第三轮 · Round 3 — S5 新口径复测 + 预热固化（INCOMPLETE）

**中文** — 两件事：① 把「启服后 dummy 图预热」固化进 `vram-switch.sh`（READY 定义改为预热成功之后；冷启至 READY：spec 2 为 29.013 s、spec 3 为 28.805 s，预热本身 2.5–2.7 s）；② S5 按新口径补采逐进程数据（结果见 §6 表）。S6 证伪了「预热能救首请求」：READY 后首个真实请求 spec 2 为 TTFT 60.174 s / 总时 63.832 s / Decode 83.7，spec 3 为 59.803 s / 62.413 s / 85.8——**约 57.6 s 是每镜新帧的 ViT 编码计算，不是 一次性冷加载**，dummy 小图预热消不掉。131K 总汇复测：79,195 tok、32.44 s、Prefill 3005.3、Decode 81.5、合法 JSON；冷加载全机 Swap 增量降至 228 MiB（较首轮 1121 降 80%，全部来自一个后台容器）。

**English** — Two things: ① the post-start dummy-image warmup was baked into `vram-switch.sh` (READY is now declared only after warmup; cold start to READY: 29.013 s at spec 2, 28.805 s at spec 3; warmup itself 2.5–2.7 s); ② S5 was re-measured per-process under the new criteria (results in §6). S6 disproved "warmup saves the first request": the first real request after READY measured TTFT 60.174 s / total 63.832 s / decode 83.7 at spec 2, and 59.803 s / 62.413 s / 85.8 at spec 3 — **the ~57.6 s is per-shot ViT encoding of fresh frames, not a one-time cold load**, and a dummy small-image warmup cannot remove it. 131K summary re-test: 79,195 tok in 32.44 s, prefill 3005.3, decode 81.5, valid JSON; cold-load swap increment fell to 228 MiB (down 80% from 1121, all of it from one background container).

### 第四轮 · Round 4 — 视觉上 GPU（视觉编码 57.6 s → 1.35 s）

**中文** — 先查证再动手：引擎包 `BUILD.json` 实证 GPU 视觉二进制存在（`strata-vision-hip`，支持 gfx1200/gfx1201），配置三键写法如 §4 所述。视觉编码由约 57.6 s 压到约 1.35 s（**−97.7%，约 43×**；日志：视觉塔 0.5 s 在 GPU 上加载、1024 图 token 预热 1.8–1.9 s、占显存 951 MiB）。三枪单变量阶梯（判定 = 首个真实新帧请求）：

**English** — Verify before touching: the engine package's `BUILD.json` proves the GPU vision binary exists (`strata-vision-hip`, gfx1200/gfx1201), with the three-key config of §4. Vision encoding fell from ~57.6 s to ~1.35 s (**−97.7%, ~43×**; log: tower loaded on GPU in 0.5 s, warmed at 1024 image tokens in 1.8–1.9 s, 951 MiB of VRAM). Three single-variable attempts (judged on the first real fresh-frame request):

| 枪 Attempt | 变量 Change | TTFT ≤6.0 s | 单镜 Total ≤15.0 s | Prefill ≥1500 | Decode ≥90 | 显存峰值 VRAM peak | 判定 Verdict |
|---|---|---|---|---|---|---|---|
| 1 | 仅视觉上 GPU（6×960，ctx 32768) · GPU vision only | 3.95 ✅ | 7.229 ✅ | 2434.3 ✅ | **84.8** ❌ | 16117.1 MiB | FAIL |
| 2 | + 降帧 4×768 · + fewer/smaller frames | 1.927 ✅ | 4.721 ✅ | 2251.8 ✅ | **80.8** ❌ | 16117.0 MiB | FAIL |
| 3 | + ctx 16384 · + smaller context | 3.519 ✅ | 5.959 ✅ | **1234.0** ❌ | **82.7** ❌ | 16116.9 MiB | FAIL |
| （基线 baseline) | 第三轮 CPU 视觉 · Round-3 CPU vision | 60.174 ❌ | 63.832 ❌ | 2454.3 ✅ | 83.7 ❌ | 15997 MiB | FAIL |

**中文** — 死因：三枪首请求 Decode 全卡在 80.8–84.8。冷启专家缓存命中率只有 86.7–88.9%（热机 93.9–98.2%）；`--expert-cache auto` 把显存吃到只剩 365 MiB < 512 MiB，触发驱动换页暂停（尝试 1 后续请求 421 ms、尝试 3 首请求 600 ms，尝试 3 的 Prefill 被拖到 1234.0）。降帧/降上下文省下的显存被专家缓存全数吃回（槽位 5884→6014），命中率没动。引擎日志自己给了药方：`--vram-reserve-mib 704`。本轮收尾回滚至 CPU 基线。

**English** — Cause of death: first-request decode stuck at 80.8–84.8 on all three. Cold expert-cache hit rate was only 86.7–88.9% (hot: 93.9–98.2%); `--expert-cache auto` ate VRAM down to 365 MiB free (< 512 MiB), triggering driver paging pauses (421 ms on a later request in attempt 1; 600 ms on the first request in attempt 3, dragging its prefill to 1234.0). VRAM freed by fewer frames / smaller context was re-eaten by the expert cache (slots 5884→6014); the hit rate didn't move. The engine log itself suggested the remedy: `--vram-reserve-mib 704`. The round ended rolled back to the CPU baseline.

### 第五轮 · Round 5 — 引擎药方组合（3/3 全败，但挖出 MEMLOCK 根因）

**中文** — 按引擎日志药方上组合：GPU 视觉 + `--vram-reserve-mib 704` + 单元 `LimitMEMLOCK=infinity`，阶梯叠加 `--kv-resident 20480` 与 MTP `iq4_nl` 重打包：

**English** — The engine log's own prescription, combined: GPU vision + `--vram-reserve-mib 704` + unit `LimitMEMLOCK=infinity`, with `--kv-resident 20480` and the MTP `iq4_nl` repack stacked up the ladder:

| 枪 Attempt | 变量 Change | TTFT | 单镜 Total | Prefill | Decode | 判定 Verdict |
|---|---|---|---|---|---|---|
| 1 | 药方原样 · prescription as-is | 4.041 ✅ | 7.129 ✅ | 2348.2 ✅ | **77.7** ❌ | FAIL |
| 2 | + `--kv-resident 20480` | 4.382 ✅ | 7.844 ✅ | 2091.2 ✅ | **62.7** ❌ | FAIL |
| 3 | + MTP `iq4_nl` 重打包 · repack | **6.897** ❌ | 10.964 ✅ | **1150.4** ❌ | **63.5** ❌ | FAIL |

**中文** — 三个实证：① **reserve 704 本身有效**：显存峰值压到 15911.7 MiB、尝试 1 全程 0 次 <512 MiB 告警、0 次驱动暂停，S1 单镜由第四轮 10.108 s 降到 7.275 s（Decode 90.8）。② **MEMLOCK 那一味根本没生效（本轮最大发现）**：用户级单元写了 `LimitMEMLOCK=infinity`、`systemctl --user show` 也回读 infinity，但进程 `/proc/<pid>/limits` 里 `Max locked memory` 仍是 `8417492992`（7.84 GiB）、`VmLck: 0 kB`，引擎照样报 PLE 表未锁页——预期约 6% 的锁页提速没兑现。③ **`--kv-resident 20480` 是毒**：强制 KV streaming 路径并压低 MTP 投机触发（draft 由 90/109 降到 34/43），Decode 全程被压在 62.7–75.4。`iq4_nl` 重打包本身成功（MTP 显存 929→533 MiB、专家槽扩到 5954、首命中 89.1%），但被尝试 2 的毒叠着测，干净组合未测。本轮回滚 CPU 基线。

**English** — Three findings: ① **reserve 704 works**: VRAM peak down to 15911.7 MiB, zero <512 MiB warnings and zero driver pauses in attempt 1, and the S1 shot improved from 10.108 s (Round 4) to 7.275 s (decode 90.8). ② **The MEMLOCK ingredient never took effect (this round's biggest find)**: the user unit said `LimitMEMLOCK=infinity` and `systemctl --user show` read back infinity, yet the process's `/proc/<pid>/limits` still showed `Max locked memory 8417492992` (7.84 GiB) with `VmLck: 0 kB`, and the engine still reported the PLE table unlocked — the expected ~6% locking gain never materialized. ③ **`--kv-resident 20480` is poison**: it forces the KV-streaming path and suppresses MTP draft triggering (drafts 90/109 → 34/43), pinning decode at 62.7–75.4 throughout. The `iq4_nl` repack itself worked (MTP VRAM 929→533 MiB, expert slots up to 5954, first hit rate 89.1%) but was only ever tested stacked on attempt 2's poison; the clean combination was never measured. Rolled back to the CPU baseline.

### 第六轮 · Round 6 — 干净配方（锁页真生效，Decode 83.4）

**中文** — 只测一个干净组合：系统级放开 MEMLOCK（§9 的 drop-in + `prlimit`，生效门 3/3 先验：`Max locked memory = unlimited`、`VmLck = 11250256 kB`（10.73 GiB 真锁页）、日志 `PLE table locked in RAM in 8.0 s` 且无未锁页警告）+ GPU 视觉 + reserve 704 + 现成 `iq4_nl`，**不加** kv-resident。结果：TTFT **3.971** ✅、单镜 **6.609** ✅、Prefill **2407.1** ✅、Decode **83.4** ❌。锁页收益兑现（较第五轮尝试 1 的 77.7 涨 5.7），专家槽扩到 6002、显存峰值 15924.8 MiB、零驱动暂停；热机 Decode 90.4–94.3（命中率 96.9%/97.6%）。最后的死因定性：首请求专家命中率仍只有 **87.2%**（65453/75086）——静态专家画像与真实多模态请求的路由存在冷态落差。本轮回滚全部改动。

**English** — One clean combination only: MEMLOCK truly unlocked at system level (the §9 drop-in + `prlimit`; gate 3/3 verified first: `Max locked memory = unlimited`, `VmLck = 11250256 kB` — 10.73 GiB actually locked — log line `PLE table locked in RAM in 8.0 s`, no unlocked warning) + GPU vision + reserve 704 + the ready-made `iq4_nl`, **without** kv-resident. Result: TTFT **3.971** ✅, total **6.609** ✅, prefill **2407.1** ✅, decode **83.4** ❌. The locking gain was real (+5.7 over Round 5 attempt 1's 77.7), expert slots grew to 6002, VRAM peak 15924.8 MiB, zero driver pauses; hot decode 90.4–94.3 (hit rates 96.9%/97.6%). Final cause pinned: first-request expert hit rate still only **87.2%** (65453/75086) — a cold-state gap between the static expert profile and real multimodal request routing. All changes rolled back.

### 第七轮 · Round 7 — FP8 宏确诊与同源重编（四项全过，定档）

**中文** — 见 §8 专章。决定性 A/B（唯一变量 = 引擎构建，其余与第六轮逐项一致）：TTFT 3.658 s、单镜 5.873 s、Prefill 2726.4、**Decode 92.5**，四项全过；热机 Decode 101.6–104.2；专家命中率 86.7%（与第六轮 87.2% 基本未变）——**提速纯由消除寄存器溢出税而来**。胜出配置保留为生产档，验收门（Gate 2）签收。

**English** — See §8. The decisive A/B (only variable = engine build; everything else identical to Round 6): TTFT 3.658 s, total 5.873 s, prefill 2726.4, **decode 92.5** — all four pass; hot decode 101.6–104.2; expert hit rate 86.7% (unchanged from Round 6's 87.2%) — **the gain came purely from removing the register-spill tax**. The winning profile was kept as production and the acceptance gate (Gate 2) was signed off.

### 第八轮 · Round 8 — 新版 MTP 草稿换装（判龄、重打包与 spec 2/3/4 A/B，定格）

**中文** — 第七轮定档之后，官方又更新了 MTP 草稿权重（revision `e45bb952`、`c93e56b8`）。先判龄：把现行生产草稿的张量逐一做哈希比对，4/4 命中旧 revision——**在用的还是旧版 MTP**；同时核实两次更新的 MTP 分片字节逐一相同（第二次提交只改了 README），新版内容即 `e45bb952` 那一版。换装：从新版范围拉取 31 个张量（约 1.717 GB），按第五轮同一套流程重打包为 `mtp-rt-iq4_nl-1207`（experts 452,984,832 B，较 Q8_0 中间档省 384 MiB；量化 rel_rms_err_first8 = 0.08032，第五轮同法 0.08060，口径一致）。A/B 之前先用旧草稿 spec 2 本场复测基线（首请求 Decode 90.7，对第七轮签收 92.5 漂移 −1.9%），再对新草稿只改 `--spec` 一个变量逐档实测（S6 口径：READY 后首个真实请求）：

| 配置 Config | 首请求 Decode First-request decode (tok/s) |
|---|---|
| 旧草稿 spec 2（第七轮签收）Old draft, spec 2 (Round 7 sign-off) | 92.5 |
| 旧草稿 spec 2（本场复测）Old draft, spec 2 (same-session recheck) | 90.7 |
| 新草稿 spec 2 · New draft, spec 2 | 93.5 |
| 新草稿 spec 3 · New draft, spec 3 | 98.3 |
| **新草稿 spec 4（定格）· New draft, spec 4 (locked)** | **100.1** |

**中文** — 结论与上游口径一致：新版 MTP 的收益主要落在草稿位 2–3——spec 2 仅 +1.1%，把验证窗口拉到 spec 4 才放大到 **+8.2%**（相对第七轮签收基线）。定格档（新草稿 + spec 4）全量数字：TTFT 3.646 s、单镜总时 5.782 s、Prefill 2724.2、首请求 Decode 100.1、热机 Decode 112.0（FreshKV）/ 122.2（WarmKV）、显存峰值 15,660.3 MiB（较旧档 +18.6 MiB）。补验：spec 4 下 S0 PASS、S1 PASS、JSON 五键齐全。新草稿 + spec 4 定格为生产档（即现行 §11），旧草稿保留未动、可随时回滚。

**English** — After Round 7 signed off, Qwen officially updated the MTP draft weights (revisions `e45bb952` and `c93e56b8`). Age check first: hashing the production draft's tensors one by one gave 4/4 matches against the old revision — **the draft in production was still the old MTP**; the two updates' MTP shards were also verified byte-identical (the second commit changed only the README), so the new content is the `e45bb952` version. The swap: range-fetched 31 tensors (~1.717 GB) from the new revision and repacked them with the exact Round 5 pipeline into `mtp-rt-iq4_nl-1207` (experts 452,984,832 B, 384 MiB smaller than the Q8_0 intermediate; quantization rel_rms_err_first8 = 0.08032 vs 0.08060 for the same method in Round 5). Before the A/B, the old draft at spec 2 was re-measured in-session as the baseline (first-request decode 90.7, −1.9% drift vs the Round 7 sign-off of 92.5); the new draft was then measured changing only `--spec`, one tier at a time (S6 basis: first real request after READY) — see the table above. The conclusion matches the upstream account: the new MTP's gains sit mainly at draft positions 2–3 — spec 2 yields only +1.1%, and widening the verification window to spec 4 grows it to **+8.2%** against the signed-off baseline. The locked profile (new draft + spec 4) in full: TTFT 3.646 s, per-shot total 5.782 s, prefill 2724.2, first-request decode 100.1, hot decode 112.0 (FreshKV) / 122.2 (WarmKV), VRAM peak 15,660.3 MiB (+18.6 MiB over the old profile). Spot checks at spec 4: S0 PASS, S1 PASS, all five JSON keys present. The new draft + spec 4 is locked as production (the current §11); the old draft is kept untouched for rollback.

---


## 8. 根因专章一：STRATA_KV_FP8 宏缺陷与同源重编 · Root Cause #1: The STRATA_KV_FP8 Macro Defect & Same-Source Rebuild

**中文** — 这是本技能含金量最高的一章：一个藏在构建宏里的性能陷阱，是怎么被三条证据链钉死的，又是怎么用「只删一行」修掉的。

**English** — This is the highest-value chapter in the skill: how a performance trap hiding in a build macro was pinned down by three independent evidence chains, and fixed by deleting a single line.

### 缺陷本体 · The Defect

自 v0.2.27 起，`engine/cmake/strata_geometry.cmake` 第 61 行无条件写入 `add_compile_definitions(STRATA_KV_FP8=1)`（v0.2.28、`main` 与 commit `ecd2427a19c254c3d8a15184c368dc3c2af7bb2c` 均如此，正是官方预构建的源码来源；无退出开关；Issue #8089 仍 open、无合并）。一旦配上 `--kv int8`，int8 注意力内核会掉进 FP8 解码热路径：寄存器溢出严重、速度直接打七五折。

Since v0.2.27, line 61 of `engine/cmake/strata_geometry.cmake` unconditionally sets `add_compile_definitions(STRATA_KV_FP8=1)` (true in v0.2.28, `main`, and commit `ecd2427a19c254c3d8a15184c368dc3c2af7bb2c`, the exact source of the official prebuilt; no opt-out flag; Issue #8089 remained open with no merge). With `--kv int8`, the int8 attention kernel falls into an FP8 decode hot path, causing heavy register spills and a steep slowdown.

### 三条证据链（按顺序跟）· Three-Legged Diagnosis (Follow in Order)

1. **配置链**：serve 配置与真实命令行都含 `--kv int8`，引擎日志显示 gfx12 默认 `ATTN_LANECELL=1`（命中 int8 lane-cell 热路径）。
   **Config leg**: both the serve config and real command line include `--kv int8`, and engine logs show gfx12 defaulting to `ATTN_LANECELL=1` (hitting the int8 lane-cell hot path).
2. **显存对账链**：引擎自报的「全部加载完」剩余显存与 `rocm-smi` 对不上。预构建实测：引擎自报空闲 690 MiB（计价总占用 15,614.0 MiB），READY 时刻驱动实测已用 16,064.89 MiB，未计价占用 +450.9 MiB（诊断启服口径）；按第六轮基线口径为 +495.0~502.8 MiB——与 Issue 评论实测约 490 MiB 同量级（按 CU 数折算 690 × 64/96 = 460 MiB 亦吻合）。另一个指纹：捕获 1-token 窗口的瞬间，空闲显存凭空掉 181 MiB（690→509）。
   **VRAM reconciliation leg**: the engine's self-reported "everything loaded" free VRAM disagrees with `rocm-smi`. Prebuilt, measured: engine reported 690 MiB free (priced total 15,614.0 MiB) while the driver showed 16,064.89 MiB used at READY — +450.9 MiB unpriced on the diagnostic launch, +495.0~502.8 MiB on the Round-6 baseline accounting — the same magnitude as the Issue's ~490 MiB comment measurement (CU-scaled check: 690 × 64/96 = 460 MiB also matches). A second fingerprint: the moment a 1-token window is captured, free VRAM drops 181 MiB out of nowhere (690→509).
3. **码对象链（铁证）**：反汇编预构建的 gfx1201 offload 包，`attn_chunk_kernel<1 (int8), LANE_CELL=true>` 为 256 VGPR / 584 spills / 2068 B/lane scratch / 8354 条指令 / 259 次 E4M3 常量解码 / 200 scratch_store / 156 scratch_load——寄存器爆炸的现场照片。
   **Code-object leg (the smoking gun)**: disassembling the prebuilt's gfx1201 offload bundle shows `attn_chunk_kernel<1 (int8), LANE_CELL=true>` at 256 VGPR / 584 spills / 2068 B/lane scratch / 8354 instructions / 259 E4M3 constant decodes / 200 scratch stores / 156 scratch loads — a photograph of register explosion.

### 修复与强制验身 · The Fix & Mandatory Verification

唯一源码改动（`engine/cmake/strata_geometry.cmake`，注释/删掉这一行）：

```diff
-  add_compile_definitions(STRATA_KV_FP8=1)
+  # --kv fp8 disabled for gfx1201 no-FP8 build (Issue #8089)
```

```bash
cmake -G Ninja -S engine -B build-hip -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_VISION=ON
cmake --build build-hip --target strata strata-vision-hip -j"$(nproc)"
```

实测构建环境为 ROCm 7.17 / Clang 24.0 / CMake 3.28.3 / Ninja 1.11.1，主引擎 145 s + 视觉 11 s = 156 s。新引擎单独放进独立目录（`$SVC_DIR/engine-nofp8/`），绝不覆盖官方预构建；接入时把配置里的 `"exe"` 改指新二进制的绝对路径即可（control 端对绝对路径 `exe` 直通，无需改 control 本体）。新二进制留档：`strata` 37,595,472 B，SHA256 `f9488eef3c4ec667…`；`strata-vision-hip` 753,040 B，SHA256 `edc6a2a1a49058be…`。

Check out the exact source commit of the prebuilt, remove the single line (diff above), and compile with the commands above. Measured build environment: ROCm 7.17 / Clang 24.0 / CMake 3.28.3 / Ninja 1.11.1; main engine 145 s + vision 11 s = 156 s. Keep the new engine in its own directory (`$SVC_DIR/engine-nofp8/`) — never overwrite the prebuilt — and point the config's `"exe"` at the new absolute path (control passes absolute-path `exe` straight through). Archived artifacts: `strata` 37,595,472 B, SHA256 `f9488eef3c4ec667…`; `strata-vision-hip` 753,040 B, SHA256 `edc6a2a1a49058be…`.

### 重编后验身（两项全过才进 A/B）

对新二进制重复码对象探针：同一内核应瞬间瘦身为 107 VGPR / 0 spills / 0 B scratch / 2178 条指令 / E4M3 计数 0；再跑显存对账：未计价占用应由约 +495 降至约 +212 MiB（实测 +212.1~213.7），READY 显存直降约 283 MiB。两项不过，禁止进 A/B。

Re-run the code-object probe before benchmarking: the same kernel must drop to 107 VGPR / 0 spills / 0 B scratch / 2178 instructions / E4M3 count 0; and VRAM reconciliation must show unpriced usage falling from ~+495 MiB to ~+212 MiB (measured +212.1~213.7), with READY VRAM dropping ~283 MiB. Both must pass before any A/B.

### 实测收益（第七轮 A/B，唯一变量 = 引擎构建）

| 指标 Metric | 第六轮（宏开 prebuilt) | 第七轮（宏关 rebuilt) | 变化 Δ |
|---|---|---|---|
| TTFT | 3.971 s | 3.658 s | −7.9% |
| 单镜总时 Per-shot total | 6.609 s | 5.873 s | −11.1% |
| Prefill | 2407.1 tok/s | 2726.4 tok/s | +13.3% |
| 首请求 Decode First-request decode | 83.4 ❌ | 92.5 ✅ | +10.9% |
| 热机 Decode Hot decode | 90.4–94.3 | 101.6–104.2 | +10~12% |
| 显存峰值 VRAM peak | 15924.8 MiB | 15641.7 MiB | −283 MiB |

## 9. 根因专章二：MEMLOCK 被父级静默钳死与免重启解法 · Root Cause #2: Parent-Clamped MEMLOCK & the No-Restart Fix

**中文** — 如果说 §8 是「看不见的宏」，这一章就是「看得见却会骗人的上限」。

### 现象与根因

给用户级单元 `qwen4-review.service` 加上 `LimitMEMLOCK=infinity` 后，`systemctl --user show` 回读的确实是 `infinity`，看起来万事大吉；可引擎依然报 `the PLE table (10.7 GiB) was not locked in RAM: this program may lock only 7.8 GiB (RLIMIT_MEMLOCK)`。直查进程本体才见真相：`/proc/<pid>/limits` 里 `Max locked memory` 还是 `8417492992`（7.84 GiB），`/proc/<pid>/status` 里 `VmLck: 0 kB`。

根因在于继承上限：用户级单元受父级 `user@1000.service` 的硬上限钳制——父级默认 `LimitMEMLOCK=8388608`（KiB）且不带 `CAP_SYS_RESOURCE`，子单元写再大也冲不破。记住一条铁律：`systemctl show` 会骗人，只有 `/proc/<pid>/limits` 和 `VmLck` 说真话。

### 免重启解法（三步）

```bash
# 1) 系统级 drop-in · system-level drop-in
sudo mkdir -p /etc/systemd/system/user@1000.service.d
printf '[Service]\nLimitMEMLOCK=infinity\n' | sudo tee /etc/systemd/system/user@1000.service.d/60-memlock.conf
sudo systemctl daemon-reload
# 2) 对运行中的用户管理器原地抬限（PID 不变、零中断）· raise the running user manager in place
sudo prlimit --pid "$(systemctl --user show -p MainPID --value user@1000.service)" --memlock=unlimited:unlimited
# 3) 用户级单元保持 LimitMEMLOCK=infinity，重启服务
#    Keep LimitMEMLOCK=infinity in the user unit, restart the service
systemctl --user restart qwen4-review.service
```

### 生效判据（3/3 全过才许开测）

| # | 判据 Criterion | 实测 Measure |
|---|---|---|
| 1 | 进程 `/proc/<pid>/limits` 的 Max locked memory = unlimited（主进程及全部子进程） | 三进程全 unlimited ✅ |
| 2 | `/proc/<pid>/status` 的 VmLck > 0 | VmLck: 11250256 kB（10.73 GiB，整张 PLE 表真锁页）✅ |
| 3 | 引擎日志出现 PLE table locked in RAM 且无 was not locked in RAM 警告 | strata generate: PLE table locked in RAM (--ple-io ram) in 8.0 s（第七轮 1.1 s），警告 grep 为空 ✅ |

### 代价与收益

真锁页后，采样期 `MemAvailable` 从约 19.5 GiB 降到 10.6–11.7 GiB（10.73 GiB 被钉死不可回收），虽仍高于 10240 MiB 共存红线，但内存预算必须把这笔账算进去。换来的收益很扎实：首请求 Decode 从锁页前的 83.4 量级站上 92.5，PLE 加载从 7–8 s 压到 1.1 s（第七轮）——锁页不是「优化项」，是生产档的地基。

**English**

### Symptom & Root Cause

Add `LimitMEMLOCK=infinity` to `qwen4-review.service` and `systemctl --user show` dutifully echoes `infinity` — yet the engine still warns `the PLE table (10.7 GiB) was not locked in RAM: this program may lock only 7.8 GiB (RLIMIT_MEMLOCK)`. Inspecting the live process exposes the truth: `/proc/<pid>/limits` still shows `Max locked memory 8417492992` (7.84 GiB) and `/proc/<pid>/status` reads `VmLck: 0 kB`.

The culprit is parent clamping: a user unit cannot exceed the hard limit of `user@1000.service`, which defaults to `LimitMEMLOCK=8388608` (KiB) without `CAP_SYS_RESOURCE`. One rule to remember: `systemctl show` can lie; only `/proc/<pid>/limits` and `VmLck` tell the truth.

### The No-Restart Fix & 3-Point Proof Gate

Apply the three commands above: install the system-level drop-in, `daemon-reload`, and `prlimit` the running user manager to `unlimited:unlimited` in place (manager PID stays unchanged; zero user-service interruption), while keeping `LimitMEMLOCK=infinity` in the user unit. Before running any benchmark, require all 3 checks in the table above to pass: `Max locked memory = unlimited` across all three processes, `VmLck: 11250256 kB` (10.73 GiB truly locked), and `PLE table locked in RAM` in the log with zero "was not locked" warnings.

### Trade-off

Pinning 10.73 GiB drops sampled `MemAvailable` from ~19.5 GiB to 10.6–11.7 GiB — still above the 10240 MiB coexistence floor, but budget for it. In return: first-request decode rises from the ~83.4 range to 92.5, and PLE load drops from 7–8 s to 1.1 s (Round 7) — page-locking is not an optimization, it is the foundation of the production profile.

## 10. 十条实测避坑清单 · 10 Battle-Tested Pitfalls

**中文 / English（每条按「现象 → 真相」速查 · symptom → truth）**

1. **`--kv-resident` 在短上下文下反拖慢** — 加 `--kv-resident 20480` 后 Decode 77.7 → 62.7。它强制走 KV streaming 路径并压低 MTP 投机（draft 90/109 → 34/43）；长上下文社区配方里的良药（见 §12），放到短上下文就是毒药。/ `--kv-resident 20480` cut decode 77.7 → 62.7 at short context: it forces KV streaming and suppresses MTP drafts (90/109 → 34/43); a good medicine in long-context community recipes (§12), poison at short context.
2. **`max_tokens` 截断冒充拒答/失败** — S3、S4 首试均有样本「JSON 不完整」，查 `refusal_hits` 为空、`finish_reason: "length"`：元凶是客户端 `max_tokens=512` 拦腰截断，并非模型拒答。提到 1536 后全过。判拒答前先看 `finish_reason`。/ Truncation masquerading as refusal: S3/S4 first-pass "broken JSON" samples had empty `refusal_hits` and `finish_reason: "length"` — the client's `max_tokens=512` clipped the reply; raising it to 1536 cleared every case. Always check `finish_reason` before calling a refusal.
3. **全机 `SwapUsed==0` 是棘轮指标** — 冷页换出后不会主动回迁，存量本身不代表性能：冷加载会把其他进程约 811–1121 MiB 闲置页挤进 Swap，但推理期增量为 0、审查进程自身 `VmSwap` 恒 0。验收请用 §6 S5 三条口径（逐进程 VmSwap / PSI / `vmstat si`），别拿全机存量卡人。/ Whole-machine `SwapUsed==0` is a ratchet metric: swapped cold pages never migrate back on their own, so the stock says nothing about performance — cold loads push ~811–1121 MiB of idle pages from other processes into swap, while inference-time delta is 0 and the review process's own `VmSwap` stays 0. Judge by §6 S5 (per-process VmSwap / PSI / `vmstat si`), not the host-wide stock.
4. **`/etc/sysctl.d/` 按文件名字典序覆盖** — 把 `vm.swappiness` 写进 `99-llm-tuning.conf`，结果被排在后面的 `99-qw-stability.conf` 里的旧值 10 盖回；改 sysctl 必须全目录 grep 同名键并回读生效值（本机最终：`vm.swappiness = 1`、`vm.vfs_cache_pressure = 100`）。/ Files in `/etc/sysctl.d/` override in lexicographic order: `vm.swappiness` set in `99-llm-tuning.conf` was overwritten by a stale `10` in the later-sorting `99-qw-stability.conf`. Grep the entire directory and read back the live value (final here: `vm.swappiness = 1`, `vm.vfs_cache_pressure = 100`).
5. **预留与专家槽位的跷跷板** — `--expert-cache auto` 会吃满除预留外的全部显存：预留 512 时请求前只剩 365 MiB 空闲（<512 触发 AMDGPU 驱动换页暂停，实测 421/600 ms）；预留提到 704 暂停消失，但专家槽由 5884 降到 5635。降上下文/降帧省出的显存也会被专家缓存吃回（槽位 5884→6014），别指望靠它提首请求命中率。/ `--expert-cache auto` consumes every MiB beyond the reserve — at reserve 512 only 365 MiB remained free before a request (<512 triggers an AMDGPU driver paging stall, measured 421/600 ms); reserve 704 killed the pauses but cost slots (5884→5635). VRAM freed by smaller context/frames is likewise re-eaten by the expert cache (slots 5884→6014) — don't expect it to lift the first-request hit rate.
6. **dummy 预热救不了每镜新帧** — 启服预热只把「视觉塔加载 + 首图编码」挪到 READY 之前；每镜的新帧编码是逐镜计算（CPU 模式约 57.6 s/镜），预热消不掉。真解法是视觉上 GPU（§7 第四轮）。/ Dummy warmup cannot save per-shot fresh frames: launch warmup only moves "vision tower load + first-image encode" before READY; each shot's fresh frames are encoded per shot (~57.6 s/shot on CPU) and warmup cannot erase that. The real fix is GPU vision (Round 4 in §7).
7. **`model_name` 对不上静默丢视觉** — 见 §4 要点 1。症状是服务一切正常、就是不认图；验法是回读 `/v1/models` 的 `input_modalities`。/ A `model_name` mismatch silently drops vision (§4 point 1): the service looks completely healthy and simply cannot see images; verify via `input_modalities` on `/v1/models`.
8. **视觉三键少一键静默留 CPU** — 见 §4 要点 6。验法是启动日志必须出现 `on the GPU`。/ Missing any of the three vision keys silently stays on CPU (§4 point 6); the startup log must print `on the GPU`.
9. **`--spec` 语义别猜** — `--spec T` 是验证窗口宽度（T≥2），不是「草稿深度 T」；`--spec 1` 会被原生 IQ 包直接拒收。生产 `--spec 4` = 草稿深度 3。/ Don't guess `--spec` semantics: `--spec T` is verification window width (T≥2), not "draft depth T"; `--spec 1` is rejected outright by native IQ packs. Production `--spec 4` = draft depth 3.
10. **启服前先清 Swap 并复检** — 启服门槛 `SwapUsed==0`；清完别急着起：残留页缓存会让 `SwapUsed` 回弹（实测清完立刻回弹 33 MiB），先 `sync + drop_caches=3` 再 `swapoff/swapon`，稳态 5 s 复检为 0 才启服。/ Clear swap before launch and re-verify: the launch gate is `SwapUsed==0`, and leftover page cache can cause an immediate rebound (measured 33 MiB right after clearing) — run `sync + drop_caches=3`, then `swapoff/swapon`, and require a 5 s steady-state recheck at 0 before starting.

## 11. 最终生产档参数全表与实测性能 · Final Production Profile & Measured Performance

**中文** — 走完八轮调优与两大根因修复，最终签收的生产档配置与实测基线汇总如下：

| 类别 Category | 生产档 Production value |
|---|---|
| 引擎 Engine | 自编无 FP8 引擎（同源 commit ecd2427a19c2 删 STRATA_KV_FP8=1 一行），$ENGINE_DIR 独立目录；Strata control 0.2.28 / build 0.1.75.2 |
| 模型 Model | Heretic v2 UD-IQ4_XS 双分片 + mmproj-BF16.gguf，SHA 3/3（§2 表） |
| KV | `--kv int8` |
| PLE | `--ple-io ram` + 真锁页（§9 三件套：系统级 drop-in + prlimit + 单元 LimitMEMLOCK=infinity) |
| 专家缓存 Expert cache | `--expert-cache auto`、`--vram-reserve-mib 704`（实测专家槽 6002、9.52 GiB） |
| MTP | mtp-rt-iq4_nl-1207（experts 452,984,832 B)、`--spec 4`（草稿深度 3） |
| 视觉 Vision | GPU：strata-vision-hip + gpu: true + cpu_exe 回退，max_tokens 1024 |
| 上下文 Context | 逐镜 32768；总汇另档 131072 |
| 服务 Service | 用户级单元，disabled（手动启停）、Restart=no、MemorySwapMax=0、MemoryLow=34G，绑 127.0.0.1:18088，parallel 1 |
| 切换 Switch | vram-switch.sh to-review / to-comfy，READY 含 dummy 预热 |

**预期性能（本机实测，非承诺值）· Expected performance (measured on this machine, not a promise)**

| 场景 Scenario | 实测 Measure |
|---|---|
| 冷启至 READY Cold start to READY | 27.27 s |
| 首个真实请求（6×960 新帧）First real request | TTFT 3.646 s、单镜总时 5.782 s、Prefill 2724.2 tok/s、Decode 100.1 tok/s |
| 热机（视觉缓存+新 KV) Hot (vision cached, fresh KV) | Decode 112.0 tok/s |
| 热机（KV 命中）Hot (KV hit) | Decode 122.2 tok/s |
| S1 抓错整镜 S1 defect shot, end to end | 9.12 s、Decode 104.2 tok/s |
| 131K 总汇 131K summary | 79,195 tok / 32.44 s、Prefill 3005.3 tok/s、合法 JSON 1/1 |
| 显存峰值 VRAM peak | 15,660.3 / 16,304 MiB（余 643.7 MiB） |
| 共存 Coexistence | 审查进程 VmSwap 恒 0；共存服务 13/13 PID 不变、无 OOM |

**English** — After eight tuning rounds and both root-cause fixes, the signed-off production profile is summarized above: same-source no-FP8 engine (commit `ecd2427a19c2`, one line removed) in its own directory; Heretic v2 UD-IQ4_XS + BF16 mmproj, SHA 3/3; int8 KV; PLE on RAM with true page-locking; `--expert-cache auto` with 704 MiB reserve; `mtp-rt-iq4_nl-1207` draft (experts 452,984,832 B) at `--spec 4`; GPU vision with CPU fallback; 32768 context per shot and a separate 131072 tier for summaries; a disabled user unit (`Restart=no`, `MemorySwapMax=0`, `MemoryLow=34G`) on `127.0.0.1:18088`, single concurrency; `vram-switch.sh` with warmup-gated READY. Measured performance: first request 3.646 s TTFT / 5.782 s per shot / 100.1 tok/s decode; hot decode 112.0–122.2 tok/s; 131K summary 79,195 tok in 32.44 s.

## 12. 与 24 GB 卡的边界 · The 24 GB boundary (7900 XTX)

**中文** — 不要拿 24 GB 卡的数字给 16 GB 卡定目标。社区实测（他人数据：博主「玩客笔记」，RX 7900 XTX 24 GB、同款 UD-IQ4_XS、Strata）：Decode 114.8 → 145.9（关 FP8 宏，+27.1%）→ **173.2 tok/s**（再把显存预留 1664→1024 MiB，让全部 10240 个专家槽位全驻留）。第二步在 16 GB 卡上**物理上做不到**：专家全驻留 alone 占 16.25 GiB，超过整卡 16,304 MiB；本机实测专家槽只能到约 6002/10240，首请求命中率 87% 上下是 16 GB 的结构性常态。另一份社区数据（他人数据：9070 XT、Windows、UD-IQ4_XS 长会话配方，含 `--kv-resident 20480` 与一串 `STRATA_*` 环境变量）报 Decode 均值 116.3 tok/s——那是热机长会话均值，与本机「冷启首请求」口径不可直接比，且其中 `--kv-resident` 已在本机短上下文实测为负优化（§10 第 1 条）。16 GB 卡的正确预期就是 §11 那张表：首请求 100.1、热机 112.0–122.2；要再往上，只能换 24 GB 卡或等引擎侧改进冷态专家预取。

**English** — Don't set 16 GB targets from 24 GB numbers. Community measurements (third-party data: creator "玩客笔记", RX 7900 XTX 24 GB, same UD-IQ4_XS, Strata): decode 114.8 → 145.9 (FP8 macro off, +27.1%) → **173.2 tok/s** (then reserve 1664→1024 MiB, letting all 10240 expert slots stay resident). Step two is **physically impossible** on a 16 GB card: full expert residency alone takes 16.25 GiB — more than the whole 16,304 MiB card; this machine tops out around 6002/10240 slots, and a ~87% first-request hit rate is structural on 16 GB. Another community data point (third-party: 9070 XT, Windows, UD-IQ4_XS long-session recipe with `--kv-resident 20480` and a string of `STRATA_*` env vars) reports 116.3 tok/s average decode — a hot long-session average, not comparable to this skill's cold first-request basis, and its `--kv-resident` ingredient measured as a regression at short context here (§10 item 1). The right expectation for a 16 GB card is the §11 table: 100.1 on the first request, 112.0–122.2 hot; going beyond that means a 24 GB card, or waiting for engine-side cold-expert prefetch improvements.
