# Assignment3— EV Adoption, Coordination, and Policy Intervention
*README not finished yet*

This GitHub repository contains multiple *decide if this is what we want* Jupyter Notebooks for Assignment 3-EV adoption, coordination traps and policy intervention. This assignment investigates electric vehicle (EV) adoption based on a Stag Hunt model in 3 parts:
* Part 1: Baseline System Analysis (Mean-Field Tipping Landscape)
* Part 2: Network Structure Analysis (Random vs. Scale-Free)
* Part 3: Policy Intervention Design and Evaluation


To invesigate in Part 3 how EV adoption can be influenced by policy mechanisms, the two following mechanisms have been applied varying either/ or intensity and timing:

1. Capital Infrastructure shock
2.  Targeted Hub Seeding

## Requirements
To run the notebook it needs Mesa 2.x (tested with 2.4.0)

Run:

!pip install "mesa<3" networkx numpy pandas matplotlib

## Files in this folder
*put the files we have down once we have decides if we want one or more seperate notebooks*

Visualisations for the BA network and ER network can be found on Cosmograph:
* BA https://run.cosmograph.app/public/6fbc2fde-bda4-4598-b83e-89c69d556e31 
* ER https://run.cosmograph.app/public/bcaedfb9-ed25-4e56-a068-9661ca174ce5

## Run order (*keep this if we decide to use seperate notebooks*)
The code used for each part of the assignment is split into 3 seperate notebooks. To match the report these notebooks should be run in the following order:
1. ...
2. ...
3. ...

The cells in each notebook should be run from top to bottom.

## Random seed management
To ensure reproducibility fixed seeds where used for all stochastic experiments.

Part 1: Baseline System Analysis(Mean-Field Tipping Landscape)

Part 2: Network Structure Analysis (Random vs. Scale-Free)

Part 3: Policy Intervention Design and Evaluation (for both policy mechanisms):
* seed base used: 2026
* number of trials: 50

## Acknowledgements
The Notebook is based on the example code provided in the Model-Based-Decisions-Code- Assignment 3
which can be found at: https://github.com/mhlees/Model-Based-Decisions-Code/tree/main/Assignment%203
