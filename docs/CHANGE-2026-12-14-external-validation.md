# petro-metal-fuel — 文献溯源 + 复算说明 (v1 → v2)：诚实保持第4级

## 结论
金属燃料闭环供热度电成本模型(EUR/kWh_th)完成**输入文献溯源 + 第二实现复算**，但经检索
**未找到同单位(EUR/kWh_th, 供热)的独立权威基准**，故依 BATCH_SPEC「诚实优先」原则
**保持 `numerically_reproduced`(第4级)**，**不假称** `externally_validated`。

## 改了什么
- `data/params.example.json` 加 `_sources`(公式 `_f=metal_cost/reduction_eff+0.02` 未改)：
  - `reduction_eff` 0.4–0.7 — 铁-空气 RTE 50–60%(Form/NREL)、铁-氧循环储能效率 ~53–54%
    (Elsevier, iron–oxygen looping 2026)、DOE LDES Shot 目标 70%+
  - `metal_cost` 0.02–0.08 EUR/kWh — Trowell 等：还原电 ≤26 USD/MWh 可与油竞争；
    Applied Energy(S0306261925014813, 2025) 铁基燃料循环
- 新增 `evidence/PETRO-METAL-LCOE-0002.evidence.json`(level = numerically_reproduced)
  - `externalValidation.status = not_performed / no_valid_benchmark`
  - `levelClaim.forbids` 明确禁止称其第5级、禁止把电力 LCOS/LCOE 当作供热基准

## 为什么保持第4级(非循环但缺基准)
- 公开可定位的权威数值均为金属燃料系统的**电力**成本：
  - 铁-空气 LCOS ≈ USD 20–40/MWh_el(≈ €0.02–0.037/kWh_el)
  - 铁基燃料循环 LCOE ≈ USD 64.61/MWh_el(≈ €0.058/kWh_el, Applied Energy 2025)
- 模型输出单位为 **EUR/kWh_th(供热)**，服务/单位不一致；且 p50 ≈ 0.11 EUR/kWh_th 高于这些电力值。
- 铝/铁供热未成产业(本仓原 `_benchmark` 亦如此注)，无独立发表的同单位 LCOH 区间可比。
- → 强行套用电力 LCOS 作基准 = 单位/服务错配 = 伪外部验证，故不做。

## 机器可复核 (本机真实执行, python 3.14.5, 纯 stdlib)
- MC (tools/metal_lcoe.py) p50 = **0.111 EUR/kWh_th** (p10 0.068 / p90 0.165)
- Halton 第二实现 p50 = 0.111 → **rel_dev = 0.00% ≤ 5%**（数值复现成立）
- 源/参数 sha256 已登记并回验通过(model sha 40eb9597…、params sha a9177fdd…)

## 若后续要升级到第5级(待补)
- 需找到**同单位** EUR/kWh_th(供热)的金属燃料/热化学储能独立 LCOH 文献(如同行评审 TES/热载体
  TEA，或厂商对外披露的供热成本)，再做区间交叉验证。当前检索未见。

## 复现
```
$env:PYTHONPATH=""
cd petro-metal-fuel
python tools/metal_lcoe.py
python tools/repro_independent.py
```

## 待确认的写操作(未执行)
- [ ] 提交/PR 到 `petro-metal-fuel` 主仓
- [ ] `petro-registry` 该仓 status 维持 `numerically_reproduced`(勿误升)
