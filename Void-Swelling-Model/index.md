---
title: Void Swelling in Irradiated Stainless Steel
---

<img src="2_swelling_rate_vs_T.png" alt="Swelling rate vs. irradiation temperature at three dose rates" style="width: 600px; height: auto;">

# Void Swelling in Irradiated Stainless Steel

Neutrons knock atoms out of place, leaving behind vacancies and interstitials. Dislocations soak up interstitials slightly faster than vacancies, so the leftover vacancies collect into voids and the metal swells. In fast reactors, swelling is one of the main things that limits how long core components last. This is a rate-theory model of that process in 316 stainless steel.

## Model

The model tracks vacancy and interstitial concentrations as they're produced by irradiation, recombine with each other, and get absorbed at dislocations and voids. Void growth comes from the net vacancy flux into each void, minus the vacancies it emits back thermally because of surface tension (Gibbs–Thomson). Point defects settle in hours while voids grow over months, so long runs solve the defect balance analytically at each step and only integrate the void radius. At 400–550 °C, this agrees with the full stiff ODE solution to 4 significant figures.

## Results

Swelling peaks at intermediate temperatures. Below the peak, vacancies move too slowly and mostly recombine. Above it, voids give vacancies back faster than the bias delivers them. At ion-beam dose rates the peak shifts about 170 °C higher, which is why ion-irradiation experiments are run hotter than the reactor conditions they're meant to mimic.

<img src="4_critical_radius.png" alt="Critical void radius vs. temperature" style="width: 600px; height: auto;">

Voids smaller than a critical radius shrink, and larger ones grow. The critical radius rises steeply with temperature, which is why swelling cuts off sharply above about 600 °C.

<img src="5_sink_balance.png" alt="Swelling rate vs. sink-strength ratio" style="width: 600px; height: auto;">

Swelling is fastest when dislocations and voids absorb defects at comparable rates. This is the basis for making swelling-resistant alloys by cold working them or packing them with fine precipitates.

## Code

Python with NumPy and SciPy, on GitHub: [SinanMuratoglu/void-swelling-model](https://github.com/SinanMuratoglu/void-swelling-model). Next step is cluster dynamics, which tracks the full void size distribution so nucleation and incubation fall out of the model instead of being assumed.

[← Back to projects](../)
