# 香山 Bug 参与指南

先[创建与认领 Bug 分析任务](#认领-bug)，再按下表开展分析。完整流程见 [#5943 实战教程](../issue-5943/README.md)。

**现有 ACT4 用例能否在香山缺陷版本上触发同一个 Bug？** 如果能触发，还要看用例的自检能否发现这个错误。

<a id="工作流程"></a>

|  [复现历史 Bug](#复现历史-bug)  |                [扩展测试场景](#扩展测试场景)                |          [对照 ACT4](#对照-act4)          |
| :----------------------------: | :--------------------------------------------------------: | :--------------------------------------: |
| 定位缺陷版本，在香山上复现错误 | [形式化描述触发条件](#触发条件的形式化描述)，组合出多种场景 | 核对测试计划、覆盖点和用例，实测能否触发 |

<a id="认领-bug"></a>

## 第 1 步：创建与认领 Bug 分析任务

[查看待认领的 Bug 分析任务](<https://github.com/OpenXiangShan/XiangShanLab/issues?q=is%3Aissue%20is%3Aopen%20label%3Abug-task%2Favailable>) · [查看我已认领的 Bug 分析任务](<https://github.com/OpenXiangShan/XiangShanLab/issues?q=is%3Aissue%20is%3Aopen%20label%3Abug-task%20assignee%3A%40me>)

你可以认领已有任务，也可以自己选题。自选题时，先用香山 Issue 编号搜索[已有的 Bug 分析任务](<https://github.com/OpenXiangShan/XiangShanLab/issues?q=is%3Aissue%20label%3Abug-task>)，确认没有对应任务后再创建。

### 自己创建任务

有 XiangShanLab 仓库写权限的贡献者可以自己发布并认领任务。若没有写权限，可将香山 Issue 链接和分析计划发给香山团队，请团队代为发布，再由你认领。

1. 在 XiangShanLab 的 **Issues → New issue** 中选择[创建 Bug 分析任务](https://github.com/OpenXiangShan/XiangShanLab/issues/new?template=bug_task.yml)，保留标题前缀 `[TASK]`，例如 `[TASK] 香山 Issue #5943`。
2. 选择所属目录，在「香山 Issue」中填写缺陷链接或编号（如 [5943](https://github.com/OpenXiangShan/XiangShan/issues/5943)），写清复现目标和分析范围。
3. 按需调整预填的交付清单，填写难度、预估工时和质押积分后提交。表单会自动添加 `bug-task` 标签。

### 认领任务

1. 看到 `bug-task/available` 标签后，在 XiangShanLab 任务单下单独评论 `/assign`。
2. 由原发布人单独评论 `/confirm`。**自己发布、自己认领时**，等机器人列出你的账号为申请人后，再由你发送这条评论。
3. 确认 **Assignees** 中有你的账号，查看机器人给出的截止时间，并在认领后 **12 小时内**[确认质押](../../task-participation.md#2-在任务下申请认领)。接下来[复现历史 Bug](#复现历史-bug)、[扩展测试场景](#扩展测试场景)，再[对照 ACT4](#对照-act4)。

**Bug 分析和 ACT4 补测分别认领、独立验收。** 想直接参与补测，可[认领已有的 TODO 任务](../../ACT4-user-guide/ACT4-社区参与指南/README.md#认领-todo)。

### 退领与取消任务

- **尚未关联交付 PR**：如需退领，在原任务单下单独评论 `/unclaim`。机器人确认退领后，任务重新开放认领。
- **已关联交付 PR**：如需退领，先关闭尚未合并的交付 PR，等机器人解除关联后，再在原任务单下单独评论 `/unclaim`。
- **取消任务**：如果任务创建有误或决定终止，发布人可在任务显示 `bug-task/available`（待认领）时，点击 **Close issue** 旁的下拉箭头，选择 **Close as not planned** 并确认关闭。

> 已有人申请或认领时，请先退领。直接关闭任务单，机器人会自动重新打开。

<a id="第-2-步复现缺陷"></a>
<a id="1-复现-bug-并分析波形"></a>

## 复现历史 Bug

1. **定位缺陷版本。** 从香山 Issue 的正文、评论和附件中找到提交号、处理器配置、复现程序和运行命令。记下预期结果和实际错误。
2. **在香山上复现。** 用对应版本和配置编译 `emu`，运行原始程序。缺少现成用例时，从出错指令和初始状态构造[最小复现用例](../issue-5943/README.md#24-如果-issue-没有自带测试用例)。
3. **明确错误的判据。** 用指令地址（PC）对齐反汇编、日志和波形，找出最早偏离预期的值。沿着 RTL 追踪这个值的来源，记录复现命令、关键日志和仍需验证的条件。
   <a id="2-分析-rtl-根因"></a>

以[香山 #6851](https://github.com/OpenXiangShan/XiangShan/issues/6851) 为例，在提交 `e7bab53e66` 上使用单核 `KunminghuV2Config` [运行复现程序](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/README.md#快速复跑)。在场景 B 中，`vle8.v` 从 `buf` 开始加载 9 个字节。地址触发器设在 `buf+8`，应当命中元素 8（从 0 开始编号）。

| 观察项                  | 预期              | 香山实测 |
| ----------------------- | ----------------- | -------- |
| 异常原因 `mcause`     | `3`（断点异常） | `3`    |
| 命中元素编号 `vstart` | `8`             | `8`    |
| 异常地址 `mtval`      | `buf+8`         | `buf`  |

**触发器命中了正确的元素，`mtval` 却记录了错误的地址。** 香山用命中元素的偏移计算 `vstart`，而 `VMergeBuffer` 上报了该元素所在的 16 字节访存分组中第一个有效字节的地址。后续测试要同时检查元素编号和异常地址。详见 [#6851 复现报告](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/report/run_report.md)。

## 扩展测试场景

### 整理架构条件表

从复现程序中提取初始状态、指令、操作数和预期结果。先固定香山版本和配置，再找出可以独立改变的条件。

| 架构条件            | #6851 的复现场景                                        | 可以怎样变化                        |
| ------------------- | ------------------------------------------------------- | ----------------------------------- |
| 执行环境            | M 模式，`mstatus.MIE=1`，启用向量扩展和 `Sdtrig`    | 固定这些条件，便于比较各组结果      |
| 触发器配置          | `mcontrol6`，按地址精确匹配，`action=0`（断点异常） | 触发器的加载或存储使能位随指令切换  |
| 指令和基址          | `vle8.v`，基址为 `buf`                              | 换成 `vse8.v`，相应改用存储触发器 |
| 向量长度和掩码      | `vl=9`，所有元素有效                                  | 缩短向量，或屏蔽部分元素            |
| 触发地址 `tdata2` | `buf+8`                                               | 改为 `buf`，让触发器命中元素 0    |
| 结果检查            | 发生断点异常时核对 `vstart` 和 `mtval`              | 按实际命中的元素计算预期编号和地址  |

### 触发条件的形式化描述

把架构条件表写成公式。左侧依次写执行环境、扩展、状态字段、操作数和指令，右侧写预期的状态变化和异常。对出错的字段，分别写出规范预期值和缺陷版本的计算结果。求出两者不同的输入范围，就能据此筛选 ACT4 用例。写法参考 [RISC-V ISA Formalization 的公式结构](https://github.com/XiangShanLab/riscv-isa-formalization/blob/1bba383374fb2aad1a476c62709d8951710a3c78/workflow.md#L60-L87)。

以下分析香山 #6851 的 A、B、D、F 四个场景。每个元素占 1 字节，基址 $b$ 非零且按 16 字节对齐，9 个元素都落在同一个访存分组内。缓冲区可正常访问，只有触发器 0 启用。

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

**哪些输入能暴露这个 Bug？** 把上式左侧条件记作 $P$。当 $i\in S$ 时，令 $j=\min S$ 表示首个有效元素。香山缺陷版本把 $b+j$ 写入 `mtval`。只有 $j<i$ 时，这个地址才与预期的 $b+i$ 不同。

$$
\begin{aligned}
\mathrm{Candidate}_{6851} &\iff P \land (j<i)\\
\mathrm{Reproduced}_{6851} &\iff \mathrm{Candidate}_{6851}\\
&\quad \land\ (\mathrm{mcause},\mathrm{vstart},\mathrm{mtval})_{\mathrm{obs}}=(3,i,b+j)
\end{aligned}
$$

用 $\mathrm{Candidate}_{6851}$ 筛选 ACT4 输入，用 $\mathrm{Reproduced}_{6851}$ 核对目标指令的异常日志。下标 $\mathrm{obs}$ 表示实际读到的值。若元素 $i$ 被屏蔽，则 $i\notin S$，该输入不满足触发条件。

<details>
<summary>公式依据（RISC-V ISA v20260120 和 Debug v1.0）</summary>

- 向量状态和异常时的元素编号见卷 I [§31.3.2 Vector Context Status in mstatus，手册第 280 页，PDF 第 299 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-unprivileged.pdf#page=299) 和 [§31.17 Exception Handling，手册第 369 页，PDF 第 388 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-unprivileged.pdf#page=388)。
- 异常编号和非零 `mtval` 的含义见卷 II [§3.1.15 Machine Cause (mcause) Register，表 16，手册第 50 页，PDF 第 57 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-privileged.pdf#page=57) 和 [§3.1.16 Machine Trap Value (mtval) Register，手册第 52 页，PDF 第 59 页](https://docs.riscv.org/reference/isa/v20260120/_attachments/riscv-privileged.pdf#page=59)。
- 向量访存的逐元素匹配和触发地址见 Sdtrig [§5.1.5.2 Combined Accesses](https://docs.riscv.org/reference/debug/v1.0/Sdtrig.html#5-1-5-2-combined-accesses) 和 [Match Control Type 6](https://docs.riscv.org/reference/debug/v1.0/Sdtrig.html#csr-mcontrol6)。

</details>

### 组合出多种场景

以能复现错误的场景 B 为基准，分别改变触发地址、掩码和访存类型。下表选取 [#6851 复现程序](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/case/programs/src/vtrig.s#L56-L67)中的四组实测结果，均为 `vl=9`。

| 场景                  | 指令和掩码                | 触发地址  | 实测 `vstart` | 预期 `mtval` | 实测 `mtval` |
| --------------------- | ------------------------- | --------- | --------------- | -------------- | -------------- |
| A · 命中首元素       | `vle8.v`，全部有效      | `buf`   | 0               | `buf`        | `buf`        |
| B · 命中元素 8       | `vle8.v`，全部有效      | `buf+8` | 8               | `buf+8`      | `buf`        |
| D · 改变首个有效元素 | `vle8.v`，屏蔽元素 0–3 | `buf+8` | 8               | `buf+8`      | `buf+4`      |
| F · 改为存储         | `vse8.v`，全部有效      | `buf+8` | 8               | `buf+8`      | `buf`        |

场景 A 中 $i=j=0$，正确地址和缺陷版本上报的地址相同。B 和 F 中 $i=8$、$j=0$，实测 `mtval=buf`。D 仍命中 $i=8$，但屏蔽前四个元素后 $j=4$，实测 `mtval=buf+4`。因此 B、D、F 均满足复现判据。详见[原始运行日志](../../../xiangshan-bugs-library/xiangshan-bug-test-suites/05_向量单元_Vector-Unit/issue-6851/run/runs/vtrig-selfcheck/emu.log#L3-L10)。

<a id="3-调查-act4-测试覆盖"></a>
<a id="第-3-步现有-act4-测试能检出这个缺陷吗"></a>
<a id="对照-act4"></a>

## 对照 ACT4，判断现有用例能否触发 Bug

### 核对测试计划、覆盖点和用例

**已有 ACT4 用例曾触发香山 #6851。** [原始 Issue](../../../xiangshan-bugs-library/xiangshan-bugs-src/issue-6851/description.md#additional-context) 记载，报告者通过 `vector_accesses` 和 `vector_mask` 测试发现了这个问题。复现程序中的场景 B 就来自失败的 ACT 用例。

要确认自己使用的版本覆盖了哪些场景，先记下 ACT4 提交号和目标配置，再逐项核对。下面以提交 `4e220367` 的 `SdtrigSm` 为例。

| 核对内容 | 在哪里查                                                                                                                                                                                       | 以场景 B 为例                                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 测试计划 | [`Sdtrig_Sm.yaml`](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/testplans/priv/Sdtrig_Sm.yaml#L139-L168)                                            | 查找向量访存触发器的匹配地址、访问长度和元素宽度。                                                                                                   |
| 覆盖点   | [`Sdtrig_coverage.svh`](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/coverpoints/priv/Sdtrig_coverage.svh#L256-L257)                                | `cp_vector_accesses` 组合地址、长度和访存类型。`cp_vector_mask` 还区分目标元素是否被屏蔽。                                                       |
| 具体用例 | [`Sdtrig.py` 生成器](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/generators/testgen/src/testgen/priv/extensions/Sdtrig.py#L1562-L1616)及生成的汇编 | 在 `tests/priv/SdtrigSm/SdtrigSm_vector_accesses-00.S` 中搜索 `td2_scratch8_vl_9_sew8_load`，核对 `tdata2=scratch+8`、`vl=9` 和 `vle8.v`。 |

这里的 `scratch` 对应复现程序中的 `buf`。按同样的方法，把每个场景与生成的汇编逐一对照。

| 场景 | 在生成的汇编中查到的输入                                                        | 代入触发条件后的结论                                                          |
| ---- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| A    | `td2_scratch_vl_9_sew8_load`                                                  | $i=j=0$，可作对照                                                           |
| B    | `td2_scratch8_vl_9_sew8_load`                                                 | $j=0<i=8$，是候选加载用例                                                   |
| D    | `SdtrigSm_vector_mask-00.S` 中，8 位元素加载使用掩码 `0xffff` 或 `0xfeff` | 前者 $j=0$，后者屏蔽了元素 8。两者都缺少 D 的组合 $j=4<i=8$（`0xfff0`） |
| F    | `td2_scratch8_vl_9_sew8_store`                                                | $j=0<i=8$，是候选存储用例                                                   |

### 在缺陷版本上运行 ACT4 原有用例

用复现历史 Bug 时的香山版本和配置，[运行对应的 ACT4 自检 ELF](../../ACT4-user-guide/ACT4-测试运行指南.md#xiangshan)。**先运行原有用例，保留原始输入和自检逻辑。** 如果改动输入后才复现，结果记入扩展场景，原用例的覆盖结论以改动前的运行为准。

1. **是否触发？** 对照反汇编和执行日志，确认运行到了目标指令、输入满足触发条件，并出现了同一错误。例如，若上述 `vle8.v` 触发断点时 `vstart=8`、`mtval=scratch`，而预期地址为 `scratch+8`，就重现了场景 B 的错误。
2. **是否检出？** 如果已经触发，检查自检程序是否比较了出错的值，并因此报告失败。记录失败位置、预期值和实际值。

如果用例在到达目标指令前就失败，记录最先出现的异常。例如，该版本的[香山 CI 配置](https://github.com/riscv/riscv-arch-test/blob/4e22036707f9218bd668a3b8a15c562259696e50/config/cores/xiangshan/ci.yaml#L66-L71)因访问 `tdata3` 会引发非法指令异常而跳过了 `Sdtrig`。仅凭这类异常无法判断是否触发了向量访存的地址错误。

### 记录覆盖结论

| 原有用例的运行结果                         | 结论                   | 需要记录的证据                               |
| ------------------------------------------ | ---------------------- | -------------------------------------------- |
| 出现同一错误，自检因此失败                 | 能触发，能检出         | 用例名、出错指令 PC、实际错误和自检失败位置  |
| 出现同一错误，自检仍通过                   | 能触发，未检出         | 错误值、实际执行的检查和遗漏的检查项         |
| 已查范围内的用例都缺少必要条件             | 该范围内未覆盖触发场景 | 查过的测试计划、生成器、用例和缺少的输入组合 |
| 只看到通过或失败，无法确认目标指令及其结果 | 证据不足               | 已查范围、运行受阻的位置和待核实的条件       |

例如，香山 #5943 的两个 ACT4 自检 ELF 均通过。四处相关的 `vsse16.v` 都只访问一个元素（`vl=1`），而原 Bug 需要多个元素的存储异常参与比较。调查者进一步核对了生成器和相关测试计划，才确认该版本在调查范围内缺少触发场景。详见 [#5943 覆盖调查](../issue-5943/02-测试条件与ACT4覆盖调查.md#4-检查用例内容)。

<a id="4-提交分析材料并申请验收"></a>
<a id="第-4-步提交-bug-分析-pr"></a>
<a id="41-整理-010203-三份材料"></a>
<a id="42-提交-xiangshanlab-交付-pr"></a>
<a id="第-5-步申请验收并跟进评审"></a>
<a id="上游补测-issue-模板"></a>

---

[指南首页](../README.md) · [三份分析材料示例](../issue-5943/README.md#41-整理-010203-三份材料) · [任务交付与验收](../../task-participation.md#bug-分析任务-task--bug-task) · [ACT4 社区指南中的补测 Issue 模板](../../ACT4-user-guide/ACT4-社区参与指南/README.md#上游补测-issue-模板)
