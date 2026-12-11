# Assignment3: EV Adoption, Coordination, and Policy Intervention

This GitHub repository contains multiple Jupyter Notebooks for Assignment 3-EV adoption, coordination traps and policy intervention. This assignment investigates electric vehicles (EVs) in comparison to internal combustion engines (ICEs) adoption across 3 parts:
* **Part 1**: Baseline System Analysis (Mean-Field Tipping Landscape)
* **Part 2**: Network Structure Analysis (Random vs. Scale-Free)
* **Part 3**: Policy Intervention Design and Evaluation


To invesigate in Part 3 how EV adoption can be influenced by policy mechanisms, the two following mechanisms have been evaluated:

1. Capital Infrastructure shock
2. Targeted Hub Seeding

Depending on the mechanism, either the intensity, or the timing or both have been varied.

## Requirements
The notebooks require Mesa 2.x (tested with 2.4.0) to run. If it is not installed yet, run:  

```bash
!pip install "mesa<3" networkx numpy pandas matplotlib
```

## Files in this folder
- `ev_part1_baseline.ipynb` - part 1 of the assignment containing the baseline system analysis of a fully connected network. Includes Figure 1 (Baseline Tipping Landscape ($X^*$ over $X_0, I_0$)
- `ev_part2.ipynb` - part 2 of the assignment containing the network structure analysis of the Erdős–Rényi and Barabási–Albert networks. Includes Figure 2 (Network Structure Comparison (ER vs. BA near Tipping))
- `ev_part3_infrastructure_capital_shock.ipynb` - part 3 of the assignment containing the policy intervention design and evaluation of the Infrastructure Capital Shock mechanism. Includes Figure 3a (Infrastructure Capital Shock vs. Unforced Baseline (BA Network, N=200))
- `Part 3_hub seeding.ipynb` - part 3 of the assignment containing the policy intervention design and evaluation of the Targeted Hub Seeding mechanism. Includes Figure 3b (Targeted hub seeding vs. baseline (BA network, N=200))
- `figure2_ER_vs_BA.png` - Figure 2 (Network Structure Comparison (ER vs. BA near Tipping)

Figures 1, 3a and 3b are stored in `plots/`.

Visualisations for the BA network and ER network can be found on Cosmograph:
* BA https://run.cosmograph.app/public/6fbc2fde-bda4-4598-b83e-89c69d556e31 
* ER https://run.cosmograph.app/public/bcaedfb9-ed25-4e56-a068-9661ca174ce5

## Run order (*keep this if we decide to use seperate notebooks*)
The code used for each part of the assignment is split into 4 seperate notebooks. To match the report the notebooks should be run in the following order:
1. ev_part1_baseline.ipynb
2. ev_part2.ipynb
3. ev_part3_infrastructure_capital_shock.ipynb
4. Part 3_hub seeding.ipynb

The cells in each notebook should be run from top to bottom.

## Acknowledgements
The Notebook is based on the example code provided in the Model-Based-Decisions-Code- Assignment 3
which can be found at: https://github.com/mhlees/Model-Based-Decisions-Code/tree/main/Assignment%203
