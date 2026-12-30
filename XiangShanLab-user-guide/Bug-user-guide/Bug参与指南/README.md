# 香山 Bug 参与指南

[香山 #6851](https://github.com/OpenXiangShan/XiangShan/issues/6851) 中，向量加载指令命中了元素 8，处理器却把元素 0 的地址写进了 `mtval`。怎样复现这个错误？现有 ACT4 测试能触发并检出它吗？

<a id="工作流程"></a>

![分析流程分三步。先定位缺陷版本并在香山上复现，再整理架构条件表、组合测试场景，最后对照 ACT4 的测试计划、覆盖点和用例。](assets/bug-analysis-steps.png)

[1. 复现历史 Bug](#复现历史-bug)　·　[2. 扩展测试场景](#扩展测试场景)　·　[3. 对照 ACT4](#对照-act4)

<a id="认领-bug"></a>
<a id="自己创建任务"></a>
<a id="4-提交分析材料并申请验收"></a>
<a id="第-4-步提交-bug-分析-pr"></a>
<a id="41-整理-010203-三份材料"></a>
<a id="42-提交-xiangshanlab-交付-pr"></a>
<a id="第-5-步申请验收并跟进评审"></a>
<a id="上游补测-issue-模板"></a>

如需创建或认领任务，可先查看[社区任务指南](../../task-participation.md)。

<a id="复现历史-bug"></a>
<a id="第-2-步复现缺陷"></a>
<a id="1-复现-bug-并分析波形"></a>

## 1. 复现历史 Bug

### 1.1 定位缺陷版本

先读 [Issue 中的运行环境与复现步骤](../../../xiangshan-bugs-library/xiangshan-bugs-src/issue-6851/description.md#environment)，再核对[复现目录](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/README.md#快速复跑)里的程序和仿真器。复现时要固定三个条件。

| 核对项 | #6851 使用的值 |
| --- | --- |
| 香山 RTL 版本 | `kunminghu-v2` 分支上的 `e7bab53e66dfb3c4a1d11cf9519b0396f8576cae` |
| 处理器配置 | `KunminghuV2Config`，单核（`NUM_CORES=1`） |
| 复现程序 | `vtrig.bin`，先看[源码中的场景 B](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/src/vtrig.s#L56-L59) |

场景 B 用 `vle8.v` 从 `buf` 连续加载 9 个字节，元素从 0 开始编号。地址触发器设为 `tdata2=buf+8`，因此访问第 9 个字节时，应触发断点异常，`vstart` 应为 `8`，`mtval` 应为 `buf+8`。

### 1.2 在香山上复现

`emu` 二进制文件不随 Git 仓库分发。按[仿真器说明](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/artifacts/emulator/README.md)准备匹配的文件。自行编译时，在上述提交的香山源码根目录执行 `make emu CONFIG=KunminghuV2Config NUM_CORES=1`，并把下面的 `EMU` 改成生成的 `build/emu` 的绝对路径。

在 **XiangShanLab 仓库根目录**执行以下命令。`--no-diff` 关闭外部差分比对，`vtrig.bin` 仍会自行检查异常寄存器。

```bash
CASE_DIR="$PWD/xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851"
EMU="$CASE_DIR/artifacts/emulator/emu-e7bab53e66dfb3c4a1d11cf9519b0396f8576cae-KunminghuV2Config"

"$EMU" -i "$CASE_DIR/case/programs/bin/vtrig.bin" \
  --no-diff --ram-size=8386560MB -C 2000000 > vtrig.log 2>&1
grep -E '^[ABDF] |^FAIL|HIT BAD TRAP' vtrig.log
```

找到输出中以 `B` 开头的行，也可以直接打开[原始日志](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/run/runs/vtrig-selfcheck/emu.log#L3-L10)。括号前是实测值，`required` 后是预期值。逐项对照，找出哪一项导致了 `WRONG`。

![场景 B 的 mcause 和 vstart 分别为 3 和 8，均符合预期。mtval 应为 buf+8，实测为 buf。](assets/issue-6851-trap.png)

**复现判据**是 `mcause=3`、`vstart=8`，同时 `mtval=buf`。对照[反汇编](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/disasm/vtrig.disasm#L59-L70)，出错的 `vle8.v` 位于 `0x800000e2`。本例 `buf=0x80002000`，所以异常地址应为 `0x80002008`，实测少了 8 字节。

> 在缺陷版本上，程序会打印 `FAIL`，以 `HIT BAD TRAP at pc = 0x80000302` 结束，退出码为 `1`。这个 PC 指向自检程序的退出指令。定位出错的向量访存时，要回到场景 B 的 `vle8.v`。

<a id="2-分析-rtl-根因"></a>

[复现报告中的 RTL 分析](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/report/run_report.md#rtl-分析)说明了两个寄存器为何给出不同的结果。`LoadUnit` 用命中元素的偏移计算 `vstart`，而 `VMergeBuffer` 把所在 16 字节访存分组中**首个有效字节的地址**上报给 `mtval`。可以通过改变掩码来验证这个解释。

<a id="扩展测试场景"></a>

## 2. 扩展测试场景

### 2.1 整理架构条件表

以场景 B 为基准，把[触发器设置](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/src/vtrig.s#L6-L29)和[访存指令](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/src/vtrig.s#L56-L67)整理成表。每次只改变一项测试条件，并同步调整对应的触发器配置。

| 架构条件 | 场景 B | 对照方式 |
| --- | --- | --- |
| 执行环境 | M 模式，`mstatus.MIE=1`，启用向量扩展和 `Sdtrig` | 保持不变 |
| 触发器 | 触发器 0，`mcontrol6`，精确匹配地址，`action=0` | 加载、存储分别启用对应的触发位 |
| 访存指令 | `vle8.v`，基址为 16 字节对齐的 `buf` | 换成 `vse8.v` |
| 向量配置 | `vl=9`，`SEW=8`，`LMUL=4`，初始 `vstart=0` | 保持 9 个元素在同一访存分组内 |
| 有效元素 | 元素 0–8 全部有效 | 屏蔽元素 0–3，保留元素 8 |
| 触发地址 | `tdata2=buf+8` | 改为 `buf`，让触发器命中元素 0 |
| 异常结果 | `mcause=3`、`vstart=8`、`mtval=buf+8` 为预期值 | 按目标元素重新计算预期编号和地址 |

### 2.2 组合出多种场景

先做一个预测。保持触发地址为 `buf+8`，只屏蔽前四个元素。如果 `mtval` 取自首个有效字节，它就会从 `buf` 变成 `buf+4`，而 `vstart` 仍为 `8`。

![场景 B 和 D 都命中元素 8。屏蔽元素 0 到 3 后，首个有效元素变成 4，实测 mtval 也随之变为 buf+4。](assets/issue-6851-mask.png)

用同一份 `vtrig.log` 核对下表。A、B、D、F 是 [`vtrig.s`](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/src/vtrig.s#L56-L67) 中的场景编号，四组都使用 `vl=9`，实测 `mcause` 均为 `3`。

| 场景 | 相对 B 的变化 | 实测 `vstart` | 预期 `mtval` | 实测 `mtval` | 结果 |
| --- | --- | --- | --- | --- | --- |
| A | 触发地址改为 `buf` | 0 | `buf` | `buf` | 正常 |
| B | 基准，加载 9 个字节 | 8 | `buf+8` | `buf` | 复现 |
| D | 用 `0xfff0` 屏蔽元素 0–3 | 8 | `buf+8` | `buf+4` | 复现 |
| F | 换成存储指令 `vse8.v` 和存储触发器 | 8 | `buf+8` | `buf` | 复现 |

<a id="触发条件的形式化描述"></a>

**筛选 ACT4 用例时，先找两个元素。** 在这组单字节、同一访存分组的场景中，记触发器命中的有效元素为 `i`，首个有效元素为 `j`。正确地址为 `buf+i`，缺陷版本上报 `buf+j`。当 `j < i` 时，两者才会不同。场景 A 中两者重合，适合作为对照。若元素 `i` 被屏蔽，访问就不会命中该触发器。

<details>
<summary>展开查看触发条件的形式化描述</summary>

按 [RISC-V ISA Formalization 的公式结构](https://github.com/XiangShanLab/riscv-isa-formalization/blob/1bba383374fb2aad1a476c62709d8951710a3c78/workflow.md#L60-L87)，把执行前的状态和指令写在左侧，把预期的寄存器值与异常写在右侧。

以下只讨论表中四个场景。每个元素占 1 字节，基址 $b$ 非零且按 16 字节对齐，9 个元素都落在同一个访存分组内。缓冲区可正常访问，只有触发器 0 启用。

- $I$ 为 `vle8.v` 或 `vse8.v`。对应的 `tdata1` 配置值 $T_I$ 分别为 `0x6000000000000041` 和 `0x6000000000000042`，见[复现程序的触发器设置](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/src/vtrig.s#L6-L14)。
- $i$ 是 `tdata2` 指向的元素编号，地址为 $b+i$。有效元素集合为 $S=\{k\in\{0,\ldots,8\}\mid \mathrm{vm}=1\lor v_0[k]=1\}$。不使用掩码时 `vm=1`，使用掩码时只访问 `v0` 对应位为 1 的元素。

**（VLE8.0 / VSE8.0）向量状态关闭。** 此时执行目标指令会引发非法指令异常。

$$
\begin{aligned}
& \mathrm{Priv}=\mathrm{M}\\
& \land\ \mathrm{impl}(\mathrm{V})\\
& \land\ \mathrm{mstatus.VS}=\mathrm{Off}(0)\\
& \land\ \mathrm{instr}=I
\end{aligned}
\longrightarrow
\{\, \mathrm{exception}=\{\mathrm{IllegalInstruction}(2)\} \,\}
$$

**（VLE8.1 / VSE8.1）地址触发器命中有效元素。** 撇号表示进入异常处理程序时的预期值。这里取 `mtval` 报告非零地址的分支，此时它应指向引发断点的元素。

$$
\begin{aligned}
& \mathrm{Priv}=\mathrm{M}\\
& \land\ \mathrm{impl}(\mathrm{V})\\
& \land\ \mathrm{impl}(\mathrm{Sdtrig})\\
& \land\ \mathrm{mstatus.VS}\ne\mathrm{Off}(0)\\
& \land\ \mathrm{mstatus.MIE}=1\\
& \land\ (\mathrm{SEW},\mathrm{LMUL})=(8,4)\\
& \land\ (\mathrm{vl},\mathrm{vstart})=(9,0)\\
& \land\ \mathrm{tdata1}=T_I\\
& \land\ x[rs1]=b\\
& \land\ (b>0\land b\bmod 16=0)\\
& \land\ \mathrm{tdata2}=b+i\\
& \land\ i\in S\\
& \land\ \mathrm{instr}=I
\end{aligned}
\longrightarrow
\{\, \begin{gathered}
\mathrm{mcause}'=3,\ \mathrm{vstart}'=i,\\
\mathrm{mtval}'=b+i,\\
\mathrm{exception}=\{\mathrm{Breakpoint}(3)\}
\end{gathered} \,\}
$$

把上式左侧条件记作 $P$。当 $i\in S$ 时，令 $j=\min S$ 表示首个有效元素。香山缺陷版本把 $b+j$ 写入 `mtval`。只有 $j<i$ 时，这个地址才与预期的 $b+i$ 不同。

$$
\begin{aligned}
\mathrm{Candidate}_{6851} &\iff P \land (j<i)\\
\mathrm{Reproduced}_{6851} &\iff \mathrm{Candidate}_{6851}\\
&\quad \land\ (\mathrm{mcause},\mathrm{vstart},\mathrm{mtval})_{\mathrm{obs}}=(3,i,b+j)
\end{aligned}
$$

用 $\mathrm{Candidate}_{6851}$ 筛选 ACT4 输入，用 $\mathrm{Reproduced}_{6851}$ 核对目标指令的异常日志。下标 $\mathrm{obs}$ 表示实际读到的值。若元素 $i$ 被屏蔽，则 $i\notin S$，该输入不满足触发条件。

</details>

<details>
<summary>公式依据（RISC-V ISA v20260120 和 Debug v1.0）</summary>

- 向量状态和异常时的元素编号见卷 I [§31.3.2 Vector Context Status in mstatus，手册第 280 页，PDF 第 299 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-unprivileged.pdf#page=299) 和 [§31.17 Exception Handling，手册第 369 页，PDF 第 388 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-unprivileged.pdf#page=388)。
- 异常编号和非零 `mtval` 的含义见卷 II [§3.1.15 Machine Cause (mcause) Register，表 16，手册第 50 页，PDF 第 57 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-privileged.pdf#page=57) 和 [§3.1.16 Machine Trap Value (mtval) Register，手册第 52 页，PDF 第 59 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-privileged.pdf#page=59)。
- 向量访存的逐元素匹配和触发地址见 Sdtrig [§5.1.5.2 Combined Accesses](https://docs.riscv.org/reference/debug/v1.0/Sdtrig.html#5-1-5-2-combined-accesses) 和 [Match Control Type 6](https://docs.riscv.org/reference/debug/v1.0/Sdtrig.html#csr-mcontrol6)。

</details>

<a id="3-调查-act4-测试覆盖"></a>
<a id="第-3-步现有-act4-测试能检出这个缺陷吗"></a>
<a id="对照-act4"></a>

## 3. 对照 ACT4

[原始 Issue](../../../xiangshan-bugs-library/xiangshan-bugs-src/issue-6851/description.md#additional-context) 记载，报告者在 `vector_accesses` 和 `vector_mask` 测试中发现了这个问题。下面以 ACT4 提交 `4e220367` 的 `Sdtrig` 机器模式测试为例，核对生成的用例包含哪些场景，以及怎样判断自检能否检出地址错误。

### 3.1 核对测试计划

打开 [`Sdtrig_Sm.yaml`](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/testplans/priv/Sdtrig_Sm.yaml#L139-L168)，搜索 `cp_vector_accesses` 和 `cp_vector_mask`。把计划中的 `scratch` 看作复现程序的 `buf`。

| 测试计划 | 计划检查什么 | 对照 #6851 时要找什么 |
| --- | --- | --- |
| `cp_vector_accesses` | 向量访存按元素匹配地址，访问范围覆盖触发地址时应产生断点异常 | 从 `scratch` 加载或存储 9 个字节，触发器设在 `scratch+8` |
| `cp_vector_mask` | 目标元素有效时应命中，被屏蔽时不应命中 | 元素 8 保持有效时，是否还改变了首个有效元素的位置 |

### 3.2 检查覆盖点与用例

先看[覆盖点定义](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/coverpoints/priv/Sdtrig_coverage.svh#L256-L257)。`cp_vector_accesses` 组合了触发地址、向量长度和访存类型等条件。`cp_vector_mask` 区分元素 8 是否有效。要确认场景 D，还要查看[生成器](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/generators/testgen/src/testgen/priv/extensions/Sdtrig.py#L1562-L1616)实际写入 `v0` 的掩码。

按 [ACT4 环境搭建指南](../../ACT4-user-guide/ACT4-环境搭建指南.md#resume)设置 `ACT4_ROOT`。在 `riscv-arch-test` 仓库中确认提交号前缀为 `4e220367`，再生成汇编。不同版本的文件名和行号可能变化。

```bash
cd "$ACT4_ROOT"
git rev-parse --short=8 HEAD
make tests EXTENSIONS=Sdtrig

ACCESS=tests/priv/Sdtrig/Sdtrig_Sm_vector_accesses-00.S
MASK=tests/priv/Sdtrig/Sdtrig_Sm_vector_mask-00.S

# 查找场景 B 的触发器配置和加载指令
sed -n '180,194p' "$ACCESS"
grep -n -A8 'trig_num_0_td2_scratch8_vl_9_sew8_load:' "$ACCESS"

# 对照场景 D，查看元素 8 有效和被屏蔽时的掩码
grep -n -A1 -E 'trig_num_0_td2_scratch8_(active|masked)_sew8_load:' "$MASK"
```

![将场景 B 对应的 ACT4 标签拆为四段。td2_scratch8 表示触发地址 scratch+8，vl_9 表示长度 9，sew8 表示元素宽度 8 位，load 对应 vle8.v。](assets/issue-6851-act4.png)

以场景 B 为例，先在标签上方找到 `LA(x14, scratch+8)` 和 `csrw tdata2, x14`。再看标签下方的 `LA(x8, scratch)`、`vsetivli x0, 9, e8, m4, ta, ma` 和 `vle8.v v8, (x8)`。这样就能确认**访存从 `scratch` 开始，触发器匹配 `scratch+8`**。按同样的方法核对其他场景。

| 场景 | 生成的汇编中可查到的标签片段或掩码 | 对照结果 |
| --- | --- | --- |
| A | `td2_scratch_vl_9_sew8_load` | `i=j=0`，作为对照 |
| B | `td2_scratch8_vl_9_sew8_load` | `j=0 < i=8`，候选加载用例 |
| D | 8 位加载使用 `0xffff` 或 `0xfeff` | 前者从元素 0 开始，后者屏蔽了元素 8。两者都不满足 `j=4 < i=8` |
| F | `td2_scratch8_vl_9_sew8_store` | `j=0 < i=8`，候选存储用例 |

### 3.3 判断能否触发和检出

在 ACT4 仓库根目录按昆明湖 V2 配置生成 `Sdtrig` 自检程序，查找与上面两份汇编同名的 ELF。

```bash
make elfs CONFIG_FILES=config/cores/xiangshan/xiangshan-kmhv2/test_config.yaml EXTENSIONS=Sdtrig
find work/xiangshan-kmhv2/elfs -name 'Sdtrig_Sm_vector_accesses-00.elf' -o -name 'Sdtrig_Sm_vector_mask-00.elf'
```

用第 1 步的香山版本和配置[运行找到的自检 ELF](../../ACT4-user-guide/ACT4-测试运行指南.md#xiangshan)，保留原始输入和自检逻辑。按以下顺序读运行日志。

1. **是否执行到目标指令？** 在该 ELF 的反汇编中定位目标指令，用它的 PC 对齐执行日志。若提前出现其他异常，记录首次异常的位置，结论为证据不足。
2. **是否触发同一错误？** 以 B 为例，确认触发地址是 `scratch+8`。若 `vle8.v` 引发断点异常，`vstart=8` 且 `mtval=scratch`，就复现了同一错误。
3. **自检是否检出？** 找到自检比较 `mtval` 的位置。因地址不符而失败，说明能检出。若出现同一错误而自检仍通过，说明已触发但未检出。

> 该版本的[香山 CI 配置](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/config/cores/xiangshan/ci.yaml#L66-L71)跳过了 `Sdtrig`，因为访问 `tdata3` 会引发非法指令异常。若运行停在这里，仅凭自检失败无法判断 `mtval` 是否出错。

**本次对照结论**　在 `4e220367` 生成的上述两份机器模式汇编中，A 可作对照，B 和 F 有匹配的候选输入。8 位掩码加载中未找到 D 所需的组合，即屏蔽元素 0–3 且元素 8 仍有效。要确认该版本能否触发并检出 #6851，还需核对缺陷版本上的 ACT4 执行日志和自检结果。
