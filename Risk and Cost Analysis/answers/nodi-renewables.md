## 1. Cost Baseline

Contingency reserve is calculated for threats only. For each threat, the expected value is probability × cost.

| Risk | Probability | Cost (BDT) | Expected Value (BDT) | Reason |
|---|---|---|---|---|
| Monsoon flooding | 45% | 10,20,000 | 4,59,000 | Cost = (3 weeks × 2,40,000) + 3,00,000 |
| Taka weakens | 60% | 9,60,000 | 5,76,000 | Cost = 12% of 80,00,000 |
| Land-lease dispute | 20% | 18,00,000 | 3,60,000 | One in five is 20% |
| Inverter fails quality tests | 15% | 22,00,000 | 3,30,000 | The inverters have to be replaced if they fail |
| Lithium battery rework | 40% | 6,50,000 | 2,60,000 | The skills gap is internal, but the rework is still a negative risk. So it is counted as a threat |
| Donor climate grant | 30% | 12,00,000 | Not counted | It is an opportunity, and the reserve is for threats only |
| Solar panel price fall | 55% | 7,20,000 | Not counted | It is an opportunity. Saving = 8% of 90,00,000 |
| Outdated survey drone | - | - | Not counted | No probability or cost is given |
| Solar irrigation interest | - | - | Not counted | It is an opportunity, and no probability or cost is given |
| **Contingency reserve** | | | **19,85,000** | Sum of the 5 threats |

Cost baseline = BAC + contingency reserve = 3,50,00,000 + 19,85,000 = BDT 3,69,85,000

## 2. Failure Probability With the Test

Let the new failure probability be p. If the test is done, the numbers change as follows:

- New BAC = 3,50,00,000 + 1,20,000 = 3,51,20,000
- Expected value of the other 4 threats = 19,85,000 - 3,30,000 = 16,55,000
- New expected value of the inverter risk = p × 22,00,000
- New cost baseline = 3,51,20,000 + 16,55,000 + (p × 22,00,000) = 3,67,75,000 + (p × 22,00,000)

For the cost baseline not to go up:

- 3,67,75,000 + (p × 22,00,000) ≤ 3,69,85,000
- p × 22,00,000 ≤ 2,10,000
- p ≤ 0.0954

So the test must bring the failure probability down from 15% to about 9.5% or lower.

In simple terms, the test adds 1,20,000 to the BAC. So the expected value of the inverter risk must go down by at least 1,20,000, from 3,30,000 to 2,10,000. Otherwise the test costs more than it saves.
