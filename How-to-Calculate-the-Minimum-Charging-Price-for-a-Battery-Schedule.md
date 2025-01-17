# How to Calculate the Minimum Charging Price for a Battery Schedule

When scheduling charging for your battery system, it's essential to account for the battery wear cost. The cost, referred to as **depreciation per kWh**, depends on the purchase price, the expected capacity loss over the battery's lifetime, the number of cycles, and the battery's capacity.

## Formula for Depreciation per kWh
To calculate the depreciation cost for each kWh of energy cycled through the battery, use the following formula:

```
Depreciation per kWh = (Purchase Price * Capacity Loss) / (Number of Cycles * Capacity)
```

### Example Calculation
Assume the following parameters:
- **Purchase Price**: 48,000 DKK
- **Capacity Loss (Degeneration)**: 30% (0.30)
- **Number of Cycles**: 6,000
- **Capacity**: 10 kWh

Using the formula:

```
Depreciation per kWh = (48,000 * 0.30) / (6,000 * 10)
Depreciation per kWh = 14,400 / 60,000
Depreciation per kWh = 0.24 DKK / kWh
```

### Conclusion
For it to be economically viable to charge the battery, the price difference between charging and discharging must exceed **0.24 DKK per kWh**. This ensures that the revenue generated from using the battery offsets the cost of its wear.