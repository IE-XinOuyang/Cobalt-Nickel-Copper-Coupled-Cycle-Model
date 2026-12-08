# Cobalt-Nickel-Copper-Coupled-Cycle-Model
The repository contains the code for generating the main results of the paper 'Coordinating cobalt-nickel-copper material cycles for the low-carbon energy transition'.
<img width="3718" height="2258" alt="7" src="https://github.com/user-attachments/assets/84f5aa34-a4a9-4eb9-b8db-a5a376781a73" />
- calculate the material demand (inflow, outflow, stock)
  - for ESS: MD_1-ESS.ipynb
  - for EV-LIB: MD_2-EV.ipynb
  - for other traditional end-uses
    - cobalt: MD_3_1-Traditional_Cobalt.ipynb
    - nickel: MD_3_2-Traditional_Nickel.ipynb
    - copper: MD_3_3-Traditional_Copper.ipynb
- optimate battery chemistry market share: OP-Pyomo_Optimization.ipynb
- generate results
  - for Fig.2: Fig_2-Results-All Baseline Scenarios.ipynb
  - for Fig.3: Fig_3-Results-All_Circular Scenarios.ipynb
  - for Fig.4: Fig_4-Results-All Mining Expansion Scenarios.ipynb
  - for Fig.5: Fig_5-Results-Optimized_Battery Scenario.ipynb
- Compare results with IEA
  - Compare results with IEA.ipynb
