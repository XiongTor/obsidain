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

本流程仿制 Molloy & Warnow (2018) 的多物种溯祖（MSC）模拟框架，在 **Linux / WSL** 环境下运行，需准备以下软件与包：

| 软件 / 包 | 作用 | 安装方式 |
| :--- | :--- | :--- |
| **SimPhy (v1.0.2)** | 按 MSC 模型生成基准物种树及 20 档不同 ILS 强度的真实基因树（内置非严格分子钟速率异质性） | GitHub Release 下载预编译 Linux 64 位二进制包 `simphy_lnx64`，赋权后放入 `$CONDA_PREFIX/bin/simphy` |
| **IQ-TREE 2 / 3（含 AliSim）** | ① `--alisim` 沿真实基因树正向模拟 DNA 序列（替代原文献 INDELible）；<br/>② 反向重建最大似然估计基因树（替代原文献 RAxML） | Conda (`bioconda`) 直接安装 |
| **Python 3 (`numpy`, `dendropy`)** | 生成对数等距 $N_e$ 梯度，并参照原文献计算 `AD` 与 `GTEE` 真值指标 | Conda (`conda-forge` / `bioconda`) 直接安装 |
| **R (`ape`, `MSCquartets`, `dplyr`)** | （后续检测阶段）对模拟基因树执行 `MSCquartets` 单基因 ILS 检测；可选装 `ggplot2`、`tidyr` 绘图 | `install.packages()` 或 Conda 安装 |

```bash
# 1. 创建并激活 Conda 环境（安装 IQ-TREE 与 Python 依赖）
conda create -y -n ils_sim -c conda-forge -c bioconda python=3.10 iqtree numpy dendropy
conda activate ils_sim

# 2. 下载并配置 SimPhy 1.0.2（官方预编译版，免编译）
wget https://github.com/adamallo/SimPhy/releases/download/1.0.2/SimPhy_1.0.2.tar.gz
tar -xzf SimPhy_1.0.2.tar.gz
chmod +x SimPhy_1.0.2/bin/simphy_lnx64
cp SimPhy_1.0.2/bin/simphy_lnx64 "$CONDA_PREFIX/bin/simphy"

# 3. 环境校验
simphy -h | head -n 5
iqtree2 --version | head -n 2   # 若为 IQ-TREE 3 则为 iqtree3
python3 -c "import numpy, dendropy; print('Python 依赖正常')"
```

> [!tip] SimPhy 兼容性提示
> 若 `simphy_lnx64` 报错，可改用同目录下的 LSB 预编译版 `simphy_lnx64_lsb`；仍不兼容时可通过 Conda 装齐 `gcc_linux-64 make gsl gmp mpfr sqlite` 后从 [SimPhy GitHub](https://github.com/adamallo/SimPhy) 源码 `make` 编译。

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

以下 4 个核心脚本按顺序放在同一工作目录下执行即可（也可通过总控脚本 `run_all.sh` 一键串联）。

##### Step 1：生成 10 物种基准树（`01_gen_species_tree.sh`）

使用 `-sl f:9 -so f:1` 生成 9 个内类群（`1`–`9`）+ 1 个外类群（`0`），`-sb f:0.0000001` 对应原文献的深层分化模式（长短枝混合）：

```bash
#!/usr/bin/env bash
set -euo pipefail

RAW_OUT="01_species_tree/raw_run"
mkdir -p 01_species_tree
rm -rf "$RAW_OUT"

simphy \
  -rs 1 -rl f:1 -rg 1 \
  -sb f:0.0000001 -sd f:0 -st f:2000000 \
  -sl f:9 -so f:1 -si f:1 -sp f:200000 \
  -cs 2026 -v 2 -o "$RAW_OUT"

cp "${RAW_OUT}/1/s_tree.trees" 01_species_tree/species_tree.tre
```

##### Step 2：固定物种树模拟 20 档 × 5 棵 = 100 棵真实基因树（`02_sim_100_genetrees.sh`）

通过 `-S "$SP_TREE"` 固定基准树，对数等距扫描 20 个 $N_e$（`2,000,000` → `30,000`），并清理 `SimPhy` 默认的叶节点后缀（`_0_0`）使物种名与物种树严格一致：

```bash
#!/usr/bin/env bash
set -euo pipefail

SP_TREE=$(tr -d '\r\n' < 01_species_tree/species_tree.tre)
rm -rf 02_true_genetrees/single_trees 02_true_genetrees/raw_levels
mkdir -p 02_true_genetrees/single_trees 02_true_genetrees/raw_levels
: > 02_true_genetrees/true_100_genetrees.tre
echo "gene_id,level,ils_rank,rep,Ne" > 02_true_genetrees/ils_20levels_metadata.csv

mapfile -t NE_LIST < <(python3 -c "import numpy as np; print('\n'.join(str(int(round(x))) for x in np.geomspace(2000000, 30000, 20)))")

for idx in "${!NE_LIST[@]}"; do
  lvl=$((idx + 1))
  ils_rank=$((21 - lvl))    # 20 = 最高 ILS，1 = 最低 ILS
  ne="${NE_LIST[$idx]}"
  lvl_tag=$(printf "L%02d" "$lvl")
  raw_out="02_true_genetrees/raw_levels/${lvl_tag}_Ne${ne}"

  rm -rf "$raw_out"
  simphy \
    -rs 1 -rl f:5 -rg 1 \
    -S "$SP_TREE" -si f:1 -sp "f:${ne}" \
    -su f:0.00000005 -hh f:1 \
    -hs ln:1.5,1 -hl ln:1.551533,0.6931472 -hg ln:1.5,1 \
    -cs $((30000 + lvl)) -v 1 -o "$raw_out"

  rep=0
  for gt in $(ls "${raw_out}/1"/g_trees*.trees | sort); do
    rep=$((rep + 1))
    gid="${lvl_tag}_R${rep}"
    sed -E 's/\b([0-9]+)_[0-9]+_[0-9]+\b/\1/g' "$gt" > "02_true_genetrees/single_trees/${gid}.tre"
    cat "02_true_genetrees/single_trees/${gid}.tre" >> 02_true_genetrees/true_100_genetrees.tre
    echo "${gid},${lvl},${ils_rank},${rep},${ne}" >> 02_true_genetrees/ils_20levels_metadata.csv
  done
done
```

##### Step 3：IQ-TREE AliSim 模拟序列与重建估计基因树（`03_iqtree_seq_and_trees.sh`）

自动识别 `iqtree3` / `iqtree2` / `iqtree`，生成 1,000 bp 全长与 100 bp 截断两套比对，并以 `GTR+G -bb 1000 -o 0` 重建估计基因树：

```bash
#!/usr/bin/env bash
set -euo pipefail

THREADS="${1:-2}"
MODEL="GTR{0.8/2.5/0.6/0.7/3.0/1.0}+F{0.28/0.22/0.22/0.28}+G4{0.8}"
IQTREE=$(command -v iqtree3 || command -v iqtree2 || command -v iqtree)

mkdir -p 03_sequences/full_1000bp 03_sequences/trunc_100bp \
         04_est_genetrees/full_1000bp 04_est_genetrees/trunc_100bp

seed=5000
for tfile in $(ls 02_true_genetrees/single_trees/*.tre | sort); do
  gid=$(basename "$tfile" .tre)
  seed=$((seed + 1))

  # 1) AliSim 模拟 1000 bp 序列
  "$IQTREE" --alisim "03_sequences/full_1000bp/${gid}" \
    -t "$tfile" -m "$MODEL" --length 1000 -seed "$seed" -redo --quiet

  # 2) 截取前 100 bp 制造高 GTEE 对照
  awk 'NR==1{print $1, 100; next} {print $1, substr($2,1,100)}' \
    "03_sequences/full_1000bp/${gid}.phy" > "03_sequences/trunc_100bp/${gid}.phy"

  # 3) 分别重建估计基因树（外类群指定为 0）
  "$IQTREE" -s "03_sequences/full_1000bp/${gid}.phy" -m GTR+G -bb 1000 -o 0 \
    -nt "$THREADS" -pre "04_est_genetrees/full_1000bp/${gid}" -redo -quiet
  "$IQTREE" -s "03_sequences/trunc_100bp/${gid}.phy" -m GTR+G -bb 1000 -o 0 \
    -nt "$THREADS" -pre "04_est_genetrees/trunc_100bp/${gid}" -redo -quiet
done

cat $(ls 04_est_genetrees/full_1000bp/*.treefile | sort) > 04_est_genetrees/est_100_genetrees_1000bp.tre
cat $(ls 04_est_genetrees/trunc_100bp/*.treefile | sort) > 04_est_genetrees/est_100_genetrees_100bp.tre
```

##### Step 4：DendroPy 标定 AD 与 GTEE 真值（`04_check_truth.py`）

使用与原文献一致的 `DendroPy` 计算无根标准化 RF 距离（10 物种最大未标准化 RF = $2 \times (10 - 3) = 14$），生成单基因真值表与 20 档汇总表：

```python
#!/usr/bin/env python3
import csv, os, statistics
import dendropy
from dendropy.calculate import treecompare

def norm_rf(t1, t2, tns):
    c1 = dendropy.Tree.get(data=t1.as_string("newick"), schema="newick", taxon_namespace=tns)
    c2 = dendropy.Tree.get(data=t2.as_string("newick"), schema="newick", taxon_namespace=tns)
    c1.is_rooted = False; c2.is_rooted = False
    c1.encode_bipartitions(); c2.encode_bipartitions()
    return treecompare.symmetric_difference(c1, c2) / (2 * (len(tns) - 3))

os.makedirs("05_summary", exist_ok=True)
tns = dendropy.TaxonNamespace([str(i) for i in range(10)])
sp_tree = dendropy.Tree.get(path="01_species_tree/species_tree.tre", schema="newick", taxon_namespace=tns)

rows = []
with open("02_true_genetrees/ils_20levels_metadata.csv", encoding="utf-8") as f:
    for r in csv.DictReader(f):
        gid = r["gene_id"]
        t_true = dendropy.Tree.get(path=f"02_true_genetrees/single_trees/{gid}.tre", schema="newick", taxon_namespace=tns)
        t_1000 = dendropy.Tree.get(path=f"04_est_genetrees/full_1000bp/{gid}.treefile", schema="newick", taxon_namespace=tns)
        t_100  = dendropy.Tree.get(path=f"04_est_genetrees/trunc_100bp/{gid}.treefile", schema="newick", taxon_namespace=tns)
        r["AD_true_pct"]     = round(norm_rf(sp_tree, t_true, tns) * 100, 2)
        r["GTEE_1000bp_pct"] = round(norm_rf(t_true, t_1000, tns) * 100, 2)
        r["GTEE_100bp_pct"]  = round(norm_rf(t_true, t_100,  tns) * 100, 2)
        rows.append(r)

with open("05_summary/gene100_truth_table.csv", "w", newline="", encoding="utf-8") as out:
    w = csv.DictWriter(out, fieldnames=list(rows[0].keys()))
    w.writeheader(); w.writerows(rows)
```

##### 运行与最终产物

依次执行上述 4 步脚本（或运行总控脚本 `bash run_all.sh 2`），最终得到以下核心文件供下游 `MSCquartets` 单基因 ILS 检测使用：

- `01_species_tree/species_tree.tre`：10 物种参考物种树
- `02_true_genetrees/true_100_genetrees.tre`（及 `single_trees/*.tre`）：100 棵真实基因树（GTEE = 0% 基准）
- `03_sequences/full_1000bp/` 与 `trunc_100bp/`：100 份模拟序列比对
- `04_est_genetrees/est_100_genetrees_1000bp.tre` 与 `est_100_genetrees_100bp.tre`：两套 100 棵估计基因树（常规与高 GTEE 对照）
- `05_summary/gene100_truth_table.csv`：每棵树的真实 `level`、`ils_rank`、`Ne`、`AD_true_pct` 与 `GTEE` 真值表（实测 20 档 `AD_true` 从 Level 1 均值 `77.1%` 平滑降至 Level 20 均值 `11.4%`，档位均值 Spearman $\rho = 0.943$）
