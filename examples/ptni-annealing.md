# Pt and PtNi nanowires after annealing

[Six experimental summaries](ptni-annealing.csv) · [中文说明](#中文说明)

**Does a higher ORR specific activity mean that more Pt surface is accessible?** Compare the two PtNi/C conditions at 150 and 350 °C after 24 h. The reported specific activity rises from 1,123 to 1,606 µA/cm² Pt while ECSA falls from 11.1 to 4.2 m²/g Pt. These metrics use different denominators. Compare mass activity and cell performance separately before choosing a thermal treatment.

## What the paper reports

Peter Mardle and Shangfeng Du, [Annealing Behaviour of Pt and PtNi Nanowires for Proton Exchange Membrane Fuel Cells](https://doi.org/10.3390/ma11081473), *Materials* 11 (2018), 1473. [Open article](https://www.mdpi.com/1996-1944/11/8/1473). © 2018 the authors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This CSV adaptation retains that licence. We transcribed selected numbers from the results text, abbreviated the material names, added column names and condition IDs, and omitted untreated and 72 h cases. No images or digitized curves.

Each `reported_experiment` row represents a material and treatment **within this paper**. The authors describe a common parent Pt nanowire batch in §3.1 (discussion of Fig. 1). We assigned `condition_id` to track each treatment. Counting these six rows as independent syntheses would overstate the sample size. Empty fields mean no matching numerical summary in the cited passages.

| CSV fields | Source and measurement basis |
| --- | --- |
| `material`, `anneal_C`, `hold_h` | §2.2–2.4. Pt nanowires on Vulcan XC-72R, with or without Ni impregnation (nominal Pt:Ni 3:1 atomic). Tube furnace, 4% H₂/Ar at 50 mL/min, heating and cooling at 2 °C/min. |
| `tem_diameter_nm` | §2.5 and §3.1, discussion of Fig. 1c–f. Wire diameter in nm by TEM at 200 kV. The 250 °C PtNi sample showed extensive sintering. |
| `xrd_lattice_A` | §2.5 and §3.1, discussion of Fig. 2. Reported PtNi lattice parameter in Å. Cu Kα, λ = 0.15406 nm, 2θ = 20–90°, step 0.02°, 0.47 s per step. The unheated Pt value cannot fill the annealed Pt rows. |
| `ecsa_m2_g_Pt` | §2.6 and §3.2, text for Fig. 4b. Hydrogen desorption on the last of three 20 mV/s staircase CVs after cleaning, N₂, 0.05–1.2 V vs RHE. The authors flag possible underestimation. |
| `orr_sa_uA_cm2_Pt` | §2.6 and §3.2, text for Fig. 4c and discussion of Fig. S5. ORR specific activity per electrochemically active Pt area, µA/cm² Pt. O₂, 20 mV/s, background and resistance correction, Koutecký–Levich analysis at 400, 800, 1200, 1600 and 2000 rpm. §3.2 discusses the current at 0.9 V vs RHE. |

The electrode tests used 25 µg total catalyst on 0.196 cm² glassy carbon in 0.1 M HClO₄ at 25 °C. The assumed Pt mass fractions were 60% for Pt and 56.6% for PtNi. To compare **units** with the analyzer’s mA/cm² Pt divide µA/cm² Pt by 1,000. These summaries lack the raw CV/LSV points and analyzer QC. The 25 µg figure is derived from the reported 5 µL aliquot and 5 mg/mL ink concentration. The treatment descriptions are historical context only.

## From evidence to a test

- **Hypothesis.** Coarsening may reduce accessible area. Changes in surface composition can also change hydrogen adsorption. A lattice parameter alone cannot distinguish these effects.
- **Proposed control.** Use the [design template](https://github.com/ANDYPENG09/catalyst-design-skill/blob/main/templates/design_proposal.md) to pair Pt and PtNi from each new parent batch at the same temperature and hold time. Record actual Pt loading and check TEM and surface composition alongside ECSA. Hold out whole parent batches in a future validation.
- **Reproduce the existing split.** Save the CSV and follow the [planner replay](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/ptni_annealing/README.md). Only material and annealing temperature are inputs. TEM, XRD and specific activity become available after preparation and stay out of the model.

## 中文说明

[这六行数据](ptni-annealing.csv)来自同一篇开放论文。PtNi/C 在 150 和 350 °C 退火 24 小时后，氧还原比活性分别为 1,123 和 1,606 µA/cm² Pt，电化学活性面积分别为 11.1 和 4.2 m²/g Pt。两者归一化的基准不同。选工艺还要分别核对质量活性和整槽表现。

`condition_id` 是按材料、温度和时间编制的文献条件编号。原文说明共用了母批次，不能将六行当成六个独立批次。上表列出原文图号、测试条件和单位。空白保留缺项，未处理样的晶格参数不能填给退火样。

下一步可在新的独立母批次内配对制备 Pt 和 PtNi，对照实际铂载量、TEM 形貌和表面组成，检验团聚能否解释面积变化。回放只用材料和退火温度预测 ECSA，表征和性能数据留作事后核对。
