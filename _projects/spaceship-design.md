---
layout: project
title: MAE 4272 Wind Blade Design Project 
image: /assets/images/windturbine.jpg
---

<br>
This project aimed to design a small horizontal-axis wind turbine blade that outperforms Blade 7 (NACA 4412), whose best recorded power coefficient was Cp = 0.054 at roughly 5 m/s. The blade was limited to a maximum length of 6 inches and a rotation speed below 2000 rpm, with winds following a Weibull distribution (k = 5, c = 5). We targeted a cambered, tapered profile and a tip speed ratio (TSR) of 6-8, typical of a standard three-blade turbine.
<br><br>
We selected the NACA 6409 airfoil for its 6% camber and thin 9% profile, which provide strong lift at low speeds and low Reynolds numbers. Using MATLAB, we divided the blade into 19 sections and iterated over pitch angles and rotation speeds at the mean wind speed of 4.6 m/s, aiming to keep the angle of attack within 10-14° along most of the span. The analysis predicted an optimum near 1700 rpm (180 rad/s), a TSR of 6.9, with about 85% of the blade within the target angle range. The final blade, modeled in Fusion 360, tapers moderately from hub to midspan and more subtly from midspan to tip.
<br><br>
![Photo of old radio]({{ "/assets/images/CADwindblade.png" | relative_url }}){: .inline-image-c style="width: 300px"}
<br><br>
We tested the blade in a wind tunnel at fan frequencies of 5, 7, 8, and 9 Hz. At each frequency, we increased the brake voltage in 0.5 V steps from free spin until the rotor stalled, recording wind speed, rotation rate, and torque. Power was computed as P = τω, then converted to power coefficient and TSR for comparison with Blade 7.
<br><br>
Maximum power rose with wind speed, from 0.072 W at 5 Hz to 1.198 W at 9 Hz (at 1534 rpm). At 8 Hz, our blade produced 0.593 W compared with roughly 0.4 W for Blade 7, and its peak Cp of 0.117 was more than double Blade 7's 0.054. The design therefore met its primary goal, and it also survived testing without cracking, supporting our choice of taper.
<br><br>
![Photo of old radio]({{ "/assets/images/Cp.png" | relative_url }}){: .inline-image-c style="width: 300px"}
<br><br>
Some predictions did not hold. Power and Cp peaked at a TSR below 6 rather than in the intended 6-8 range, and the power-maximizing rotation rate differed from the predicted 1700 rpm. Because every sweep ended in stall while Cp was still increasing, the true peak was likely not captured. The power curves also showed an unexplained dip, which we hypothesize stems from steep variations in the airfoil's polar curves.
<br><br>
![Photo of old radio]({{ "/assets/images/power.png" | relative_url }}){: .inline-image-c style="width: 300px"}
<br><br>
Future work should raise the pitch near the root so the angle of attack falls within 10-14°, consider an airfoil with gentler polar behavior, use finer brake-voltage steps to resolve the true peak, and repeat trials across a wider range of wind speeds to reduce error. Overall, the tapered, cambered NACA 6409 blade more than doubled the power coefficient of Blade 7 and withstood operational loads. Although the analytical model did not predict the optimal operating point, it served as a useful design guide, and further refinement could improve performance.





