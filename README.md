# AudioShield 语音隐私保护复现

**[本地演示指南（Windows / Linux，CPU）](docs/audioshield/demo.md)** · [直接听原音](public/samples/audioshield/input.wav) · [官方权重输出](public/samples/audioshield/official.wav) · [重训输出](public/samples/audioshield/retrained.wav)

**演示只需要这个仓库链接。** 首次启动后端时，会从[本仓库的 Release](https://github.com/zlflly/algorithm_research_frontend/releases/download/audioshield-weights-v1/AudioShield-demo-weights.zip) 自动下载并校验三份权重（约 152 MiB）。安装依赖并完成首次启动后，可以断网演示两种模式。

## 1. 小组与项目

| 信息 | 内容 |
| --- | --- |
| 组号 | 待补 |
| 选题名称 | 待补 |
| 成员姓名 | 待补 |
| GitHub 用户名 | 待补 |
| 分工 | 待补 |
| 方法 ID | `audioshield` |
| 仓库与分支 | [zlflly/algorithm_research_frontend · main](https://github.com/zlflly/algorithm_research_frontend/tree/main) |

本方法通过 VITS 在短语音的潜空间加入通用扰动，目标是降低自动语音识别的准确率，同时尽量保留人能听懂的内容。页面可以对照试听，也可以上传自己的英文语音进行处理。试听只能判断听感，识别效果需单独评测。

## 2. 论文与代码来源

- Weifei Jin 等，[Whispering Under the Eaves: Protecting User Privacy Against Commercial and LLM-powered Automatic Speech Recognition Systems](https://www.usenix.org/system/files/usenixsecurity25-jin-weifei.pdf)，USENIX Security 2025。
- 基线为 [WeifeiJin/AudioShield · d4df96b](https://github.com/WeifeiJin/AudioShield/tree/d4df96bfc2f2a78bb2b8d8e1858b7406cb824e8e)。沿用其 VITS 模型、配置和符号表，保留 [MIT 许可](algorithms/audioshield/LICENSE) 与 [文本模块许可](algorithms/audioshield/text/LICENSE)。
- [本组推理代码 v1.0.0](algorithms/audioshield/) 随当前提交提供。前端来自 [lym-lab 平台](https://github.com/lym-lab/algorithm_research_frontend/tree/bc0f3995608f42b1b225e087f8062287e32376b7)。

## 3. 实现内容

| 工作 | 完成情况与证据 |
| --- | --- |
| 官方预训练复现、48 万步重训及迁移评测 | 已完成离线实验，见[汇总结果](docs/audioshield/result_audit.json)。此仓库提供推理和展示，权重随本仓库 Release 分发，不含训练数据。 |
| 单条语音推理 | [inference.py](algorithms/audioshield/inference.py) 实现格式检查、重采样、扰动切换及 WAV 导出。固定说话人 ID 0 与随机种子 1234，按输入长度裁剪。 |
| 平台接入 | [方法配置](public/methods/audioshield.json) 已加入[索引](public/methods/index.json)。[本机服务](algorithms/audioshield/server.py) 接收表单、执行 CPU 推理、返回可试听和下载的音频。 |

## 4. 输入、输出与参数

`POST /process` 使用 multipart 表单。三个字段均必填。

| 字段 | 约束 |
| --- | --- |
| `method_id` | 固定为 `audioshield` |
| `input_file` | 1 个 16 位 PCM WAV，1–5 秒，单声道或双声道，最多 2 MiB。采样率支持 8、16、22.05、24、32、44.1 和 48 kHz。 |
| `parameters` | JSON 字符串，唯一参数为 `weights`。默认 `{"weights":"official"}`，也可选 `{"weights":"retrained"}`。 |

成功后返回一个音频结果，下载文件为 16 kHz 单声道 16 位 PCM WAV。参数记录由前端另行导出。

## 5. 环境与安装

验证环境为 Ubuntu 20.04 x86_64、AMD EPYC 7313、Python 3.8.10、PyTorch 2.2.2+cpu、Node.js 22.23.1。服务只用 CPU，建议预留 2 GB 可用内存。新装机器建议使用 64 位 Python 3.10 和 Node.js 22。以下为 Linux 命令，Windows 请看[演示指南](docs/audioshield/demo.md)。

从仓库根目录进入后端，安装[依赖](algorithms/audioshield/requirements.txt)。

```bash
cd algorithms/audioshield
python3 -m venv .venv
source .venv/bin/activate
python -m pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
```

[启动程序](algorithms/audioshield/demo_weights.py) 自动将 [VITS](https://zenodo.org/records/14711220)、[官方扰动](https://github.com/WeifeiJin/AudioShield/blob/d4df96bfc2f2a78bb2b8d8e1858b7406cb824e8e/LS-TUAP.pth) 和本组 48 万步重训扰动安装到 `algorithms/audioshield/weights/`。默认无需手动放置文件。离线拷贝、目录结构和自定义路径见[权重说明](docs/audioshield/demo.md#weights)。

## 6. 启动与运行

Linux 安装好前后端依赖及 `tmux`、`curl`、`ss`、`flock` 后，可在仓库根目录运行 `./start.sh` 启动后台服务。每次运行脚本都会检查前端 4173 端口、后端 18793 端口，并恢复已退出的服务。执行 `./start.sh --restart` 可强制重启两项服务。启动后打开 [AudioShield 方法页](http://127.0.0.1:4173/#/methods/audioshield)，用 `tmux attach -t algorithm-research-frontend` 查看运行日志。

在已激活环境的后端目录运行以下命令，保持终端开启。

```bash
python -m uvicorn server:app --host 127.0.0.1 --port 18793
```

另开终端，在仓库根目录运行前端。

```bash
npm install
npm run dev -- --port 5173 --strictPort
```

打开 [AudioShield 方法页](http://127.0.0.1:5173/#/methods/audioshield)，选“官方预训练” → “用样例试一试” → “开始处理”。在结果区试听、下载 WAV 和参数记录。已下载文件由用户自行清理。只启动前端也能对照试听预先生成的样例。

## 7. 样例与实际结果

输入由 eSpeak NG 合成，内容为 “A little blue bird is singing by the window.”，约 2.816 秒。可对比句尾的清晰度、音色和背景噪声。

| 输入 | 参数 | 实际输出 |
| --- | --- | --- |
| [英文短句](public/samples/audioshield/input.wav) | `official` | [官方预训练](public/samples/audioshield/official.wav) |
| [同一短句](public/samples/audioshield/input.wav) | `retrained` | [本组重训](public/samples/audioshield/retrained.wav) |

以下为 VCTK 2,000 条语音上的离线 Whisper-large-v3 迁移评测。CER、WER 按有效样本逐条求平均，NISQA 使用全量音频。

| 条件 | ASR 有效条数 | PSR | CER | WER | NISQA |
| --- | ---: | ---: | ---: | ---: | ---: |
| 原音 | 1,999 | 0.05% | 0.69% | 1.95% | 3.99 |
| 官方预训练 | 1,623 | 80.47% | 70.08% | 96.86% | 2.46 |
| 本组重训 | 796 | 91.33% | 91.28% | 127.29% | 2.38 |

重训组排除了 1,202 条空转写和 2 条重复异常。各组有效样本差异很大，不能仅凭 PSR 排名判断优劣。WER 含插入错误，可超过 100%。页面不运行 ASR 或 NISQA，表中指标不代表任意上传音频的保护效果。

## 8. 验证与已知限制

- 验证命令为 `npm test` 和 `npm run build`。Chromium 实测覆盖目录进入、刷新、缺失文件提示、两种样例、窄屏独立上传、试听、下载和移除。验证环境下两种输出均与仓库 WAV 逐字节一致。
- 本机服务运行期间可用。约 2.8 秒的样例在测试 CPU 上单次推理约 1.2–1.6 秒，受机器和负载影响。固定说话人条件可能改变音色，其他语言、识别器及长音频效果未经验证。
- 单进程一次接受一个推理任务，忙时返回 429。取消会停止浏览器等待，已开始的计算可能继续。服务不归档输入，结果在内存保留最多 10 分钟或最近 64 份，重启即清空。
- 当前接口仅面向同机演示。没有部署公网服务。未安装重训权重时可使用官方模式及两组静态样例。

## 9. 附加文档

[本地演示指南](docs/audioshield/demo.md) · [离线评测明细](docs/audioshield/result_audit.json) · [平台使用说明](docs/使用说明.md) · [算法接入规范](docs/算法接入规范.md) · [算法提交指南](docs/算法提交指南.md) · [小组 README 模板](docs/小组README模板.md) · [接入自查清单](docs/接入自查清单.md) · [贡献指南](CONTRIBUTING.md)
