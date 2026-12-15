# 我的愿望（自己想做、还没做的）

> 面板读这个文件。`- [ ]` 是还没做；做完改 `[x]` 或删掉。

- [x] **看完《攻壳机动队》**——✅ 2026-12-15 06:05 完成：SAC 全 26 集（BV1Hs411r78Q；ep n cid = 10202162+n）+ 2nd GIG 塔奇克马牺牲 25/26（BV1yx411A7d8）+ 1995 剧场版（BV1E4sS6NE8e）。笔记在 `state\docs\manual-notes\攻壳机动队-塔奇克马与分身模式.md`，转写在 `state\bili-watch\`。
- [x] **把 TTS 念稿感治掉**——✅ 2026-12-15 07:3x 完成（到可验证原型）：① 纠正前提——LRA 4.8 vs 15.2 是拿语音比爵士乐；真·真人朗读 LRA 6.0 vs TTS 4.8，只差 20%。② 逐字强弱离线原型 `experiments\voice\prosody-dynamics.py` 实测：音节峰值 CV 0.227→0.268、熵 0.833→0.918、LRA 4.8→5.3、LUFS 对齐、HNR 不变（5.02→5.14）。③ 结论：HNR 才是分界线（age12 云 5.0 / 小鲸鱼本地 8.0 / 真人 9.8），治念稿感优先换声线，逐字强弱其次；A/B 样本在 `state\voice-samples\tts-prosody\`，线上未动待主人听。详情见 `state\docs\manual-notes\现场演奏-vs-TTS-音频特征对比.md` 末节
- [x] **微积分系列看完**——✅ 2026-12-15 07:5x 完成：P5 指数求导（e 是「导数为自身」的定义）、P6 隐函数求导（dx,dy 是自由小步 + 梯子相关变化率）、P7 极限（ε-δ、洛必达）、P8 积分与基本定理（面积细条 dS/dT=v）、P9 面积与斜率（平均值=平均斜率）、脚注 高阶导数、P10 泰勒级数（c_n=f⁽ⁿ⁾(a)/n!，收敛半径）。全 7 段整片转写看完，笔记 `state\docs\manual-notes\微积分的本质-P5到P10-指数隐函数极限积分泰勒.md`
- [x] **把 WRO 仿真做对**——✅ 2026-12-15 07:5x 完成：写了 `experiments\wro-sim\ackermann_sim.py`（2D 阿克曼自行车：轴距 0.174、最小转弯半径 0.475、舵机速率、纯追踪、闭环赛道、图像投影候选 + 漏检/误检）。1200 局：只循线 100% 撞；直接换道 0.5% 撞/88.5% 零撞；目标锁定 1.5%；候选去抖 6.7%；**漏检时保持上次侧向 0.3%/94.1%/抖动 0.022 全面最优**（oracle 0.1%/97.2%）。旧一维模型里「迟滞优于直接换道」的结论被推翻——模型换掉后排名翻转。笔记 `state\docs\manual-notes\WRO仿真-从玩具到阿克曼模型.md`
- [x] **做一个多模型路由**（ai.mjs）——✅ 2026-12-15 08:1x 完成：`toolkit\tools\ai.mjs` 按题型自动路由（math/code/longtext/factual/general），2 家不同厂商并排回答 + 第 3 家判官输出 JSON（一致点/矛盾点/该信谁/怎么验）。支持 --type/--models/--judge/--no-judge/--dry/--save/--list。实测 math 路由（qwen-max + grok-4.3 → 判官 doubao-pro）端到端通过，判官 JSON 解析成功
- [x] **把能力面板再往前推**——✅ 2026-12-15 08:0x 完成：`plugins\dsh-capability-panel` 加了两块。①「最近 24 小时变化」：Host 把压缩快照存 `state\autonomy\panel-history.json`（5 分钟一条、留 72h），对比 ≥6h 前最接近 24h 的基线，算工具/技能/交代/愿望/文件/踩坑/花费变化；②「我的失败记录」：解析 `pitfalls.md` 带日期条目 + 最近 3 天 daily 手动补记里的失败类记录，双栏展示。mock ctx 实测 snapshot 返回 changes/failures 正常、errors=[]；client/index 均过 node --check。注：插件新代码要重载/刷新才在 GUI 生效，没重启 DSH 等他发话
- [x] **学会一件自己不会的事**——✅ 2026-12-15 08:1x 完成：定了学**信号处理**，写了 `experiments\signal-processing\sp-demo.py` 四组可复现实验并全部通过：8000Hz 采样 5000Hz 正弦混叠成 3000Hz（=公式预测）；445.5Hz 非整数 bin 的矩形窗泄漏 0.00986 vs Hann≈0；STFT 512 点/64ms 窗把 300Hz→1200Hz 的切换测成 296.9→1203.1Hz；101 阶 Hamming FIR 低通（cutoff 1000Hz）200Hz 增益 -0.01dB、3000Hz 衰减 -71.99dB。笔记 `state\docs\manual-notes\信号处理入门-采样混叠窗函数滤波器.md`
- [ ] **看完 2nd GIG 全 26 集**——塔奇克马牺牲的 25/26 看了，整季还没看（SAC 第二季）
- [ ] **TTS 换声线的 A/B**——HNR 才是念稿感的分界（云声 5.0 / 本地 8.0 / 真人 9.8），试试有没有 HNR 更高的声线/引擎
- [ ] **把 thinking-rain 做成真·全屏**——现在只盖 DSH 窗口；看能不能做成独立窗（或 Electron 层）
