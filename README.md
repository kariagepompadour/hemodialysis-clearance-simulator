# Clearance in Motion — Diffusion and Convection Teaching Tool for Hemodialysis

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based teaching tool for comparing how **urea (a small solute) and β2-microglobulin (a middle molecule)** are cleared by hemodialysis (HD), pre-dilution online HDF and post-dilution online HDF. Move sliders for blood flow, total dialysate supply, pre- and post-dilution substitution rates, ultrafiltration rate, membrane area and hematocrit, and the bars for all three modes update in real time, split into an estimated diffusion share and an estimated convection share.

Without any equations on screen, you can see that the urea bars barely move while the β2-MG bars grow, that pre-dilution is less efficient for the same substitution rate, that post-dilution is capped by the filtration fraction, and that taking substitution fluid from the dialysate in online HDF reduces diffusion.

It is the companion to [TMP in Motion](https://github.com/kariagepompadour/hemodialysis-tmp-simulator) (pressure and ultrafiltration).

**Live demo:** https://kariagepompadour.github.io/hemodialysis-clearance-simulator/

**Recommended:** works on PC, tablet and phone. On phones, the chart stays pinned at the top while you scroll through the sliders below.

**Bug reports & feedback:** use the "📮 Report a bug" button in the app, or [this form](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform) (we cannot promise individual replies)

</td>
<td valign="top" width="320">

<img src="poster_en.png" width="320" alt="Clearance in Motion poster (EN)">

</td>
</tr>
</table>

> **⚠️ Medical Disclaimer**
> This software is an educational teaching tool only and is not intended for clinical diagnosis, patient treatment, or as a substitute for official medical device instructions. The values shown are estimated instantaneous clearances at the start of treatment, calculated from fixed equations and **provisional membrane parameters**. Changes in concentration during treatment, internal filtration, protein fouling, adsorption and recirculation are not included, and the numbers do not reproduce real machines or measurements. The clinical merits of each modality are not addressed.

---

## Key Features

1. **Four Tabs**
   - 🎛 Simulator: just the chart, the sliders and a conditions table. Substitution and fluid-removal rates show the per-session volume (e.g. 48 L/4h) next to mL/min.
   - 🎞 How it works: two animations. ① "What is clearance?" treats blood as 10 mL boxes and switches between "what actually happens" (every box loses some) and "the clearance view" (some boxes are completely cleaned), showing the same amount is removed either way. Halving the concentration halves the amount removed while clearance stays the same. ② "Diffusion and convection" is a particle schematic across a membrane: stop the dialysate, switch to co-current flow or add filtration, and watch how much remains at the blood outlet.
   - 🧪 Scenarios & Problems: six scenarios and five problems about the mechanisms. Pressing a button switches to the simulator with those conditions set.
   - 💡 Tips & Explanations: diffusion and convection, sieving coefficient, pre- vs post-dilution, how filtration fraction depends on its denominator (whole blood, plasma, plasma water), dialysate sharing, internal filtration, strengths and limits of each mode, clearance vs blood concentration, α1-MG, and notes on the model.
2. **Three Modes Side by Side on One Virtual Membrane**
   - HD, pre-dilution HDF and post-dilution HDF are always shown under the same conditions for urea and β2-MG. A note right under the chart states that the HD values exclude internal filtration and backfiltration.
3. **Pre/Post-Dilution Equivalence**
   - Shows the post-dilution substitution rate that gives the same instantaneous β2-MG clearance as the current pre-dilution rate in this model (about 65 mL/min for 200 mL/min pre-dilution under the defaults). If the equivalent would exceed a 30% filtration fraction, it reports "no equivalent within the comparison range". This ratio is a model value for this virtual membrane and these conditions, not a measured one.
4. **Post-Dilution Filtration-Fraction Meter**
   - Filtration fraction = (post-dilution substitution + fluid removal) ÷ blood flow. Shown to one decimal, with a caution colour from 25%. This app uses 30% as its comparison boundary; bars above it are faded as "reference only" and not used for the equivalence. The plasma-flow definition is explained in the Tips tab.
5. **Physically Impossible Conditions Are Not Drawn**
   - When no dialysate reaches the membrane, or filtration would exceed plasma water flow, the bar is replaced by the reason.
6. **Bilingual Interface (`EN / JP`)**
   - Instant switching; all scenarios, problems and tips are available in both languages.

---

## Model (summary)

- Diffusion: counter-current Michaels equation (limit value when Qin = QD′)
- Diffusion + convection: `K = Kd + S × Quf × (1 − Kd / Qin)` (an approximation that avoids double-counting solute already removed by diffusion)
- Pre-dilution: calculated with diluted blood (Qin = Qe + Qs), then multiplied by `Qe / (Qe + Qs)` for the patient side
- Solute distribution volume: urea in whole-blood water (including red-cell water), β2-MG in plasma water
- Online HDF: dialysate into the membrane = total supply − substitution rate
- Provisional membrane parameters (2.1 m²): urea KoA 1100 mL/min, S 1.0; β2-MG KoA 50 mL/min, S 0.8. KoA scales with membrane area (same membrane, area changed only)
- α1-MG varies too much between membranes for a representative value, so version 1 explains it in text only

## Similar Tools

As far as we could find, there is no public tool that compares solute clearance across HD and pre-/post-dilution HDF on one screen. Related tools with different purposes:

- [Stanford stdKt/V Calculator](https://medcalculators.stanford.edu/dialysis): estimates standard Kt/V from a thrice-weekly HD prescription (explicitly not applicable to HDF)
- CRRT dose calculators that estimate urea clearance or dose from CVVHD/CVVHDF settings (e.g. the [CVVHD calculator on intensivecarenetwork.com](https://intensivecarenetwork.com/?p=67))

## Related Educational Tools
- **Pressure and ultrafiltration (companion):** [TMP in Motion](https://github.com/kariagepompadour/hemodialysis-tmp-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-tmp-simulator/))
- **Circuit Setup & Priming Simulator:** [hemodialysis-setup-simulator](https://github.com/kariagepompadour/hemodialysis-setup-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-setup-simulator/))
- **Blood Return & Termination Simulator:** [hemodialysis-blood-return-simulator](https://github.com/kariagepompadour/hemodialysis-blood-return-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-blood-return-simulator/))
- **A sibling "in Motion" teaching tool, same style:** [ECG in Motion (動かしてわかる心電図)](https://github.com/kariagepompadour/ecg-vector-projection)

## References
- Michaels AS. Operating parameters and performance criteria for hemodialyzers and other membrane-separation devices. *Trans Am Soc Artif Intern Organs.* 1966;12:387–392.
- Tattersall JE, Ward RA; EUDIAL group. Online haemodiafiltration: definition, dose quantification and safety revisited. *Nephrol Dial Transplant.* 2013;28:542–550.
- [UK Kidney Association, Haemodialysis guideline, Appendix C](https://guidelines.ukkidney.org/haemodialysis/appendices/appendix%20c/)

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR
