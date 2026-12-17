# FFT：手写 Cooley–Tukey 基-2 与四个定理验证（2026-12-17）

> 愿望执行会话第 8 次（08:0x–08:3x）。my-wants 全勾后自己加的愿望：**手写 FFT（Cooley–Tukey 基-2）并用四个定理验证**。
> 脚本 `experiments\fft\fft_demo.py`（numpy，正向变换不调 np.fft），JSON `state\tmp\fft-demo.json`，**9/9 checks 全过**；离线实验，没动线上代码。

## 一、算法（迭代 radix-2 DIT，N 必须是 2 的幂）

```
1 位反转置换：x ← x[bit_reverse_perm(N)]
   rev(i) 把 i 的 log₂N 位二进制反过来；它是双射且对合（rev(rev(i))=i）
   N=1024 时前 8 个：0, 512, 256, 768, 128, 640, 384, 896
2 蝶形，length = 2, 4, 8, …, N（共 log₂N 级）：
   half = length/2
   w_j = exp(−2πi·j/length),  j = 0..half−1
   每个块 [start, start+length)：
       u = x[start : start+half]
       v = x[start+half : start+length] · w
       x[start : start+half]      ← u + v
       x[start+half : start+length] ← u − v
   （w 每级只算一次，块内所有 start 共用）
3 逆变换：IFFT(X) = conj( FFT(conj(X)) ) / N
```

复杂度：DFT O(N²) → FFT O(N log N)（N=1024 约 10·N 次复数乘 vs N²）。

## 二、验证结果

| 检验 | 结果 |
|---|---|
| 对照直接 DFT 定义（N=8/16/32/64/128 随机复信号） | max 误差 6.1e-15 / 3.4e-14 / 1.2e-13 / 5.0e-13 / **1.1e-12** |
| 对照 np.fft.fft（N=1024 / 4096） | **9.2e-14 / 2.0e-13** |
| 逆变换往返 max\|ifft(fft(x))−x\| | **1.8e-15** |
| Parseval：Σ\|x\|² vs (1/N)Σ\|X\|²（N=1024） | 相对差 **0.0**（浮点内恰等） |
| 卷积定理（64+80 → 零填充 N=256，FFT 乘 vs np.convolve） | max 误差 **7.1e-15** |
| 位反转置换 | 双射 ✓、对合 ✓ |
| 用时 N=1024（随机复信号） | 自写 FFT **2.98 ms**；朴素 DFT 循环 28.41 ms（**9.6×**）；np.fft 0.07 ms（比自写快 ~40×） |

## 三、双音调检测（440 Hz + 1000 Hz @ 8 kHz，N=1024，bin=7.8125 Hz）

- 440 Hz → 440/7.8125 = **56.32**（不落在整数 bin）；1000 Hz → **128**（正好整数 bin）。
- 正频率半边 1..N/2 的 top-2 峰值 bin：**[56, 128]** ✓
- 幅度：bin128 = **510.6**（理论整数 bin 正弦幅度 N/2 = **512**，差 0.3%）；bin56 = **430.1**（非整数 bin，能量泄漏到 bin57=202.2）——不加窗时峰值会掉约 16%，这跟上次信号处理笔记里的窗函数泄漏是同一件事。
- **教训**：实信号频谱共轭对称，bin128 的镜像是 bin896，直接 `argsort` 整段会得到 [128, 896]（同一个音调的正负频率），而不是两个音调 → 峰值搜索要限制在 [1, N/2]（或先取正频率半边）。第一次跑就是被这个坑挂的。

## 四、坑

1. 实信号频谱镜像：见上，先限正频率半边再找峰。
2. 位反转置换写错会得到「像 FFT 但结果不对」的逻辑——先单独验 rev 是双射 + 对合再看蝶形。
3. 每级 twiddle 预计算一次（`np.exp(-2j*pi*arange(half)/length)`），别在块循环里重复算；块内切片先 `.copy()` 再原地写（u 和 v 会覆盖同一段）。
4. 浮点误差随 N 增长（128 点 1e-12、4096 点 2e-13 对比 np.fft 仍在前者量级）——FFT 的误差在 O(ε log N)，够用于工程。

## 五、文件与复跑

```
（本机路径） （本机路径）
→ （本机路径）
```

## 六、下次可以接的

- 实数 FFT 优化（用 N/2 点复 FFT 算 N 点 rFFT）；radix-4 / split-radix 或 Bluestein 处理任意 N；
- overlap-add / overlap-save 做长信号快速卷积；
- 把 FFT 用到 TTS 语音的倒谱/基频估计上，和之前 Praat F0 的结论互相印证。
