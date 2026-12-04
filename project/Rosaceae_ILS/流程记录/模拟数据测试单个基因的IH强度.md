---
title: "模拟数据测试单个基因的IH强度"
date: "2026-12-04"
authors: Tao Xiong
tags:
---
### 参考文献与关联流程

- 关联流程：[[模拟数据测试单个基因的ILS强度]]
- 下游序列模拟与 GTEE 对照框架：[@To include or not to include_ The impact of gene filtering on species tree estimation methods_2018](references/@To%20include%20or%20not%20to%20include_%20The%20impact%20of%20gene%20filtering%20on%20species%20tree%20estimation%20methods_2018.md)（Molloy & Warnow, 2018, *Syst. Biol.*）
- 多物种网络溯祖（MSNC）基因树模拟：Fogg, Allman & Ané (2023, *Syst. Biol.*, 72(5): 1171–1179, `PhyloCoalSimulations.jl`)；Solís-Lemus & Ané (2016, *PLoS Genet.*, `PhyloNetworks.jl`)
- 四元组单纯形渐渗检测：Rhodes et al. (2021, *Syst. Biol.*, `MSCquartets`)

### 流程方法：

#### 1. 需要安装的软件与环境

本流程**直接复用**此前 ILS 模拟环境（`SimPhy`、`IQ-TREE 3`、`Python 3 + DendroPy`、`R + ape / MSCquartets / dplyr / ggplot2 / tidyr`）以及此前推断物种网络已配置好的 **Julia (`PhyloNetworks.jl`)** 环境，**无需安装 Java 版 `PhyloNet` 或编译 Hudson's `ms`**，仅需在已有 Julia 环境中增装 **1 个官方配套模拟包**：

| 软件 / 包                                         | 作用                                                                                          | 安装方式                                                    |
| :--------------------------------------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------ |
| **`PhyloCoalSimulations.jl`** *(新增)*           | `PhyloNetworks` 同团队（联合 `MSCquartets` 作者 Allman）开发的官方 MSNC 模拟器，直接沿 `.net` 物种网状树模拟带精确溯祖枝长的基因树 | 已有 Julia 环境中一行 `Pkg.add("PhyloCoalSimulations")` 即可完成安装 |
| **`Julia + PhyloNetworks.jl`** *(复用原有)*        | 读取与写出 Extended Newick 物种网状树与基因树（兼容 v0.16 与 v1.0+；配套 `PhyloPlots.jl` 可视化）                    | 直接复用此前 SNaQ 分析的 Julia 环境                                |
| **SimPhy / IQ-TREE 3 / Python 3 / R** *(复用原有)* | 完成基准物种树生成、AliSim 序列模拟（1,000 bp & 截断 100 bp）、ML 建树、DendroPy 真值标定与 `MSCquartets` 验证           | 直接激活原 `ils_sim` Conda 环境即可                              |

```bash
# 1. 在已有 Julia 环境中安装 PhyloCoalSimulations（唯一新增包）
julia -e 'using Pkg; Pkg.add("PhyloCoalSimulations")'

# 2. 用 1 个参考网状树快速校验环境（仅试跑 3 棵树）
julia script/02b_sim_genetrees_julia.jl simular_ref/K1_H1_Ne200000.net 3 /tmp/test_ih 0.02
cat /tmp/test_ih/genetrees_sub.tre

# 3. 建立运行目录
mkdir -p 01_species_tree 02_true_genetrees 03_sequences 04_est_genetrees 05_summary 06_ih_detection
```

> [!tip] 免重复生成提示
> Step 1 基准物种树与 Step 2a 全部 **48 个参考物种网状树（`simular_ref/*.net`，标准 `#H1~#H4` 格式）** 及可视化校验图已在本地预先生成完毕，可直接连同 `script/` 上传至 Linux 服务器，跳过 Step 1–2a，直接从 Step 2b 开始用 Julia 模拟基因树。

---

#### 2. 主要流程（方案 B：恒定 $\gamma$ + 均衡 5 档渐渗边数）

本实验复用同一棵 **10 物种固定基准树**（外类群 `0` + 内类群 `1`–`9`，内类群总树高 `2,000,000` 世代），在树上预设 **4 条供体/受体完全互不重叠、反向次拓扑零抵消（`0/210`）、时间错开的定向渐渗边**（合计覆盖 `127/210 = 60.5%` 四元组，保留 `83/210 = 39.5%` 纯 ILS 四元组）：

- `#H1`：供体 `7 →` 受体 `3`（`t = 90,000` 代，影响 `7/210` 四元组）
- `#H2`：供体 `5 →` 受体 `4`（`t = 600,000` 代，影响 `39/210` 四元组）
- `#H3`：供体 `8 →` 受体 `6`（`t = 120,000` 代，影响 `50/210` 四元组）
- `#H4`：供体 `9 →` 受体 `2`（`t = 500,000` 代，影响 `50/210` 四元组）

采用 **方案 B（恒定每边渐渗继承概率 $\gamma = 0.45$、垂直主干 $1-\gamma = 0.55$）**，按活跃渐渗边数划分 **5 个档位（`K = 0, 1, 2, 3, 4`）**，每档模拟 **200 棵树（共 `1,000` 棵基因树）**，每档内在全部 $C_4^K$ 种渐渗边组合间均衡分配（共 **16 种网状拓扑**），并在每个子网内均匀交叉 **3 档背景 ILS（`Ne = 50k / 200k / 800k`）**，共生成 **`16 × 3 = 48` 个严格超度量参考物种网状树**。在该设计下，4 条渐渗边在 1,000 棵基因树中各自**精确活跃 `500/1,000`（50.00%）**，全数据集边际渐渗率严格相等（$\bar{\gamma} = 0.50 \times 0.45 = 0.225 < 0.50$，保证物种树始终为绝对主拓扑 $T_1$）。

```mermaid
flowchart LR
    A["Step 1: SimPhy<br/>复用 10 物种基准树<br/>(1 外类群 + 9 内类群, 2M 代)"] --> B["Step 2a: 构建参考网状树<br/>16 种均衡子网 (K=0..4, γ=0.45)<br/>× 3 档 Ne = 48 个 .net 文件"]
    B --> C["Step 2b: Julia PhyloCoalSimulations<br/>外部循环逐网状树模拟 MSNC 基因树<br/>5 档 × 200 棵 = 1,000 棵 (CU → 替换单位)"]
    C --> D1["真实基因树集<br/>(GTEE = 0% 理想基准)"]
    C --> D2["Step 3: IQ-TREE --alisim + ML 建树<br/>1000 bp 全长 & 截断 100 bp<br/>重建两套 1,000 棵估计基因树"]
    D1 --> E["Step 4: DendroPy 质检<br/>标定 AD_true, IH_true_net,<br/>ILS_true_pure 与 GTEE"]
    D2 --> E
    E --> F["Step 5: MSCquartets 验证<br/>对比 raw red / red_IH / red_net / blue<br/>评估 IH 分辨力与 ILS-IH 解耦"]
```

1. **生成基准物种树（Step 1）**：与 ILS 模拟保持完全一致，复用 `species_tree.tre`（外类群 `0`，根高 `4,000,000` 代）。
2. **构建 48 个参考物种网状树（Step 2a）**：将世代枝长除以 $2 N_e$ 换算为溯祖单位（CU），临时将叶节点映射为 `S0..S9`，按 `K = 0..4` 全部 16 种均衡子网组合插入 `#H1~#H4`（`γ = 0.45` / `1−γ = 0.55`），导出 `.net` 文件、分配清单与四元组先验真值表。
3. **基于网状树模拟真实基因树（Step 2b）**：以外部循环逐个将 `simular_ref/*.net` 传给极简 Julia 脚本 `02b_sim_genetrees_julia.jl`，调用 `PhyloCoalSimulations.simulatecoalescent(net, n_trees, 1)` 按 MSNC 过程生成带精确溯祖枝长的二叉树形真实基因树（`GTEE = 0%`），还原物种名 `0..9` 并按 `bl_scale = 2 × Ne × μ`（`μ = 5e-8`）转为替换单位。
4. **序列模拟与 ML 重建（Step 3）**：完全沿用原 `IQ-TREE --alisim`（`GTR+F+G4`）与 `IQ-TREE` 建树流程，生成 `1,000 bp` 全长与 `100 bp` 截断两套 1,000 棵估计基因树，并支持多任务并行提速。
5. **真值标定与 `MSCquartets` 检测验证（Step 4–5）**：由 `DendroPy` 基于网络先验四元组表精确计算每棵真实树的净渐渗四元组比例 `IH_true_net_qfrac`、纯 ILS 冲突率 `ILS_true_pure_qfrac` 及 `GTEE`；最终在 `MSCquartets`（T3 + Star）中对比 `raw red`、`red_IH`、`red_net` 与 `blue` 的单基因分辨精度、ROC-AUC 和跨 `Ne` 抗假阳性能力。

> [!note] 为什么采用 `N = 1,000` 棵树 + 交叉 3 档 `Ne` + `red_net` 净差值指标？
> - **样本量功效**：本地预演表明，`N = 100`（20/档）仅适合试通环境（相邻档位显著数 `0/4`）；扩大至 **`N = 1,000`（200/档，与 `ILS/scheme3` 镜像）** 后，红池准确捕获 `95/127` 真渐渗四元组、方向准确率 `100%`，且 `K = 0..4` 全部 **4/4 组相邻档位 Wilcoxon 检验均显著**（$p_{\max} = 0.018$）。
> - **ILS–IH 正交解耦（核心方法学价值）**：交叉 `Ne = 50k / 200k / 800k` 后可同步验证一个关键陷阱——当背景 ILS 存在差异时，==原始 `red` 会把 `22.0%` 的纯高 ILS 零渐渗基因错判进 Top 20%==（且与 `Ne` 呈强假正相关 $\rho = +0.466$）；而改用净不对称盈余公式 ==$\text{red\_net} = [N(T_{\text{IH}}) - N(T_{\text{minor2}})] / N_{\text{all}}$==（配合 `red_IH`）后，纯高 ILS 组均值锚定在 `0.0044`（Top 20% 误报率降至 `4.3%`），与单基因真实净渐渗相关性高达 $\rho = 0.894$（中重度渐渗 `ROC-AUC = 0.91–0.96`）。

---

#### 3. 具体实现办法

本流程将原 Step 2 拆分为 `02a`（生成参考网状树）与 `02b`（极简 Julia 单网状树模拟器）两个独立脚本，全部脚本位于 `simular_test/IH/script/` 下，按顺序衔接执行：

| 步骤 | 脚本文件 | 使用软件 / 包 | 核心方法与具体做法 |
| :--- | :--- | :--- | :--- |
| **Step 1** | `01_gen_species_tree.sh` | `SimPhy` | **Yule 物种树模拟（0 改动）**：生成与 ILS 模拟完全相同的 10 物种基准树（外类群 `0` + 内类群 `1`–`9`，总树高 200 万代）。 |
| **Step 2a** | `02a_build_species_networks.py` | `Python 3`（标准库） | **参考网状树构建**：按方案 B（恒定 $\gamma = 0.45$、均衡 16 子网 × 3 档 `Ne`）生成 48 个严格超度量 Extended Newick 网状树（`.net`，标准 `#H1~#H4` 格式），并输出分配清单与 210 个四元组的先验网络真值表（最大超度量误差 `1.00e-08 CU`）。 |
| **Step 2b** | `02b_sim_genetrees_julia.jl` | `Julia (PhyloNetworks, PhyloCoalSimulations)` | **单网状树 MSNC 模拟（极简封装）**：接收单个 `.net` 文件、树数与缩放系数，直接调用 `simulatecoalescent(net, n_trees, 1)` 模拟基因树，还原物种名 `0..9` 并输出 CU 版与替换单位版基因树；通过外部 `while` 循环遍历 `network_manifest.csv` 批量产出 1,000 棵树并生成元数据表。 |
| **Step 3** | `03_iqtree_seq_and_trees.sh` | `IQ-TREE 3`（含 `AliSim`） | **序列模拟与最大似然建树**：沿全部 1,000 棵真实树模拟 `1,000 bp` 全长与 `100 bp` 截断序列，并用 `GTR+G -bb 1000 -o 0` 重建两套估计基因树（支持 `[parallel_jobs]` 多任务并行加速）。 |
| **Step 4** | `04_check_truth.py` | `Python (DendroPy)` | **无根四元组与 RF 真值质检**：结合先验四元组真值表，计算每基因的 `AD_true_pct`、`IH_true_hit_qfrac`、`IH_true_minor2_qfrac`、`IH_true_net_qfrac`、`ILS_true_pure_qfrac` 及两套 `GTEE`，汇总单基因表与 5 档均值表。 |
| **Step 5** | `05_test_ih_detection.R` | `R (ape, MSCquartets, dplyr, ggplot2, tidyr)` | **单基因 IH 检测与解耦验证**：在 `GTEE = 0%`、`1,000 bp`、`100 bp` 三套数据上计算 `all_diff / blue / yellow / red / red_IH / red_minor2 / red_net`，输出 Spearman 相关性、相邻档位 Wilcoxon 检验、ROC-AUC、纯 ILS 假阳性表及 5 档箱线图与解耦折线图。 |
| **辅助绘图** | `plot_schemeB_reference_networks.py`<br>`plot_all_48_reference_networks.py`<br>`plot_networks_julia.jl` | `Python (matplotlib)` / `Julia (PhyloPlots)` | **参考网状树可视化**：绘制总设计图、16 种渐渗边组合 `4×4` 网格图、48 个 `.net` 全套 3 页矢量图册及 `6×8` 全景图（另附仿 `plot_result_julia.R` 的 Julia `PhyloPlots` 单树绘图脚本）。 |

##### 最终产出文件

- `01_species_tree/species_tree.tre`：10 物种基准骨架树
- `simular_ref/*.net`、`network_manifest.csv`、`network_affected_quartets.csv`：48 个参考物种网状树（原生兼容 `PhyloNetworks` `#H1~#H4` 格式）、模拟分配清单及先验四元组真值表
- `simular_ref/IH_schemeB_reference_networks_overview.{pdf,png}`、`IH_16_reticulation_networks_grid.{pdf,png}`、`IH_all_48_networks_catalog.pdf`、`IH_all_48_networks_6x8_grid.{pdf,png}`：渐渗边、渗入比例及全部 48 个参考网状树的可视化汇总图
- `02_true_genetrees/single_trees/K0_R001.tre .. K4_R200.tre` 与 `ih_schemeB_metadata.csv`：1,000 棵真实基因树（GTEE = 0% 基准）与单基因元信息表
- `03_sequences/full_1000bp/` 与 `trunc_100bp/`：1,000 份 1,000 bp 全长与 100 bp 截断模拟序列
- `04_est_genetrees/est_ih_genetrees_1000bp.tre` 与 `est_ih_genetrees_100bp.tre`：两套 1,000 棵估计基因树（常规与高 GTEE 对照）
- `05_summary/gene_ih_truth_table.csv` 与 `tier5_ih_summary.csv`：每基因及 5 档 `K = 0..4` 的 `AD_true`、`IH_true_net_qfrac`、`ILS_true_pure_qfrac` 与 `GTEE` 真值表
- `06_ih_detection/all_datasets_ih_df_num.csv`、`ih_detection_validation_summary.csv` 及 `ih_schemeB_boxplots` / `ih_schemeB_vs_ils_decoupling` 验证图：三套数据的单基因 IH 打分明细、统计验证与 ILS–IH 解耦汇总
