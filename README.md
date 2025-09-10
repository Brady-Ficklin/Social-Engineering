Vortex-Based Modeling of Memetic Flow and Philosophical Faith
Brady Ficklin
https://github.com/Brady-Ficklin/
1. Introduction
We propose a novel framework for studying social influence and memetic dynamics using the metaphor and mathematics of vortices. Inspired by Karl Jaspers’ notion of philosophical faith and informed by RDoC emotional data, we treat susceptibility to influence as a continuous parameter (F ). We then model memes as attractor-like vortices that exert both gradient pull (toward adoption) and rotational swirl (rumination, repeated engagement).
Faith (F=1): easily influenced, minimal inertia.
Faith (F=0.1): resistant, high inertia.
Faith (F=0): null state. Either inert (immune, unaffected) or repelled (active counterforce).
This approach allows us to track memetic flow at both the individual and population levels, capturing phenomena such as susceptibility, immunity, polarization, and meme collisions.

2. Formal Definitions
Agent belief state: (b_i(t) )
Philosophical faith: (F_i )
Meme strength: (M_m)
Meme spin (vorticity): (_m)
Emotional profile: (_i, ^{(m)})
Potential landscape: [ U_m(b, ) = -M_m g(b) h(, ^{(m)}) ]
Dynamics
[  = -(F),_b U_m + (F),_m R(b,) + (t) ] - ((F)): susceptibility scaling (((0)=0)) - ((F)): rotational scaling - (R(b,)): rotational forcing (rumination) - ((t)): stochastic term

3. Phase Portraits
We visualize three archetypes: 1. Faith > 0 → Spiral-in toward adoption attractor. 2. Faith = 0 (inert) → Trajectory passes by unaffected. 3. Faith = 0 (repelled) → Trajectory bends outward, away from meme.
Figure A

<img width="999" height="384" alt="Figure A" src="https://github.com/user-attachments/assets/0c3e3727-2f7b-4a0a-a192-5683715654fe" />

Synthetic phase portraits generated via simulation: - Spiral convergence ((F=0.8)) - Linear pass-through ((F=0), inert) - Outward rejection ((F=0), repelled)

4. Toy Population Simulation
We simulate a population of 200 agents exposed to a single meme. Agents are distributed across three faith levels: - 100 with (F=0.8) - 70 with (F=0.2) - 30 with (F=0)
Dynamics are evolved over 100 timesteps with Gaussian noise. We track the distribution of belief states (b(t)) over time and visualize density shifts.
Figure B

<img width="569" height="384" alt="Figure B" src="https://github.com/user-attachments/assets/8ed105e4-fa5b-4765-bbbb-7bb8b69787db" />

Density maps showing belief convergence for susceptible agents.
Resistant agents slow adoption.
Null agents remain inert or move outward.

5. Multi-Vortex Example
We extend the toy simulation to two competing memes with different vorticities (_1, _2). Some agents are pulled into meme A, others into meme B, and resistant/null agents remain outside.
Figure C

<img width="569" height="384" alt="Figure C" src="https://github.com/user-attachments/assets/b6795b68-cd44-4df3-996a-7cfb1596554a" />

Visualization of overlapping vortices.
Shows merging, cancellation, and polarization effects.

6. Interpretation
Social Engineering: Susceptibility is modeled as inertia within the vortex field. Null states highlight individuals immune to persuasion or actively resistant.
Memetics: Memes are modeled as attractors with strength and spin. Interactions create mergers, cancellations, and polarization.
Novelty: The vortex metaphor unifies attractor dynamics, emotional salience, and philosophical faith into a single interpretable system.

7. Ethics and Misuse Mitigation
This framework is intended for descriptive analysis and defensive memetics, not manipulative targeting.
Null and repelled states emphasize that persuasion is neither universal nor guaranteed.
Data collection must be IRB-approved, consent-based, and privacy-preserving.

8. Conclusion
The vortex-based model provides a rich, visualizable, and formal framework for understanding memetic flow. By coupling Jaspers’ philosophical faith with RDoC-informed emotional dynamics, it offers a new language for describing susceptibility, immunity, and resistance in populations exposed to ideas.

