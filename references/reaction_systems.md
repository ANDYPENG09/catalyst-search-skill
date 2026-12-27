# 各反应体系检索要点（HER / OER / ORR / 全解水） | Search essentials by reaction system (HER / OER / ORR / Overall Water Splitting)

> 按反应、介质、材料与性能分别检索。只在测试口径一致时比较数值。下列是单项研究或历史目标，不作入选门槛。保留相反结果。
> Build queries by reaction, medium, material and observable. Compare only compatible protocols. The examples are individual studies or historical targets. Keep contrary evidence.
>
> 每个数字单独记录电极或整槽、温度、载量、面积或质量分母、参比电极、iR 校正及来源位置。恒流寿命、电位扫描和计算能垒分列。
> For each number track electrode or device, temperature, loading, area or mass basis, reference, iR treatment and locator. Separate holds, sweeps and computed barriers. Mark gaps explicitly.

---

## 一、HER（析氢反应，Hydrogen Evolution Reaction）

### 1. 体系细分（务必区分酸性 / 碱性，二者机理与催化剂差异大） | Subsystems (always distinguish acid/base; mechanisms and catalysts differ greatly)
- **酸性 HER / Acidic HER** — Pt 参照、质子放电、Volmer–Heyrovsky / Volmer–Tafel。Search Pt controls, proton discharge and competing pathways.
- **碱性 HER / Alkaline HER** — 比较水解离、H* 吸附和 OH* 脱附等假设 [1][2][3]。Test water activation, hydrogen binding and hydroxyl removal against alternatives. Avoid assigning a universal slow step.

### 2. 催化剂检索关键词 | Catalyst search keywords
- 贵金属 | Noble metals: `Pt/C`、`Ru`、`Ru single atom`、`Pt single atom`、`RuP2`
- 过渡金属/非贵金属 | Transition/non-noble metals: `Ni-Mo`、`MoS2`（对照 `1T-MoS2` 和 2H）、`Ni3S2`、`WS2`、`CoP / Ni2P`（磷化物）、`Mo2C`（碳化物）、`NiFe-LDH`、`Ni(OH)2`
  - Transition/non-noble: Ni-Mo, MoS2 (compare 1T and 2H), Ni3S2, WS2, CoP/Ni2P (phosphides), Mo2C (carbide), NiFe-LDH, Ni(OH)2
- 结构策略 | Structural strategies: `heterostructure / heterointerface`（异质结）、`MoS2/Ni3S4`、`Pt-Ni(OH)2`、`single-atom`、`defect engineering`、`sulfur vacancy`（硫空位活化基面）
  - heterostructure/heterointerface, MoS2/Ni3S4, Pt-Ni(OH)2, single-atom, defect engineering, sulfur vacancy (activates basal plane)

### 3. 条件化对照 | Protocol-specific comparisons
- [4] 摘要报告 CoS₂ 针阵列碳布电极在 1 M KOH 中，10 mA cm⁻² 对应 121 mV 过电位。该结果限于所报电极。
  - [4] Abstract, CoS₂ needle arrays on carbon cloth in 1 M KOH, 121 mV at 10 mA cm⁻². Check area basis, loading and iR before ranking.
- [5] 检索 Tafel 拟合区间、载量和传质条件。斜率本身不能唯一判定机理。水解离能垒需注明模型、表面及计算假设。
  - [5] Check fit interval, loading and transport. A slope alone cannot identify the pathway. Keep barrier estimates with their surface model and assumptions.

### 4. 机理/表征检索词 | Mechanism/characterization keywords
- `hydrogen adsorption free energy (ΔG_H*)`、`water dissociation barrier`、`Volmer/Heyrovsky/Tafel step`、`d-band center`
- 表征 | Characterization: `DFT`、`EIS (charge-transfer resistance)`、`Cdl / ECSA`、`operando Raman`

---

## 二、OER（析氧反应，Oxygen Evolution Reaction）

### 1. 体系细分 | Subsystems
- **酸性 OER / Acidic OER** — 比较 Ir、Ru 氧化物在指定酸液和 PEMWE 阳极中的活性、溶解和耐久证据 [6][7][8][9]。Compare Ir and Ru oxides for activity, dissolution and durability separately in acid and in PEMWE anodes.

- **碱性 OER**（AEM/碱性电解）：非贵金属可用，`NiFe-LDH`、尖晶石、钙钛矿为主力
  - **Alkaline OER** (AEM/alkaline electrolysis): non-noble metals usable; NiFe-LDH, spinel, perovskite are mainstream

### 2. 催化剂检索关键词 | Catalyst search keywords
- 酸性 | Acidic: `IrO2 / IrOx`、`RuO2 / RuOx`、`Ru@IrOx core-shell`、`Ru-based`、`Ir single atom`、`doped RuO2`（B/Ta/W 掺杂）
  - IrO2/IrOx, RuO2/RuOx, Ru@IrOx core-shell, Ru-based, Ir single atom, doped RuO2 (B/Ta/W doping)
- 碱性 | Alkaline: `NiFe-LDH`、`spinel (Co3O4, NiCo2O4)`、`perovskite (BSCF)`、`NiOOH / CoOOH`
- 结构/调控策略 | Structure/regulation: `grain boundary engineering`（晶界）、`lattice strain`（应变）、`long-range disorder`（长程无序）、`double doping`、`core-shell`、`heterojunction`

### 3. 分开记录各测试 | Separate endpoints
- [7] GB-RuO₂ 摘要报告 η₁₀ 为 187 mV，电极在 0.1 M HClO₄ 中运行超过 550 h。整槽在 2 A cm⁻² 下为 1.669 V，100 h 耐久对应 100 mA cm⁻²。
  - [7] GB-RuO₂ abstract reports η₁₀ of 187 mV and over 550 h in 0.1 M HClO₄. The PEM cell reached 1.669 V at 2 A cm⁻². Its 100 h test used 100 mA cm⁻². See [the matrix row](../examples/acidic-oer.md).
- [8] LD-B/RuO₂ 整槽在 1 A cm⁻² 下为 1.63 V，超过 300 h 对应 250 mA cm⁻²。不可按槽压跨电流直接排序。
  - [8] LD-B/RuO₂ abstract reports 1.63 V at 1 A cm⁻² and over 300 h at 250 mA cm⁻² in a PEM electrolyzer. Match currents before comparing voltages.
- [9] Ir 基材料需注明按 Ir 或总金属归一化及对应过电位。For Ir-based materials record whether mass activity uses Ir or total metal and at which overpotential.

### 4. 机理/表征检索词 | Mechanism/characterization keywords
- [6] `adsorbate evolution mechanism (AEM)` 与 `lattice oxygen mechanism (LOM)` 是待核实路径。区分 AEM 的机理含义与阴离子交换膜。
  - Search AEM and LOM as candidate pathways. Disambiguate AEM from anion exchange membrane. Check isotope controls and dissolution independently.

- `Ru dissolution / demetallation`（溶解失活）、`high-valent Ru/Ir species`、`overpotential @10 mA cm-2`
- 表征 | Characterization: `operando XAS`、`DEMS`（结合示踪对照）、`ICP 溶解量监测`
  - operando XAS, DEMS (check tracer controls), ICP dissolution monitoring

---

## 三、ORR（氧还原反应，Oxygen Reduction Reaction，燃料电池阴极） | ORR (fuel-cell cathode)
> 先区分 RDE 与燃料电池膜电极，核对 2e⁻ 与 4e⁻ 路径及选择性。Separate half-cell and fuel-cell tests. Check two- vs four-electron pathways and selectivity.

- 催化剂 | Catalysts: `Pt/C`、`L1₀-PtCo intermetallic`、`PtNi`、`high-entropy alloy`、`Fe-N-C single atom`、`M-N-C`
- [10] 美国 DOE 交通用电催化剂表中 **2020** 目标为 **0.44 A/mg PGM，900 mV（IR-free）**，脚注 e 指向 P.1。勿直接套用到 RDE、仅按 Pt 归一化的数据或水电解。
  - [10] Historical DOE transportation target for **2020**, **0.44 A/mg PGM at 900 mV IR-free**, footnote e, protocol P.1. Check PGM vs Pt mass and device conditions.
- 耐久指标须核对循环范围、波形、温度、次数、载量、前后测定方式。Match waveform, limits, temperature, cycles, loading and endpoints. PEM water electrolysis protocols do not qualify fuel-cell ORR.

- 关键词 | Keywords: `ordering degree`、`superlattice`、`mass activity`、`half-wave potential (E1/2)`、`accelerated durability test (ADT)`

---

## 四、全解水 / 双功能（Overall Water Splitting / Bifunctional）
- 检索词 | Keywords: `bifunctional HER/OER catalyst`、`overall water splitting`、`cell voltage @10 mA cm-2`、`self-supported electrode`（自支撑，如泡沫镍 NF）
  - bifunctional HER/OER catalyst, overall water splitting, cell voltage @10 mA cm⁻², self-supported electrode (e.g., Ni foam NF)
- 核对两电极、隔膜、面积、电解质、温压、气体产率和欧姆损失。区分可逆电压、热中性电压与实测槽压。
  - Record both electrodes, separator, area, medium, temperature, pressure, gas yield and ohmic treatment. Distinguish reversible and thermoneutral potentials from measured cell voltage under load.

- 关键词 | Keywords: `NiFe-based`、`heterostructure`、`3D self-supported`

---

## 五、检索式构造示例（组合上述词表） | Example queries (combine the keyword lists above)
- 酸性 OER 稳定性 | Acidic OER stability: `("acidic OER" OR "PEM water electrolysis") AND (RuO2 OR IrO2) AND (stability OR durability)`
- 活性另查 | Search activity separately: `"acidic OER" AND (RuO2 OR IrO2) AND overpotential`
- 碱性 HER 异质结 | Alkaline HER heterostructure: `("alkaline HER" OR "hydrogen evolution") AND heterostructure AND (MoS2 OR Ni-Mo) AND "water dissociation"`
- 分组建议 | Grouping tip: 反应体系（酸/碱）+ 催化剂体系 + 性能/机理，三组分别检索再合并，避免多重 AND 返回空。
  - Reaction system (acid/base) + catalyst system + performance/mechanism — search the three groups separately then merge, to avoid empty results from over-stacked ANDs.

---

## 核查入口 | Evidence locators

Use reviews and title-level leads for discovery. For values above, use the named abstract or target table. 综述和题名用于检索，数值回查指定摘要或原表。

- [1] [Alkaline HER review](https://doi.org/10.1039/C9TA03220G) · transition metals
- [2] [Pt-modified Ni₃S₂/MoS₂](https://doi.org/10.1039/D4NR03811H) · pH comparison
- [3] [1T-MoS₂/Ni₃S₄](https://doi.org/10.1039/D3CY00616F) · interface hypotheses
- [4] [CoS₂ electrode](https://doi.org/10.1039/D1NR03221F) · abstract, NAs@C
- [5] [Tafel analysis](https://doi.org/10.1021/acscentsci.3c01439) · abstract, loading and potential dependence
- [6] [RuO₂ review](https://doi.org/10.3390/molecules29020537) · acidic OER mechanisms
- [7] [GB-RuO₂](https://doi.org/10.1002/anie.202405798) · abstract, electrode and PEMWE tests
- [8] [LD-B/RuO₂](https://doi.org/10.1002/anie.202411603) · abstract, PEM electrolyzer
- [9] [Tm/Sb and Ir oxide](https://doi.org/10.1039/D4CY00550C) · acidic OER
- [10] [DOE fuel cell component targets](https://www.energy.gov/cmei/fuels/doe-technical-targets-polymer-electrolyte-membrane-fuel-cell-components) · Electrocatalysts for Transportation Applications, mass activity
