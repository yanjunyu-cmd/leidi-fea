---
name: leidi-fea
description: |
  有限元分析技能。结构静力/模态/热分析。
  使用 Python numpy/scipy 计算，导出 Nastran .dat 格式供 UG NX Simcenter 打开。
allowed-tools:
  - Bash
  - Read
  - Write
metadata:
  trigger: |
    有限元, FEA, FEM, 应力分析, 模态分析, 静力分析, 热分析,
    壳体强度, 变形分析, 网格划分, 有限元分析
  author: 蕾蒂 (yanjunyu-cmd)
  repository: https://github.com/yanjunyu-cmd/leidi-fea
  license: MIT
---

# Leidi FEA — 有限元分析技能

结构有限元分析，生成 UG NX Simcenter 可打开的 Nastran .dat 文件。

## 能力范围

### 分析类型
| 类型 | SOL | 说明 |
|------|-----|------|
| 线性静力 | SOL 101 | 位移/应力/应变 |
| 模态分析 | SOL 103 | 固有频率/振型 |
| 屈曲分析 | SOL 105 | 临界载荷 |
| 热传导 | SOL 153 | 温度场分布 |

### 支持单元
- CQUAD4 (四边形壳单元) — 壳体结构
- CTRIA3 (三角形壳单元)
- CHEXA8 (六面体) — 实体
- CTETRA4 (四面体) — 实体
- RBE2/RBE3 (刚性单元) — 连接/载荷传递

## 工作流程

### 1. 问题定义
- 确认分析类型（静力/模态/热）
- 获取材料参数（E, μ, ρ, σs, σb）
- 确定载荷和边界条件

### 2. 手工/简化计算
先用工程力学公式手工估算：
- 壳体应力: σ = F/A ± M·y/I
- 固有频率: f = (1/2π)·√(k/m)
- 安全系数: n = σs/σmax

### 3. 网格划分
用 Python 生成节点和单元：
```python
import numpy as np
# 生成壳单元网格
nodes = []
elements = []
# 输出为 .dat 格式
```

### 4. 导出 Nastran .dat
生成的文件包含：
- 节点坐标 (GRID)
- 单元连接 (CQUAD4/CTRIA3/CHEXA8)
- 材料属性 (MAT1)
- 单元属性 (PSHELL/PSOLID)
- 载荷和边界条件 (FORCE/SPC)
- 求解控制 (SOL 101)

### 5. 在 NX 中打开
```
NX → 高级仿真 → 导入 Nastran 文件 → 选择 .dat
```

## 执行

```bash
# 安装依赖
uvx python -m pip install numpy scipy

# 运行分析脚本
uvx python E:/ClaudeSkills/leidi-fea/scripts/fea_solver.py
```

## 材料库（减速器常用）

| 材料 | E (GPa) | μ | ρ (kg/m³) | σs (MPa) | σb (MPa) |
|------|---------|---|-----------|----------|----------|
| HT250 | 120 | 0.27 | 7200 | - | 250 |
| QT450-10 | 169 | 0.28 | 7100 | 310 | 450 |
| 45钢 | 206 | 0.30 | 7850 | 355 | 600 |
| 40Cr | 206 | 0.30 | 7850 | 785 | 980 |
| ZL101 | 70 | 0.33 | 2680 | 130 | 180 |

## 输出位置

计算结果保存到 `E:\leidi的记忆\fea_analysis\`
