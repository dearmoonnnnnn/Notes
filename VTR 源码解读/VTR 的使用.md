# 参考资料

### 论文资料

作者：Julien Lamoureux、Steven J. E. Wilton。

- [FPL 2006 原始论文：Activity Estimation for Field-Programmable Gate Arrays](https://www.sciweavers.org/publications/activity-estimation-field-programmable-gate-arrays?utm_source=chatgpt.com)
- [Julien Lamoureux 2007 年博士论文：Modeling and Reduction of Dynamic Power in Field-Programmable Gate Arrays](https://www.collectionscanada.ca/obj/s4/f2/dsk3/BVAU/TC-BVAU-414.pdf)

# 零、概念 & 问题

## 问题

##### 1. 一定需要活动文件和工艺文件吗？





# 一、VTR 功耗评估功能

## 1. VPR 功耗评估最简化命令：

```bash
./vpr <架构文件.xml> <电路网表.blif> --power --activity_file <活动文件.act> --tech_properties <工艺文件.xml>
```

- `--power`：功耗评估的总开关
- `--activity_file`：指定包含翻转信息的活动文件。如果你没有现成的 `.act` 文件，VTR



## 2. 整体的功耗流程

```txt
BLIF
 │
 ▼
ABC
 │
 ▼
ACE2
 │
 ▼
activity.act
 │
 ▼
VPR
 │
 ▼
Power Analysis
```

- 包含两个不同层次的分析：

  1. **逻辑活动分析**：计算电路中每个逻辑信号的静态概率和活动翻转率，由 ABC 和 ACE2 参与完成

  1. **FPGA 功耗分析**：VPR 根据 FPGA 架构、映射结果、布局布线结果以及活动信息，估计 FPGA 各部分的功耗



## 3. 活动率计算 | 传播模型

```bash
$VTR_ROOT/ace2/ace -b <abc.blif> -o <activities.act> -n <new.blif>
```

### 3.1 需要的输入

1. 逻辑电路文件（BLIF）
2. 输入端口的默认活动信息



