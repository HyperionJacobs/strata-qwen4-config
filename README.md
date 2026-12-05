# strata-qwen4-config

Strata 引擎跑 **Qwen4-35B-A3B-UD-IQ4_XS**（UD-IQ4_XS 量化、Q8 engram/PLE、MTP 投机草稿）的完整配置快照。
公开仓库；**api_key 已替换为 `REDACTED`**，其余字段原样。

## 引擎

- 组件: `strata-q4-lite`（control 0.1.74.4），引擎二进制 engine 0.1.73
- 服务: 用户级 systemd `qwen4.service`，监听 8080，`systemctl --user start qwen4.service`
- 模型 id: `Qwen4-35B-A3B-UD-IQ4_XS`（strict_model，别名已删）

## 硬件环境（2026-12-06 实读）

- CPU: Intel Xeon E5-2686 v4 @ 2.30GHz，36 线程；主板 HUANANZHI
- 内存: 128 GB 物理（4 × 32 GB DDR3 ECC REG 1866 MT/s，配置电压 1.2V，A1/B1/C1/D1 四槽全插）；MemTotal 读 125.6 GiB，差额是内核预留
- GPU: Tesla V100-SXM2-16GB（SM70 / Volta），驱动 580.178.04，CUDA 12
- 显存分配: `--vram-reserve-mib 1280`；KV int8 常驻 32768 token（见配置）
- 权重经内存映射加载（磁盘型号与挂载按老大要求不写）

## 配置要点（profiles/qwen4-current.json）

- `--max-context 1048576`（1M 窗口）、`--kv int8`、`--kv-resident 32768`
- `--mtp <rt-q4_0>` + `--mtp-hnorm stream` + `--spec 4` + `--spec-min-p 0.65` + `--lookup-chain 4`（MTP 投机解码）
- `--ple-gguf` Q8 engram 表、`--ple-io direct`、`--expert-cache auto`、`--prefill auto`
- `--vram-reserve-mib 1280`、`--conversation-cache-mib 40960`（2 槽、≥8192 token 才入缓存）
- 视觉子进程单独拉起（`vision` 段，mmproj F16，CPU 跑）
- 学习过的专家画像 `--expert-profile-learned.bin` 在引擎侧读写

## 性能（本机实测）

- 2026-12-06 01:1x，agent 空闲、无其他负载，`/v1/chat/completions` 流式，300 token 输出 × 2 轮：
  - decode **108.3 / 109.9 tok/s**
  - TTFT 2.23 s（冷）/ 0.11 s（前缀缓存命中，`--conversation-cache` 生效）
- 引擎日志同条件记录（2026-12-06 01:18，约 172~173k token 上下文、前缀缓存大部分 reused）：
  - decode **107.0 / 122.1 tok/s**，投机接受率 309/465、120/163
- 注：以上为短~中输出、投机解码开启、缓存命中为主的真实请求；完全冷 prompt 与高并发下的数字会低一些。

## 脱敏说明

- `api_key` → `REDACTED`
- 其余路径/参数原样保留；`allowed_hosts` 里的主机名与内网地址不含凭据，保留。
