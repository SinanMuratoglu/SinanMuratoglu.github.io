---
title: Void Swelling in Irradiated Stainless Steel
---

<img src="2_swelling_rate_vs_T.png" alt="Swelling rate vs. irradiation temperature at three dose rates" style="width: 600px; height: auto;">

# Void Swelling in Irradiated 316 Stainless Steel

A mean-field rate-theory model of void swelling, one of the main processes that limits the life of core structural materials in fast reactors. Neutron damage creates vacancies and self-interstitials. Dislocations absorb interstitials more readily than vacancies which creates a net flux of vacancies flowing into voids, and the metal swells.

## Model

Vacancy and interstitial concentrations are tracked through production, vacancy–interstitial recombination, and absorption at dislocations and voids. Void growth comes from the net vacancy flux into each void minus thermal emission from the void surface.

The full stiff system (Cv, Ci, r) is integrated with LSODA. For long dose histories, the model takes advantage of the large gap in timescales: point defects reach steady state in hours or less, while voids only grow appreciably at month timescales. So the steady-state balance is solved analytically and only r(t) is integrated. At 400–550 °C the two methods agree to 4 sigfigs.

## Results

Swelling vs. temperature is bell-shaped. At low T, vacancies move slowly and mostly recombine. At high T, voids thermally emit vacancies faster than the bias delivers them. The peak sits near 560 °C at 10⁻⁶ dpa/s and moves about 170 °C higher at ion-beam dose rates. In practice labs use shifts of ~100–150 °C, but this doesn't reproduce helium effects. Peak rate (~0.7 %/dpa) is close to the ~1 %/dpa terminal rate measured in austenitic steels (see [this paper from Garner](https://store.astm.org/stp37361s.html)).

<img src="4_critical_radius.png" alt="Critical void radius vs. temperature" style="width: 600px; height: auto;">

At a given temperature, voids smaller than r_c dissolve and larger ones grow. r_c rises steeply with temperature, which explains why new voids stop forming above a certain temperature: once r_c is larger than the embryo size, voids don't proliferate. For this model, T_crit is the highest temperature where new 1.5 nm voids can grow. Above T_crit, new voids dissolve, so only voids already larger than r_c can grow, which is why the swelling-rate plot, which uses 10 nm voids, extends beyond T_crit.

<img src="5_sink_balance.png" alt="Swelling rate vs. sink-strength ratio" style="width: 600px; height: auto;">

Swelling is fastest when dislocation and void sink strengths are comparable (Q ≈ 1–3). Raising dislocation density (e.g. cold work) pushes Q up and slows swelling in the model, though in real 316 cold work mostly works by delaying swelling onset (see [this paper from Garner](https://store.astm.org/stp38167s.html)).

## Code

Python with NumPy and SciPy: [SinanMuratoglu/void-swelling-model](https://github.com/SinanMuratoglu/void-swelling-model). The model uses a fixed void density and embryo size, so it has no incubation dose. The natural next step is probably cluster dynamics: evolving the whole vacancy-cluster size distribution, so that nucleation, incubation, and the gradual high-temperature decline arise from the model instead of being put in by hand.

[← Back to projects](../)
