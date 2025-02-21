# Outcomes of PPO Performance in Lunar Lander Environment

## Overview
This page presents the outcomes of experiments conducted with Proximal Policy Optimization (PPO) in the Lunar Lander environment. The results are visualized through various graphs and images, showing performance trends under different noise conditions, entropy coefficients, and stacked observations.

## 1. **Comparison: DummyVecEnv vs SubprocVecEnv**
<img width="733" alt="DummyVecEnvvsSubprecVecEnv" src="https://github.com/user-attachments/assets/530b937e-bb5e-4124-9330-4f2e8f2515bf" />- **Description:**
  - This comparison highlights the impact of environment parallelization.
  - The SubprocVecEnv variant outperformed DummyVecEnv by achieving better rewards and faster training times.
  - The results confirm that parallel processing is a more efficient approach for stacking observations.

## 2. **Effect of Entropy Coefficient on PPO Performance**
<img width="803" alt="ent_coefvsSubprocVecEnv" src="https://github.com/user-attachments/assets/474218aa-ea65-49a1-bb7f-dea8dc6f9acd" />
- **Description:**
  - Increasing entropy coefficient was expected to improve exploration but resulted in lower rewards.
  - SubprocVecEnv without entropy adjustments yielded better results.
  - Higher entropy led to more instability, as seen in the fluctuating reward values.

## 3. **Error Investigation in Gravity Variations**
<img width="722" alt="ErrorInvestigation_Grav-1 0-9 5" src="https://github.com/user-attachments/assets/5619e67a-97c3-4311-ba37-9838febc7875" />
- **Description:**
  - Gravity values close to zero resulted in unstable learning dynamics.
  - At lower gravity (-1.0), the PPO model struggled to recover from upward motion.
  - Higher gravity settings (-9.5) improved stability but led to slower learning rates.

## 4. **Stacked Observations & Frame Stacking**
<img width="805" alt="exeggerate n=8 15" src="https://github.com/user-attachments/assets/f01c6500-6ccd-42e6-994c-aa85a3e28442" />
![StuckedObs StackedFrames](https://github.com/user-attachments/assets/23b1b4e3-5fe4-4399-bab4-86df2c5f816c)

- **Description:**
  - Experiments with different numbers of stacked frames and observations.
  - 8 stacked observations led to improved performance over 4, but excessive stacking (15) caused inefficiencies.
  - The best balance was achieved with 8 stacked observations combined with frame stacking in SubprocVecEnv.

## 5. **Impact of Entropy Coefficient on Naive Idea Approach**
<img width="647" alt="NaiveIdea_Ent_coef" src="https://github.com/user-attachments/assets/fdf5885c-c686-4508-a8cc-e48441b149ef" />- **Description:**
  - Initial tests with entropy coefficient tuning showed minor improvements in some cases but overall worse results.
  - Higher entropy did not contribute to overcoming low-reward scenarios.

## Conclusion
- **SubprocVecEnv is preferred over DummyVecEnv for faster training and improved results.**
- **Entropy coefficient tuning alone does not significantly improve PPO performance and may introduce instability.**
- **Stacked observations enhance stability, but excessive stacking leads to inefficiencies.**
- **Gravity settings significantly impact learning efficiency, with lower gravity values being more challenging.**