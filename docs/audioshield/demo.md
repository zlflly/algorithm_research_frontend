# 在本机演示 AudioShield

第一次建议先跑通官方权重。电脑有显卡也按下面的 CPU 步骤操作，无需 CUDA。**只想先听效果时，完成第 1 步即可。要处理新录音，继续完成第 2–4 步。** 安装和下载权重需要联网，准备好后可断网演示。

## 1. 拿到仓库，打开页面

准备 Git、Node.js 22 和 64 位 Python 3.10。已在 Ubuntu 20.04 和 Python 3.8.10 验证，Windows 命令供 PowerShell 使用，未在 Windows 实机测试。建议预留至少 4 GB 磁盘空间。先在终端 A 执行以下命令。如果拿到的是 ZIP，解压并进入包含 `package.json` 的文件夹，从 `npm install` 开始。

```bash
git clone https://github.com/zlflly/algorithm_research_frontend.git
cd algorithm_research_frontend
npm install
npm run dev -- --port 5173 --strictPort
```

保留终端 A。打开 [AudioShield 详情页](http://127.0.0.1:5173/#/methods/audioshield)，切换“官方预训练”和“本组重训 · 48 万步”，播放输入和输出。此时样例可以播放，实时处理还需要后端。

## 2. 安装 CPU 推理环境

在仓库根目录打开终端 B。根据系统选一组命令，执行后留在 `algorithms/audioshield` 目录。

**Windows PowerShell**（安装 Python 时启用 py 启动器）

```powershell
cd algorithms/audioshield
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Linux**（确保 python3 指向 3.8–3.11，已安装 venv）

```bash
cd algorithms/audioshield
python3 -m venv .venv
.venv/bin/python -m pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -r requirements.txt
```

<a id="weights"></a>
## 3. 准备权重

仓库不含模型和数据集。若同伴已给你整理好的 `weights` 文件夹，直接复制到 `algorithms/audioshield/` 下，核对下方目录即可。自行下载时按以下顺序操作。

1. 打开 [Zenodo 的预训练文件](https://zenodo.org/records/14711220)，下载 `pretrained_models.zip`（约 1.1 GB）。解压后取出 `vits/pretrained_vctk.pth`，放在下方对应位置。
2. 下载 [LS-TUAP.pth](https://raw.githubusercontent.com/WeifeiJin/AudioShield/d4df96bfc2f2a78bb2b8d8e1858b7406cb824e8e/LS-TUAP.pth)，保留原文件名。前两个文件足够运行官方模式。
3. 需要实时演示本组重训时，向项目组取得 48 万步的 `final.pth`。没有这个文件时，仍可试听重训样例。不要用官方文件改名代替。

```text
algorithms/audioshield/
├── server.py
├── inference.py
└── weights/
    ├── LS-TUAP.pth
    ├── pretrained/vits/pretrained_vctk.pth
    └── results/step3_training_full/final.pth   （可选）
```

服务启动时会核对[三个文件的 SHA-256](../../algorithms/audioshield/inference.py)。若已有同样结构的外部目录，可以把环境变量 `AUDIOSHIELD_WEIGHTS` 设为包含 `LS-TUAP.pth` 的目录，无需再复制。

## 4. 启动并检查服务

在终端 B 执行与你的系统对应的一条命令，保持窗口打开。

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m uvicorn server:app --host 127.0.0.1 --port 18793
```

**Linux**

```bash
.venv/bin/python -m uvicorn server:app --host 127.0.0.1 --port 18793
```

浏览器打开 [服务自检](http://127.0.0.1:18793/health)。看到 `"weights":["official"]` 就能实时演示官方模式。若还显示 `"retrained"`，两套权重都可用。新增或替换权重后要重启终端 B 中的服务。

## 5. 现场演示顺序

1. 在[方法页](http://127.0.0.1:5173/#/methods/audioshield)播放英文原音。选择“官方预训练”，点“用样例试一试”，确认表单出现文件和对应权重。
2. 点击“开始处理”。在结果区播放约 2.8 秒的音频，点击“下载结果”和“下载参数记录”。检查下载目录内有 `audioshield-official.wav` 和 JSON。
3. 如果自检列出了 `retrained`，切换到重训样例，再点“用样例试一试”和“开始处理”。用同一句话对比音色、句尾清晰度和背景噪声。识别错误率见 [README 离线评测](../../README.md)，播放页面不会实时计算指标。
4. 点“移除此素材”，换一条有权使用的 1–5 秒英文录音，建议 16 kHz 单声道、16 位 PCM WAV，大小不能超过 2 MiB。用官方模式再次处理，展示真实上传。
5. 演示完在两个终端分别按 Ctrl+C。下次只需从仓库根目录启动终端 A 的 `npm run dev -- --port 5173 --strictPort`，再进入后端目录执行第 4 步。

## 常见问题

| 现象 | 处理办法 |
| --- | --- |
| 页面能播放样例，点击处理却失败 | 在同一台电脑打开自检链接。检查终端 B 是否启动成功、端口是否为 18793。页面请用 127.0.0.1:5173，避免使用局域网地址。 |
| 找不到文件或校验失败 | 核对层级及文件名，检查有无多套一层目录、网页另存为的 HTML 或未下载完整的文件。检查是否设置了旧的 `AUDIOSHIELD_WEIGHTS`。 |
| 重训模式返回 503 | 改选官方模式，或补齐本组 final.pth 并重启后端。 |
| 413 / 422 | 缩短音频并重新导出为 16 位 PCM WAV。直接改扩展名无效。 |
| 429 或结果已过期 | 等上一条计算完成再试。结果只在内存保留最多 10 分钟或最近 64 份，过期后重新处理。 |
| 端口冲突 | 先关闭自己先前启动的同一服务。后端换端口需同步修改[方法配置](../../public/methods/audioshield.json)中的 endpoint。前端还可用 4173 端口。 |
| PowerShell 禁止运行 npm.ps1 | 将终端 A 的 `npm` 换为 `npm.cmd`。后端命令已直接调用虚拟环境中的 Python。 |
