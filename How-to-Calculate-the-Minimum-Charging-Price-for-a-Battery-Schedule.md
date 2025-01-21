When using a battery system, it’s crucial to consider the cost of wear and tear associated with charging and discharging the battery. This cost is referred to as **depreciation per kWh**, and understanding it allows you to determine the minimum price difference (charging vs. discharging) that makes it economically viable to charge the battery. 

This guide explains the relevant concepts, the calculation, and the limitations of the simplified model used.

---

## Key Concepts

### 1. **Depreciation per kWh**
This refers to the battery wear cost for each kWh of energy charged and discharged. It accounts for the battery's purchase price, capacity loss over its lifetime, the number of charge/discharge cycles it can handle, and the total energy throughput.

### 2. **Battery Cycle**
For LiFePO4 batteries, a **cycle** is defined as one complete charge and discharge. Specifically:
- A **full cycle** occurs when the battery is charged from 0% to 100% and discharged back to 0%.
- **Partial cycles** also count. For example:
  - Charging from 100% to 50% and then back to 100% equals **half a cycle**.
  - Two partial cycles of 50% discharge each combine to equal **one full cycle**.

LiFePO4 batteries are designed to handle 6,000–8,000 full cycles before their capacity degrades significantly (typically 20–30% reduction).

### 3. **Depth of Discharge (DoD)**
The **DoD** measures how much of the battery's total capacity is used during a cycle. A 70% DoD means only 70% of the battery's energy is used in that cycle, which increases the overall lifespan of the battery compared to a 100% DoD.

### 4. **Simplified Model**
In this model, we calculate depreciation per kWh assuming:
- Full cycles (100% DoD).
- Uniform capacity loss (degeneration) over the lifetime of the battery.
- No operational inefficiencies (e.g., energy conversion losses).

---

## Formula

To calculate the **depreciation per kWh**, use the following formula:

```
Depreciation per kWh = (Purchase Price * Capacity Loss) / (Number of Cycles * Battery Capacity)
```

Where:
- **Purchase Price**: Total battery system cost (in DKK).
- **Capacity Loss**: Maximum capacity reduction over the battery's lifetime (in percentage, converted to decimal).
- **Number of Cycles**: Total expected number of complete charge/discharge cycles.
- **Battery Capacity**: Total usable energy storage of the battery (in kWh).

---

## Example Calculation

Let’s calculate the depreciation per kWh for a LiFePO4 battery system with the following parameters:
- **Purchase Price**: 48,000 DKK
- **Capacity Loss**: 30% (0.30)
- **Number of Cycles**: 6,000 full cycles
- **Battery Capacity**: 10 kWh

Using the formula:

```
Depreciation per kWh = (48,000 * 0.30) / (6,000 * 10)
Depreciation per kWh = 14,400 / 60,000
Depreciation per kWh = 0.24 DKK / kWh
```

This means that each kWh of energy stored and discharged through the battery "costs" **0.24 DKK** in wear and tear.

---

## Practical Implication

To make charging the battery economically viable, the price difference between charging and discharging must exceed **0.24 DKK per kWh**. For example:
- If the cost of electricity for charging is 1.00 DKK/kWh, the electricity price during discharging must be at least 1.24 DKK/kWh to offset the depreciation cost.

---

## Limitations of the Simplified Model

While this calculation provides a good starting point, it does not account for the following factors:
1. **Partial Cycles and Depth of Discharge (DoD):**
   - The calculation assumes complete cycles (100% DoD), but real-world usage often involves partial cycles. Batteries typically last longer when operated at lower DoD levels.

2. **Efficiency Losses:**
   - Charging and discharging involve energy losses due to inefficiencies in the battery and inverter. These losses are typically 5–15% and should be considered in a more detailed analysis.

3. **Operating Conditions:**
   - Factors such as temperature, charging speed, and discharging rate impact battery lifespan but are not included here.

4. **Time-Based Degradation:**
   - Batteries degrade over time even if they are not cycled. This natural aging is not reflected in the calculation.

5. **Maintenance Costs:**
   - The calculation does not include potential maintenance or replacement costs for components like inverters or battery management systems (BMS).

---

## Conclusion

The simplified model provides a quick and practical way to estimate the minimum charging price required to justify using the battery. However, for a more accurate assessment, additional factors such as DoD, energy conversion losses, and real-world operating conditions should be included in a more comprehensive analysis.

### References
https://smart-home-guide.dk/index.php/2024/11/10/opladning-af-husbatteri/