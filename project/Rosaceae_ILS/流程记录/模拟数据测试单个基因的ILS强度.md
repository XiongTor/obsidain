---
title: "模拟数据测试单个基因的ILS强度"
date: "2026-12-02"
authors: Tao Xiong
tags:
---
### 参考文献

[@To include or not to include_ The impact of gene filtering on species tree estimation methods_2018](references/@To%20include%20or%20not%20to%20include_%20The%20impact%20of%20gene%20filtering%20on%20species%20tree%20estimation%20methods_2018.md)

### 流程方法：

#### 1. 需要安装的软件与环境

本流程仿制 Molloy & Warnow (2018) 的多物种溯祖（MSC）模拟框架，在 **Linux** 环境下运行，需准备以下软件与包：

| 软件 / 包                                | 作用                                                                                | 安装方式                                                                                |
| :------------------------------------ | :-------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| **SimPhy (v1.0.2)**                   | 按 MSC 模型生成基准物种树及 20 档不同 ILS 强度的真实基因树（内置非严格分子钟速率异质性）                               | GitHub Release 下载预编译 Linux 64 位二进制包 `simphy_lnx64`，赋权后放入 `$CONDA_PREFIX/bin/simphy` |
| **IQ-TREE 3（含 AliSim）**               | ① `--alisim` 沿真实基因树正向模拟 DNA 序列（替代原文献 INDELible）；<br/>② 反向重建最大似然估计基因树（替代原文献 RAxML） | Conda (`bioconda`) 直接安装                                                             |
| **Python 3 (`numpy`, `dendropy`)**    | 生成对数等距 $N_e$ 梯度，并参照原文献计算 `AD` 与 `GTEE` 真值指标                                       | Conda (`conda-forge` / `bioconda`) 直接安装                                             |
| **R (`ape`, `MSCquartets`, `dplyr`)** | （后续检测阶段）对模拟基因树执行 `MSCquartets` 单基因 ILS 检测；可选装 `ggplot2`、`tidyr` 绘图                | `install.packages()` 或 Conda 安装                                                     |

```bash
# 1. 创建并激活 Conda 环境（安装 IQ-TREE 与 Python 依赖）
conda create -y -n ils_sim -c conda-forge -c bioconda python=3.10 iqtree numpy dendropy
conda activate ils_sim

# 2. 下载并配置 SimPhy，需要诸多依赖，参考
https://github.com/adamallo/SimPhy/wiki/Manual
# 需要注意的是，安装的时候最好直接安装到本地的conda环境中，即更改下面这一步的代码
./configure --prefix=$CONDA_PREFIX

# 3. 环境校验
simphy -h | head -n 5
iqtree2 --version | head -n 2   # 若为 IQ-TREE 3 则为 iqtree3
python3 -c "import numpy, dendropy; print('Python 依赖正常')"

# 开始运行，并建立对应文件夹
mkdir 01_species_tree  02_true_genetrees  03_sequences  04_est_genetrees  05_summary  06_ils_detection
```

> [!tip] SimPhy 兼容性提示
> 实在无法成功安装的，可以直接下载到本地再上传到服务器中。

---

#### 2. 主要流程

本实验设定一棵包含 **1 个外类群（`0`）+ 9 个内类群（`1`–`9`）= 共 10 个物种**的固定基准物种树，设置从高到低 **20 个档位的 ILS 强度**，每个档位模拟 **5 棵基因树**，共获得 **100 棵基因树**，并生成不同建树误差（GTEE）梯度的对照测试集：

```mermaid
flowchart LR
    A["Step 1: SimPhy<br/>生成 1 棵 10 物种基准树<br/>(1 外类群 + 9 内类群, 2M 代)"] --> B["Step 2: SimPhy (-S 固定物种树)<br/>20 档 Ne (2,000,000 → 30,000)<br/>× 5 棵 = 100 棵真实基因树"]
    B --> C1["真实基因树集<br/>(GTEE = 0% 理想基准)"]
    B --> D["Step 3: IQ-TREE --alisim<br/>模拟 1000 bp 全长序列<br/>+ 截断前 100 bp 短序列"]
    D --> E["Step 3: IQ-TREE ML 建树<br/>GTR+G -bb 1000 -o 0<br/>重建两套 100 棵估计基因树"]
    C1 --> F["Step 4: DendroPy 质检<br/>标定每棵树 AD_true 与 GTEE"]
    E --> F
```

1. **生成固定物种树**：无需任何真实参考数据，先用 `SimPhy` 按 Yule 模型生成 1 棵总树高为 `2,000,000` 世代的 10 物种基准树（`species_tree.tre`）。
2. **模拟 20 档真实基因树（GTEE = 0%）**：锁定同一棵 10 物种基准树（`-S`），将有效群体大小 $N_e$（`-sp`）从 `2,000,000`（Level 1，最高 ILS）对数均匀递减至 `30,000`（Level 20，最低 ILS），每档模拟 5 棵基因树，共 100 棵；同时沿用原文献非严格分子钟参数（`-hs / -hl / -hg`），由 `SimPhy` 直接输出替换单位枝长。
3. **模拟序列并重建估计基因树（引入 GTEE 对照）**：使用 `IQ-TREE --alisim` 在 `GTR+F+G4` 模型下沿 100 棵真实基因树模拟 **1,000 bp 全长比对**，并仿制原文献直接截取前 **100 bp 生成短序列比对**；再用 `IQ-TREE` 分别重建两套 100 棵估计基因树，由此得到 **GTEE = 0%（真实树）**、**常规 GTEE（1,000 bp）** 和 **高 GTEE（100 bp）** 三套共享相同 20 档 ILS 真值的测试集。
4. **真值标定与质检**：使用 `DendroPy` 计算每棵树及 20 个档位的标准化 Robinson–Foulds（RF）距离，标定真实 ILS 强度 **`AD`（真实基因树 vs 物种树）** 与建树误差 **`GTEE`（估计基因树 vs 真实基因树）**。

> [!note] 关于 GTEE 控制与 IH 扩展
> - 若只需测零建树误差下的纯 ILS 识别能力，直接使用 Step 2 产出的 **真实基因树**（天然满足 ==GTEE = 0%==）即可，可跳过 Step 3；若想在建树后把 GTEE 压低至接近 0%，可将 Step 3 中的序列长度调大至 `10,000–50,000 bp`。
> - `SimPhy` 原生不支持网状杂交（渐渗比例 $\gamma$）；若后续需按同一框架模拟不同水平 **IH**，可将上游替换为 **PhyloNet (`SimGTinNetwork`) + `ms`** 调控 $\gamma$，下游序列模拟、建树与质检步骤完全不变。

---

#### 3. 具体实现办法

本流程通过 5 个顺序脚本（及 1 个总控脚本 `run_all.sh`）完成，全部脚本均置于同一工作目录下，可直接运行 `bash run_all.sh 2` 一键制备数据集，再运行 `Rscript 05_test_ils_detection.R` 执行检测验证：

| 步骤 | 脚本文件 | 使用软件 / 包 | 核心方法与具体做法 |
| :--- | :--- | :--- | :--- |
| **Step 1** | `01_gen_species_tree.sh` | `SimPhy` | **Yule 物种树模拟**：设置 `-sl f:9 -so f:1 -st f:2000000 -sb f:0.0000001`，生成 1 棵含 1 个外类群（`0`）+ 9 个内类群（`1`–`9`）、总树高 200 万代的固定参考物种树。 |
| **Step 2** | `02_sim_100_genetrees.sh` | `SimPhy`、`Python (numpy)` | **多物种溯祖（MSC）基因树模拟**：用 `-S` 锁定 Step 1 物种树，将有效群体大小 $N_e$（`-sp`）从 `2,000,000` 对数等距递减至 `30,000` 分 20 档，每档模拟 5 棵树（共 100 棵），并叠加非严格分子钟速率异质性（`-hs / -hl / -hg`）；最后去除叶节点 `_0_0` 后缀并记录真值元信息表。 |
| **Step 3** | `03_iqtree_seq_and_trees.sh` | `IQ-TREE 3`（含 `AliSim`） | **序列模拟与最大似然建树**：① 用 `--alisim` 按 `GTR+F+G4` 模型沿 100 棵真实树生成 **1,000 bp 全长比对**；② 仿制原文献截取前 **100 bp** 作为高 GTEE 短序列对照；③ 用 `GTR+G -bb 1000 -o 0` 分别重建两套 100 棵估计基因树。 |
| **Step 4** | `04_check_truth.py` | `Python (DendroPy)` | **无根标准化 RF 距离质检**：分别计算每棵树与物种树的真实冲突度 `AD_true`（标定真实 ILS 强度），以及估计树与真实树的距离 `GTEE`（标定建树误差），汇总 100 棵树与 20 档均值真值表。 |
| **Step 5** | `05_test_ils_detection.R` | `R (ape, MSCquartets, dplyr)` | **单基因 ILS 检测与验证**：复刻原 `MSCquartets`（T3 + Star 检验）与单基因四元组冲突打分流程，在 **GTEE = 0%（真实树）**、**1,000 bp 估计树**、**100 bp 估计树**三套数据上同步计算 `all_diff / blue / yellow / red`，并与真实 20 档 ILS 梯度做 Spearman 相关性与趋势图对比。 |

##### 最终产出文件

- `01_species_tree/species_tree.tre`：10 物种参考物种树
- `02_true_genetrees/true_100_genetrees.tre`（及 `single_trees/*.tre`）：100 棵真实基因树（GTEE = 0% 基准）
- `03_sequences/full_1000bp/` 与 `trunc_100bp/`：100 份 1,000 bp 全长与 100 bp 截断模拟序列
- `04_est_genetrees/est_100_genetrees_1000bp.tre` 与 `est_100_genetrees_100bp.tre`：两套 100 棵估计基因树（常规与高 GTEE 对照）
- `05_summary/gene100_truth_table.csv`：每棵树的真实 `level`、`ils_rank`、`Ne`、`AD_true_pct` 与 `GTEE` 真值表（实测 20 档 `AD_true` 从 Level 1 均值 `77.1%` 平滑降至 Level 20 均值 `11.4%`，档位均值 Spearman $\rho = 0.943$）
- `06_ils_detection/all_datasets_df_num.csv` 与 `detection_validation_summary.csv`：三套数据的单基因打分明细与验证汇总表
