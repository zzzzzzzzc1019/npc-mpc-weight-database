# 三电平 NPC 预测控制权重文献库

**[打开在线交互页面](https://zzzzzzzzc1019.github.io/npc-mpc-weight-database/)** · [获取单文件离线版](https://github.com/zzzzzzzzc1019/npc-mpc-weight-database/raw/refs/heads/main/index.html)

**NPC MPC Weight Database** · zhang, chen · v0.1

An interactive literature index for three-level neutral-point-clamped predictive control. Compare reported weights, change four performance limits, and re-rank published simulation results. All calculations run locally in the browser. The interface is in Chinese.

## 如何使用

打开页面即可试算。也可以下载 `index.html` 后用浏览器打开，无需安装 MATLAB、Python 或数据库软件。

1. **从同一工况开始。** 按默认门槛筛选 192 组候选，以平均电流绝对偏差最小为目标。
2. **改变设计要求。** 选择「试算 8 V、1500 Hz」，观察合格数量和表内最优点如何变化。
3. **固定候选集合。** 在「共同 27 组」中切换首工况与三工况最坏值。其他 165 组缺少对照数据，不能由此判断其跨工况表现。
4. **查看证据。** 展开文献条目，分别查看搜索方法、原文位置、实际指标和适用限制。

## 默认结果复核

默认上限为平均电流绝对偏差 25 A、电流 THD 20%、平均绝对电容压差 12 V 和平均开关频率 2000 Hz。通过四项门槛后按电流偏差最小选点，保留并列。联合比较对每项指标分别取三个工况中的最大值。

| 比较范围 | 合格数 | 表内最优 (λDC, λSW) | 目标值 |
|---|---:|---:|---:|
| 100 kW、0 kvar 全表 | 121 / 192 | (1, 2) | 16.16 A |
| 100 kW、0 kvar 共同候选 | 14 / 27 | (0.5, 1.5) | 16.32 A |
| 三工况共同候选 | 6 / 27 | (2, 0) | 19.5282 A |

18 份资料包括 9 份本次核读的原文和 9 份早期索引。其中 1 份三电平资料的箝位拓扑待核。上表只使用 M17 的公开数值。三处原表差异可在页面「跨工况比较」中核对。

结论限于给定的离散候选和表列精度。这里的平均压差、平均频率与峰值压差、滑窗开通预算有不同的物理含义。页面没有执行新的电路仿真，也没有证明连续参数域的全局最优性。

## 来源和引用

Osmell Machado Llerena (2017). [Estrategias de optimización del control predictivo de un convertidor multinivel-NPC y su implementación en FPGA](https://hdl.handle.net/10017/38022). Universidad de Alcalá, §3.3.2, Tables 14–21. [University record](https://ebuah.uah.es/xmlui/handle/10017/38022) · [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

本工具用于非商业学术交流，保留上述论文的表列数值。浏览器中的门槛调整、冲突处理、排序和跨工况比较是本项目的独立分析。请分别引用原始仿真出处与本工具版本。各文献的权利与许可仍归原来源，本仓库未对第三方材料另行授权。

引用本工具时可写作 *zhang, chen. NPC MPC Weight Database, v0.1*. 请附使用的 [Git 提交](https://github.com/zzzzzzzzc1019/npc-mpc-weight-database/commits/main/)、工况、门槛和排序目标。
