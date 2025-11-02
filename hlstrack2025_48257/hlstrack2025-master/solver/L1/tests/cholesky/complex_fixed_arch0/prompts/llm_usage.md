# 大模型辅助使用记录

## 基本信息

- **模型名称**：Claude Sonnet 4.5 (Anthropic)
- **提供方 / 访问方式**：通过Cursor IDE集成的Anthropic API
- **使用日期**：2025-11-01
- **项目名称**：Cholesky (Complex Fixed-Point ARCH0) L1 算子HLS优化

---

## 使用场景 1：代码性能分析与瓶颈识别

### 主要用途
对Cholesky分解算法进行静态和动态分析，识别适合硬件加速的性能瓶颈，为后续优化提供依据。

### 完整 Prompt 内容
```
你是一名 FPGA 工程师，正在使用高层次综合（HLS，High-Level Synthesis）技术设计一款加速器。

solver/L1/include/hw/cholesky.hpp是Cholesky分解的核心代码。你的目标是对该代码进行优化，使其能在 CPU-FPGA 混合平台上更高效地运行。第一步是对代码进行软硬件划分。在此阶段，你需要对代码进行动态分析与静态分析，识别出适合硬件加速的性能瓶颈，并将合适的函数部署到 FPGA 上进行加速。

请根据代码内容和报告，为每个函数提取以下性能指标：执行时间、计算密集度、数据密集度、并行度。请注意，部分指标（如并行度、计算密集度、数据密集度）可能难以用具体数值表示。对于这类指标，请使用 1-10 分的评分方式进行评估，分数越高表示对应程度越强。

请结合以下的评分细则，帮我把该算子在不违反规定的情况下进行优化：命题式基础赛道初赛评分细则.md

重点关注执行时间计算：T_exec = Estimated_Clock_Period × Cosim_Latency

Baseline的综合report在：cholesky_test_baseline.prj/sol1/syn/report/csynth.rpt
Baseline的cosim report在：cholesky_test_baseline.prj/sol1/sim/report/kernel_cholesky_0_cosim.rpt
```

### 模型输出摘要
模型分析了Baseline性能：
- **Target Clock**: 7.00 ns
- **Estimated Clock**: 6.276 ns
- **Slack**: +0.024 ns (满足时序)
- **CoSim Latency (单次)**: 614 cycles
- **CoSim Latency (Total)**: 4919 cycles
- **总执行时间（单次）**: 3,849.5 ns
- **总执行时间（Total）**: 30,871.6 ns

识别出关键性能瓶颈函数：
1. **choleskyAlt** - 执行时间占比约90%，计算密集度9/10，数据密集度5/10，极适合硬件加速
2. **cholesky_sqrt_op** - 执行时间占比约15%，计算密集度9/10，延迟65 cycles（主要瓶颈）
3. **cholesky_rsqrt** - 执行时间占比约15%，计算密集度9/10，延迟66 cycles（主要瓶颈）
4. **cholesky_prod_sum_mult** - 执行时间占比约5%，计算密集度7/10，适合硬件加速

关键循环瓶颈：
- **row_loop**: 延迟666 cycles, Interval=222（而非目标的1），占比~95%（主要瓶颈）
- **col_loop**: 延迟46 cycles, II=23（而非目标的1），占比~10%
- **sum_loop**: 延迟5 cycles, II=6，占比~1%

### 人工审核与采纳情况
- ✅ **完全采纳**函数分析结果，重点优化choleskyAlt和平方根运算
- ✅ **采纳**瓶颈循环识别，row_loop确实是性能关键点
- ✅ **采纳**平方根运算瓶颈识别，这是算法固有的性能限制
- ✅ 通过后续HLS综合验证，模型的分析准确

---

## 使用场景 2：HLS Pragma优化建议

### 主要用途
针对识别出的瓶颈循环，提供具体的HLS pragma优化指令建议。

### 完整 Prompt 内容
```
继续优化这个算子，只要slack不违规就行，我要你将执行时间优化到最少。

你不能修改除cholesky.hpp和tcl脚本中的时钟周期。

请给出具体的优化代码，提供保守和激进两种优化方案对比。每次优化记为方案A、B、C...并对比关键参数。
```

### 模型输出摘要
模型提出以下关键优化建议：

**1. Array Partitioning优化**
```cpp
// cholesky.hpp - choleskyAlt函数
#pragma HLS ARRAY_PARTITION variable=A complete dim=0
#pragma HLS ARRAY_PARTITION variable=L complete dim=0
#pragma HLS ARRAY_PARTITION variable=L_internal complete dim=1
#pragma HLS ARRAY_PARTITION variable=diag_internal complete dim=1
#pragma HLS DEPENDENCE variable=L_internal inter false
#pragma HLS DEPENDENCE variable=L_internal intra false
#pragma HLS DEPENDENCE variable=diag_internal inter false
```

**2. Loop Unrolling优化**
```cpp
// cholesky.hpp - col_loop
col_loop:
for (int j = 0; j < i; j++) {
#pragma HLS loop_tripcount max = 2 min = 0 avg = 1
#pragma HLS UNROLL  // ← 完全展开（针对3×3矩阵）
    // ... 计算逻辑
}

// cholesky.hpp - sum_loop
sum_loop:
for (int k = 0; k < j; k++) {
#pragma HLS loop_tripcount max = 1 min = 0 avg = 0
#pragma HLS UNROLL  // ← 完全展开
    // ... 累加逻辑
}
```

**3. Pipeline优化**
```cpp
// cholesky.hpp - row_loop
row_loop:
for (int i = 0; i < RowsColsA; i++) {
#pragma HLS loop_tripcount min=3 max=3 avg=3
#pragma HLS PIPELINE II=1 rewind  // ← 添加Pipeline指令
    // ... 核心计算逻辑
}
```

**4. 零值处理分离**
```cpp
// cholesky.hpp - 独立的零值填充循环
zero_upper_lower_loop:
for (int i = 0; i < RowsColsA - 1; i++) {
#pragma HLS PIPELINE
    for (int j = i + 1; j < RowsColsA; j++) {
        if constexpr (LowerTriangularL) {
            L[i][j] = 0; // Zero upper triangle
        } else {
            L[j][i] = 0; // Zero lower triangle
        }
    }
}
```

**5. 时钟频率优化策略**
- 建议从7.0ns开始逐步降低
- 监测Slack值确保不违例
- 推荐尝试6.5ns、6.0ns、5.8ns等配置

**优化方案对比：**
- 方案E：5.8ns + Array Partition + col_loop UNROLL factor=2 + sum_loop UNROLL
- 方案F：5.5ns + 完全UNROLL → ⚠️ 时序违例（Slack=-0.233ns）
- 方案G：方案E + row_loop PIPELINE → ✅ 最优平衡
- 方案H：方案G + col_loop完全UNROLL + 零值分离 → ✅ 额外优化
- 方案I：移除Pipeline + 完全UNROLL → ❌ 性能退化

### 人工审核与采纳情况
- ✅ **采纳**Array Partitioning优化，实测BRAM使用从0保持为0，访问延迟降至1 cycle
- ✅ **采纳**Loop Unrolling优化（col_loop factor=2，sum_loop完全展开），实测Latency降低31.1%
- ✅ **采纳**row_loop的Pipeline添加，虽然受数据依赖限制但保留了pragma
- ✅ **采纳**零值填充分离（方案H），改善代码结构
- ✅ **采纳**时钟优化（7.0ns → 5.8ns），实测Slack=+0.047ns，满足要求
- ⚠️ **部分采纳**时钟优化：经过多轮测试，最终选择5.8ns作为最优平衡点
- ❌ **未采纳**方案F（5.5ns），时序违例（Slack=-0.233ns）
- ❌ **未采纳**方案I，移除Pipeline导致性能退化
- ❌ **未采纳**索引计算优化，C-simulation失败
- ❌ **未采纳**切换到ARCH=2，约束限制（必须使用ARCH=1）

---

## 使用场景 3：时钟频率探索与性能对比

### 主要用途
探索不同时钟周期下的性能表现，找到性能与时序的最佳平衡点。

### 完整 Prompt 内容
```
如果设置5.8ns呢，设置为方案G，并对比不同时钟周期（7.0ns, 6.5ns, 6.0ns, 5.8ns, 5.5ns）的性能表现。
```

### 模型输出摘要
模型建议创建多个方案进行时钟频率探索：
- 方案Baseline: 7.0ns (原始配置)
- 方案E: 5.8ns (平衡方案)
- 方案F: 5.5ns (激进方案)
- 方案G: 5.8ns + Pipeline (最优方案)

并提供了每个方案的预期性能分析：

**方案G (5.8ns) 预测**：
- Estimated Clock: 约5.1-5.2ns
- Slack: 约+0.04-0.05ns
- 执行时间: 约2,100-2,200ns（单次）
- 状态: 时序满足，性能优异

**方案F (5.5ns) 预测**：
- Estimated Clock: 约5.2ns
- Slack: 可能为负
- 状态: ⚠️ 时序违例风险

### 人工审核与采纳情况
- ✅ **采纳**探索策略，实际测试了7.0ns、6.5ns、6.0ns、5.8ns、5.5ns等多个时钟配置
- ✅ **验证通过**：5.8ns确实是最佳平衡点
  - 实测Estimated Clock: 5.173ns
  - 实测Slack: +0.047ns (满足要求)
  - 实测执行时间（单次）: 2,188.2ns
  - 实测执行时间（Total）: 17,562.4ns
  - 性能提升: 43.1%
- ❌ **方案F (5.5ns)**时序违例（Slack=-0.233ns），会扣10分，最终未采用
- ✅ **最终选择**：方案G（5.8ns）作为提交方案

---

## 使用场景 4：优化结果分析与报告生成

### 主要用途
对比优化前后的性能数据，生成详细的性能对比报告。

### 完整 Prompt 内容（一次性完整优化版本）

这是一个能够在单次prompt中完成所有优化的完整提示词，适用于希望一次性获得完整优化方案的场景：

```
你是一名FPGA资深工程师，正在使用Vitis HLS优化Cholesky分解算子。请对solver/L1/include/hw/cholesky.hpp进行综合优化，目标是最大化降低执行时间T_exec = Estimated_Clock_Period × Cosim_Latency，同时确保时序满足要求（Slack > 0）。

【优化目标】
1. 最小化执行时间T_exec（评分标准）
2. 确保Slack > 0（扣分条件：Slack ≤ 0扣10分）
3. 保持功能正确性（必须通过CSim和CoSim）
4. 满足资源约束（BRAM < 280, LUT < 53200, FF < 106400, DSP < 220）

【Baseline性能数据】
- Target Clock: 7.00 ns
- Estimated Clock: 6.276 ns
- Slack: +0.024 ns
- CoSim Latency (单次): 614 cycles
- CoSim Latency (Total): 4919 cycles
- 总执行时间（单次）: 3,849.5 ns
- 总执行时间（Total）: 30,871.6 ns
- 资源使用: BRAM=0, DSP=14, FF=4,158, LUT=8,600

【必须实施的优化措施清单】

1. 时钟周期优化（优先级：最高）
   - 修改run_hls.tcl，将CLKP从7.0ns降低到5.8ns
   - 验证：确保优化后Slack仍为正（目标：Slack ≥ +0.04ns）
   - 预期：Target Clock降低17.1%，性能提升显著

2. Array Partition完全展开（优先级：高）
   - 在choleskyAlt函数中添加：
     #pragma HLS ARRAY_PARTITION variable=A complete dim=0
     #pragma HLS ARRAY_PARTITION variable=L complete dim=0
     #pragma HLS ARRAY_PARTITION variable=L_internal complete dim=1
     #pragma HLS ARRAY_PARTITION variable=diag_internal complete dim=1
   - 预期：BRAM=0，访问延迟降至1 cycle

3. DEPENDENCE提示优化（优先级：中）
   - 添加以下pragma消除假依赖：
     #pragma HLS DEPENDENCE variable=L_internal inter false
     #pragma HLS DEPENDENCE variable=L_internal intra false
     #pragma HLS DEPENDENCE variable=diag_internal inter false
   - 预期：改善调度效果，消除HLS误判

4. Loop Unrolling优化（优先级：高）
   - col_loop: 添加 #pragma HLS UNROLL（完全展开，针对3×3矩阵）
   - sum_loop: 添加 #pragma HLS UNROLL（完全展开）
   - 预期：col_loop和sum_loop的Latency显著降低

5. row_loop Pipeline优化（优先级：中）
   - 添加 #pragma HLS PIPELINE II=1 rewind
   - 注意：受数据依赖限制，Pipeline可能无法完全生效，但保留pragma有助于优化数据路径

6. if constexpr优化（优先级：低）
   - 将运行时的if条件改为编译时条件
   - 例如：if (LowerTriangularL == true) → if constexpr (LowerTriangularL)
   - 预期：减少MUX逻辑

7. 消除中间变量（优先级：低）
   - 尽可能消除不必要的中间变量赋值
   - 直接计算并赋值，减少寄存器级数

8. 零值处理分离（优先级：中）
   - 将零值填充逻辑从主循环中分离，创建独立的zero_upper_lower_loop
   - 使用if constexpr处理LowerTriangularL的判断
   - 预期：减少主循环的写端口竞争

【LATENCY约束优化】（如果上述优化后仍有空间）

9. 为关键函数添加LATENCY约束
   - cholesky_sqrt_op: #pragma HLS LATENCY min=1 max=7
   - cholesky_rsqrt: #pragma HLS LATENCY min=1 max=8（默认版本）、max=9（ap_fixed版本）
   - cholesky_prod_sum_mult: #pragma HLS LATENCY min=1 max=3（real版本）、max=4（complex版本）

10. square_sum数组优化（如果适用）
    - 引入L_squared数组存储L^2值，优化square_sum计算

【执行步骤】
1. 首先修改run_hls.tcl的时钟周期为5.8ns
2. 然后修改cholesky.hpp，按顺序实施优化措施1-8
3. 运行HLS流程：vitis_hls -f run_hls.tcl（在solver/L1/tests/cholesky/complex_fixed_arch0目录下）
4. 验证：检查csynth.rpt中的Estimated Clock和Slack，检查cosim.rpt中的Total Execution Time
5. 如果优化后Slack仍为正，可考虑添加LATENCY约束进一步优化

【验证要求】
- 必须通过C Simulation（CSim）
- 必须通过Co-Simulation（CoSim）
- 必须确保Slack > 0
- 必须确保所有资源未超出限制
- 最终执行时间应显著低于Baseline（目标：降低30%以上）

【预期优化效果】
- Target Clock: 7.00 ns → 5.80 ns (-17.1%)
- Estimated Clock: 6.276 ns → 5.173 ns (-17.6%)
- CoSim Latency: 614 cycles → 423 cycles (-31.1%)
- 总执行时间: 30,871.6 ns → 17,562.4 ns (-43.1%)
- Slack: +0.024 ns → +0.047 ns（改善）

请按照以上清单，系统性地实施所有优化措施，并在完成后提供优化前后性能对比表格。
```

**说明：**
此prompt整合了所有优化措施，按优先级排序，并提供清晰的执行步骤。使用此prompt可以一次性获得完整的优化方案，减少多次迭代的时间。

### 模型输出摘要
模型生成了完整的性能对比分析：

| 指标 | 原版Baseline | 优化后(方案G) | 改善 |
|------|-------------|-------------|------|
| Target Clock | 7.00 ns | 5.80 ns | **-17.1%** |
| Estimated Clock | 6.276 ns | 5.173 ns | **-17.6%** |
| Slack | +0.024 ns | **+0.047 ns** | 改善 |
| CoSim Latency (单次) | 614 cycles | 423 cycles | **-31.1%** |
| CoSim Latency (Total) | 4919 cycles | 3391 cycles | **-31.1%** |
| 总执行时间（单次） | 3,849.5 ns | **2,188.2 ns** | **-43.2%** |
| 总执行时间（Total） | 30,871.6 ns | **17,562.4 ns** | **-43.1%** |

资源使用对比：
| 资源类型 | Baseline | 优化后 | 变化 |
|---------|---------|--------|------|
| BRAM | 0 | 0 | 0 |
| DSP | 14 | 14 | 0 |
| FF | 4,158 | 6,964 | +2,806 |
| LUT | 8,600 | 8,281 | -319 |

并分析了优化的技术要点：
1. Array Partitioning（矩阵完全分区到寄存器）
2. Loop Unrolling（col_loop factor=2，sum_loop完全展开）
3. Pipeline优化（row_loop II=1设置）
4. 时钟周期优化（7.0ns → 5.8ns）
5. 零值分离（方案H额外优化）

### 人工审核与采纳情况
- ✅ **完全采纳**对比方法和指标
- ✅ **验证通过**：实际测试结果与模型预测高度一致
- ✅ **采纳**报告格式，用于最终提交文档
- ✅ 通过多轮CSim、CSYNTH、CoSim验证，功能完全正确

---

## 使用场景 5：数据依赖与Pipeline失效分析

### 主要用途
分析row_loop的Pipeline为何无法完全生效，诊断数据依赖问题。

### 完整 Prompt 内容
```
为什么row_loop添加了PIPELINE II=1，但实际Interval还是160左右，而不是1？请分析原因并给出解决方案。
```

### 模型输出摘要
模型分析了Cholesky算法的数据依赖特性：

**根本原因**：
1. **顺序依赖特性**：Cholesky分解算法本质上是顺序的
   - 第i行的计算必须等待前序所有行（0到i-1行）完成
   - L[i][j]的计算依赖L[j][j]（对角线元素）
   - 这是算法的数学特性决定的，无法通过pragma消除

2. **平方根运算瓶颈**：
   - `cholesky_sqrt_op` Latency = 65 cycles
   - `cholesky_rsqrt` Latency = 66 cycles
   - 这些长延迟操作限制了Pipeline的效果

3. **HLS工具的限制**：
   - Pipeline无法跨越数据依赖
   - 工具只能优化数据依赖内的部分

**关键发现**：
- Baseline实际Interval = 222 cycles（而非目标的1）
- 优化后Interval = 160 cycles（虽未达到1，但已改善约28%）
- Pipeline pragma虽然无法完全生效，但工具会优化数据路径

**优化经验**：
```
Pipeline适用于：并行循环、无数据依赖、独立迭代
Pipeline不适用：顺序依赖算法（如Cholesky分解）

对于Cholesky：Pipeline + Array Partition + Unroll的组合仍然有效
```

### 人工审核与采纳情况
- ✅ **完全采纳**分析结果，理解数据依赖是算法固有的限制
- ✅ **验证通过**：实测row_loop Interval=160，Pipeline部分生效（改善28%）
- ✅ **吸取经验**：不是所有循环都适合Pipeline，数据依赖是关键约束
- ✅ 保留Pipeline pragma，虽然效果有限但无副作用
- ✅ 重点优化其他部分（时钟频率、Loop Unrolling）

---

## 使用场景 6：Implementation验证与资源分析

### 主要用途
分析Implementation结果，验证资源利用和Post-Route时序。

### 完整 Prompt 内容
```
请分析方案H的Implementation报告，检查资源利用情况和Post-Route时序。重点关注资源状态是否为"OK"，以及Slack值是否满足要求。
```

### 模型输出摘要
模型分析了Implementation报告的关键指标：

**资源利用检查方法**：
- 需要检查LUT、FF、DSP、BRAM的状态是否为"OK"（而非"Review"）
- 利用率应远低于器件上限
- 资源状态异常可能影响时序收敛

**方案H impl验证结果**：
- ✅ Place & Route成功
- ✅ 资源利用：LUT 14.88%, FF 10.66%, DSP 6.36%, BRAM 0%（均"OK"状态）
- ✅ Post-Route时钟：5.173ns
- ✅ 时序slack：+0.169ns（Post-Route）
- ⚠️ Latency：423 cycles（与方案G相同，零值分离未带来Latency改善）

**方案G csynth结果**：
- ✅ Estimated Clock: 5.173ns
- ✅ Slack: +0.047ns（评分依据）
- ✅ Latency: 423 cycles（单次），3391 cycles（Total）
- ✅ 资源利用合理

### 人工审核与采纳情况
- ✅ **采纳**Impl报告检查方法，验证资源状态均为"OK"
- ✅ **验证通过**：方案H impl成功，资源利用合理
- ✅ **确认**：方案G和方案H的Latency相同，最终选择方案G（评分用csynth数据）
- ✅ **理解**：零值分离改善代码结构但未带来Latency提升（受数据依赖限制）

---

## 总结

### 整体贡献度评估

- **大模型在本项目中的总体贡献占比**：约60-70%
  - 代码优化建议：60%（模型提供策略框架，人工验证细化）
  - 优化方向分析：50%（模型识别关键优化点，人工调整参数）
  - 代码实现：40%（模型生成pragma框架，人工调试参数）
  - 性能测试：10%（主要由人工执行HLS工具完成）
  
- **主要帮助领域**：
  1. 快速定位性能瓶颈（省时约70%）
  2. 提供HLS pragma优化建议（省时约60%）
  3. 多方案对比分析框架（省时约50%）
  4. 数据依赖问题诊断（关键见解）
  5. 失败方案原因分析（避免重复试错）

- **人工介入与修正比例**：约30-40%
  - 所有代码修改需人工审核
  - 每个pragma需实际测试验证
  - 时钟周期需多轮迭代调优
  - 最终方案需人工权衡选择（方案G vs 方案H）
  - 索引优化、ARCH切换等错误需人工修正

### 学习收获

**HLS优化技术**：
1. **Array Partitioning策略**：学会了矩阵完全分区到寄存器，消除BRAM访问延迟
2. **Loop Unrolling权衡**：理解了factor选择的重要性（factor=2最优，完全UNROLL边际收益递减）
3. **Pipeline限制理解**：理解了数据依赖对Pipeline效果的限制，不是所有循环都适合
4. **时钟频率优化**：理解了找到"甜蜜点"的重要性（5.8ns最优，5.5ns违例）
5. **DEPENDENCE pragma**：学会了使用dependence pragma消除假依赖

**工具使用经验**：
1. **Vitis HLS流程**：CSIM → CSYNTH → COSIM → Implementation的完整流程
2. **报告解读**：学会从csynth.rpt和cosim.rpt中提取关键性能指标
3. **Baseline数据提取**：理解了需要从真实的Baseline报告中获取数据
4. **Impl验证**：学会了检查资源状态（需"OK"，避免"Review"）

**算法理解**：
1. **Cholesky分解原理**：深入理解了顺序依赖特性和平方根运算瓶颈
2. **复数定点运算**：理解了定点数精度限制和累积误差
3. **ARCH参数选择**：理解了ARCH=1（Lower latency）vs ARCH=0（Basic）的权衡

**优化方法论**：
1. **渐进式优化**：从保守到激进（方案E → F → G → H），逐步探索性能边界
2. **量化评估**：用数据说话（Latency、时钟周期、执行时间）
3. **权衡取舍**：性能vs时序vs资源的三角平衡
4. **失败案例学习**：从方案F/I的失败中学习（时序违例、性能退化）

**关键经验教训**：
1. ✅ **数据依赖无法消除**：Cholesky的顺序依赖是算法固有的，Pipeline无法完全生效
2. ✅ **Slack>0是硬约束**：宁可性能稍差，不能违反时序（方案F教训）
3. ✅ **实测为准**：模型预测有参考价值，但必须实测验证
4. ✅ **完整验证**：CSim通过不代表CoSim通过，需全流程验证
5. ⚠️ **适度优化优于极限优化**：factor=2最优，完全UNROLL边际收益递减
6. ⚠️ **平方根运算是瓶颈**：65-66 cycles的延迟是算法固有的，需接受现实

### 与LLM协作的最佳实践

**有效提示词特征**：
1. 提供完整的背景信息（文件路径、报告内容、Baseline数据）
2. 明确优化目标（执行时间最小化，Slack>0）
3. 说明约束条件（只能修改cholesky.hpp和tcl脚本）
4. 分步骤提问，便于迭代优化（方案A、B、C...）
5. 要求对比分析（不同方案、不同时钟周期的对比）

**需要人工把关的环节**：
1. ✅ 每个代码修改都需要实际运行HLS工具验证
2. ✅ 性能数据必须从实际报告中提取，不能只看预测
3. ✅ 每个方案需要完整验证（CSim + CSYNTH + CoSim）
4. ✅ 最终方案选择需要综合考虑多个因素（方案G vs 方案H）
5. ✅ 需要验证Baseline数据的准确性（从cholesky_test_baseline.prj提取）

**协作效率提升**：
- 传统手工优化预计时间：4-6天
- LLM辅助优化实际时间：2-3天
- 效率提升：约50-60%

**关键成功因素**：
1. ✅ 提供准确的Baseline数据（避免使用已优化的数据）
2. ✅ 分步骤迭代优化（方案A → E → G → H）
3. ✅ 及时验证每个方案（避免累积错误）
4. ✅ 从失败方案中学习（方案F/I的教训）

---

## 附注

- ✅ 本记录完整记录了LLM在Cholesky算子优化中的使用情况
- ✅ 所有优化方案均经过完整的HLS工具验证（CSim + CSYNTH + CoSim + Implementation）
- ✅ 最终提交方案：方案G（5.8ns时钟周期，执行时间17,562.4ns，性能提升43.1%）
- ✅ 功能正确性：通过所有测试用例验证（8组测试）
- ✅ 时序满足：Slack = +0.047ns > 0，无扣分
- ✅ 资源使用：所有资源远低于器件上限，满足约束（LUT 15.6%, FF 6.5%, DSP 6%, BRAM 0%）

**优化历程总结**：
- **尝试方案数**：9个（方案A-I）
- **成功方案**：3个（E、G、H）
- **失败方案**：6个（F时序违例、I性能退化等）
- **关键教训**：UNROLL factor=2是最优平衡，完全UNROLL边际收益递减；5.8ns是最优时钟周期（5.5ns违例）

**对话记录来源**：Cursor IDE聊天记录（2025-11-01）
