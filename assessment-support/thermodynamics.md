{{nyml
kind: document
format: 1
title: Chapter 17 Assessment Guide: Entropy, Free Energy, and Equilibrium
}}

# Assessment Guide — Chapter 17: Entropy, Free Energy, and Equilibrium

## Source and format
**Reference:** Yu Wang's General Chemistry Lecture Notes, Chapter 17 (CC BY 4.0). **Audience:** introductory undergraduate general chemistry, second semester. **Note:** this is design guidance for building assessments: question *guides* an instructor or generator can instantiate into many concrete questions, not a finished question bank or answer key.

## General assessment priorities
- Anchor every **$\Delta S$ sign prediction** to the two explicit rules (phase change, change in moles of gas) before any other consideration: never let students guess from intuition alone.
- Keep **$\Delta G^\circ$** (one fixed number) and **$\Delta G$** (varies with Q) visually and conceptually distinct in every question that uses both. Mislabeling one for the other is the single most common error in this chapter.
- Require students to **isolate T algebraically first** ($T=\Delta H/\Delta S$) before substituting numbers in any transition-temperature problem, to prevent sign slips.
- Pair every $\Delta G^\circ$-to-K question with a **qualitative prediction check** (should K be greater or less than 1, given the sign of $\Delta G^\circ$?) before the numeric answer is accepted.

## Define entropy via microstates and predict the sign of $\Delta S$ [objective: define-entropy-microstates]

**Cognitive level:** understand

#### Target understanding

A student can explain entropy as a measure of accessible microstates ($S=k\ln W$) and can predict whether a physical or chemical process increases or decreases entropy, based on phase changes and changes in the number of gas-phase particles.

#### Question guides

### Conceptual — microstates and probability [anchor: microstates-probability]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: the study guide's own 4-particles/2-boxes example.
- Constraint: explanation must connect "more microstates" to "more probable, higher entropy."
- Contexts: any small system of distinguishable particles in multiple containers.
- Worked instantiation: "Why does the 2-2 distribution of 4 particles in 2 boxes have higher entropy than the 4-0 distribution?" → The 2-2 distribution corresponds to 6 microstates, while 4-0 corresponds to only 1; since entropy is $k\ln W$, more microstates means higher entropy, and since probability is proportional to the number of microstates, the 2-2 distribution is also the most probable.

### Forward — predict $\Delta S$ sign, phase change [anchor: predict-ds-phase-change]

- **Type:** short-answer / multiple-choice
- **Count:** 1

- Variables & ranges: any process changing physical state (melting, vaporizing, freezing, condensing, dissolving a gas).
- Constraint: prediction justified by the gas ≫ liquid > solid rule.
- Contexts: any common phase change.
- Worked instantiation: "Predict the sign of $\Delta S$ for $\ce{Br2(l) -> Br2(g)}$." → Positive: going from liquid to gas dramatically increases the number of accessible microstates.

### Forward — predict $\Delta S$ sign, reaction with changing gas moles [anchor: predict-ds-gas-moles]

- **Type:** short-answer / multiple-choice
- **Count:** 1

- Variables & ranges: a balanced reaction with unequal gas moles on each side.
- Constraint: prediction justified by the change in total moles of gas.
- Contexts: any gas-phase or gas-producing/consuming reaction.
- Worked instantiation: predict the sign of $\Delta S^\circ$ for $\ce{N2(g)+3H2(g)->2NH3(g)}$ (4 mol gas → 2 mol gas, so $\Delta S^\circ$ should be negative).

### Error analysis: sign from enthalpy [anchor: error-ds-from-enthalpy]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who predicts $\Delta S$ sign based on whether a reaction is exothermic or endothermic instead of state/mole-count changes.
- Constraint: correction must redirect to the two correct rules.
- Contexts: any reaction where enthalpy sign and entropy sign happen to differ.
- Worked instantiation: "A student assumes an exothermic reaction always has negative $\Delta S$. Why is this reasoning flawed?" → $\Delta H$ and $\Delta S$ are independent quantities: enthalpy sign depends on bond energies, while entropy sign depends on phase changes and changes in gas-phase particle count. A reaction can be exothermic while still having a positive $\Delta S$ if, for example, it produces more moles of gas than it consumes.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Understand | 3–4 $\Delta S$-sign predictions across phase changes and reactions. |
| Group discussion | Analyze | Debate why the 4-particles-2-boxes example generalizes to real molecular systems. |
| Quiz | Understand | One phase-change and one reaction $\Delta S$-sign prediction. |
| Exam | Analyze | Require justification referencing both rules explicitly (phase and gas-mole count). |
| Project/activity | Evaluate | Research a real reaction's measured $\Delta S^\circ$ and check it against the qualitative prediction rules. |

## Calculate the standard entropy of a reaction [objective: standard-entropy-of-reaction]

**Cognitive level:** apply

#### Target understanding

A student can calculate $\Delta S^\circ_\text{rxn}$ from tabulated standard molar entropies, using the same additive method as Chapter 6's $\Delta H^\circ_\text{rxn}$.

#### Question guides

### Forward — calculate $\Delta S^\circ_\text{rxn}$ [anchor: calc-standard-ds]

- **Type:** workout
- **Count:** 1

- Variables & ranges: a balanced equation with given $S^\circ$ values for all species.
- Constraint: correct stoichiometric weighting (coefficients as multipliers).
- Contexts: any reaction with tabulated standard entropies.
- Worked instantiation: see the study guide's worked example ($\ce{4Fe+3O2->2Fe2O3}$, $\Delta S^\circ_\text{rxn}=-550$ J/K·mol).

### Forward — a simple diatomic combustion [anchor: calc-ds-diatomic-combustion]

- **Type:** workout
- **Count:** 1

- Variables & ranges: $\ce{S(s)+O2(g)->SO2(g)}$ with given $S^\circ$ values.
- Constraint: same additive method, smaller magnitude expected (no net change in gas moles).
- Contexts: any reaction with equal gas moles on both sides.
- Worked instantiation: given $S^\circ(\ce{S})=31.88$, $S^\circ(\ce{O2})=205.0$, $S^\circ(\ce{SO2})=248.5$ J/K·mol, calculate $\Delta S^\circ_\text{rxn}$.

### Conceptual — magnitude vs. sign [anchor: magnitude-vs-sign-ds]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a reaction with no net change in gas moles.
- Constraint: explanation must state that $\Delta S^\circ$ should be small in magnitude (either sign) in this case.
- Contexts: any reaction with equal gas moles on both sides.
- Worked instantiation: "Why is $\Delta S^\circ_\text{rxn}$ typically small in magnitude for a reaction with no net change in gas moles?" → With the same number of gas-phase particles on both sides, the dominant driver of large entropy changes (gas formation/consumption) is absent, so any remaining $\Delta S^\circ$ comes from smaller effects (molecular complexity differences) and tends to be modest.

### Error analysis: reversed summation [anchor: error-ds-reversed-sum]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who reverses products and reactants in the summation.
- Constraint: correction must restate "products minus reactants."
- Contexts: any $\Delta S^\circ_\text{rxn}$ calculation.
- Worked instantiation: "A student computes $\Delta S^\circ_\text{rxn}$ as (reactants) − (products) instead of (products) − (reactants). What's the effect?" → The calculated value will have the opposite sign of the correct answer. The convention for both $\Delta H^\circ_\text{rxn}$ and $\Delta S^\circ_\text{rxn}$ is always products minus reactants, each weighted by its stoichiometric coefficient.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | 2–3 $\Delta S^\circ_\text{rxn}$ calculations from tabulated data. |
| Group discussion | Understand | Compare the method directly to Chapter 6's $\Delta H^\circ_\text{rxn}$ calculation. |
| Quiz | Apply | One $\Delta S^\circ_\text{rxn}$ calculation. |
| Exam | Analyze | Combine with a qualitative sign prediction to check before calculating (Objective 17.1a). |
| Project/activity | Evaluate | Look up real standard entropies for a chosen reaction and calculate $\Delta S^\circ_\text{rxn}$. |

## State the laws of thermodynamics and explain the second law as the spontaneity criterion [objective: laws-and-second-law]

**Cognitive level:** understand

#### Target understanding

A student can state all four laws of thermodynamics in their own words and can explain why the second law (total universe entropy must increase) is the fundamental criterion for whether a process is spontaneous.

#### Question guides

### Forward — state each law [anchor: state-each-law]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: each of the four laws individually.
- Constraint: statement must be in the student's own words, not memorized verbatim.
- Contexts: general thermodynamics.
- Worked instantiation: "State the zeroth law of thermodynamics and explain why it matters for the concept of temperature." → If two systems are each in thermal equilibrium with a third, they are in thermal equilibrium with each other. This transitivity is what makes "temperature" a single, consistent, universally comparable quantity rather than a pairwise relationship.

### Conceptual — second law as spontaneity criterion [anchor: second-law-spontaneity]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a spontaneous process where the system's own entropy decreases.
- Constraint: explanation must reference total (system + surroundings) entropy, not system entropy alone.
- Contexts: water freezing below 0 °C, gas condensing, or similar system-entropy-decreasing spontaneous processes.
- Worked instantiation: "Water freezing at −5 °C is spontaneous, yet the system's entropy clearly decreases (liquid → solid). How is this consistent with the second law?" → The second law requires only that the *total* entropy of the universe increases. Freezing releases heat to the surroundings, increasing the surroundings' entropy by more than the system's entropy decreases, so the net (universe) entropy change is still positive.

### Predict-the-effect: heat death of the universe [anchor: predict-heat-death]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: the long-term extrapolation of the second law.
- Constraint: explanation must connect maximum entropy to the cessation of spontaneous processes.
- Contexts: cosmological/big-picture framing of the second law.
- Worked instantiation: "What would it mean for the universe to reach its maximum possible entropy?" → No further process that increases entropy (which is every spontaneous process, including the physical processes needed to sustain life) could occur. This hypothetical end state is called the "heat death" of the universe.

### Error analysis: first vs. second law [anchor: error-first-vs-second-law]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who conflates the first and second laws.
- Constraint: correction must distinguish conservation of energy (first law) from directionality of natural processes (second law).
- Contexts: any first-vs-second-law confusion.
- Worked instantiation: "A student says the first law explains why heat flows from hot to cold, not cold to hot. What's the actual explanation?" → The first law only says energy is conserved. It doesn't forbid heat flowing from cold to hot in principle. The second law is what forbids it: heat flowing from cold to hot spontaneously would decrease total entropy, which never happens spontaneously.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Understand | State all four laws in your own words; explain one system-entropy-decreasing spontaneous process. |
| Group discussion | Analyze | Debate the "heat death of the universe" as a philosophical/physical consequence of the second law. |
| Quiz | Understand | State the second law and give one example application. |
| Exam | Analyze | Require explaining a system-entropy-decreasing spontaneous process using total (universe) entropy. |
| Project/activity | Evaluate | Research a real irreversible process and analyze its entropy change in both system and surroundings. |

## Explain the third law's role in absolute entropy [objective: third-law-absolute-entropy]

**Cognitive level:** understand

#### Target understanding

A student can explain why the third law (a perfect crystal at 0 K has zero entropy) enables absolute entropy values to be tabulated, in contrast to enthalpy, which is only ever measured as a change.

#### Question guides

### Conceptual — why entropy can be absolute [anchor: why-entropy-absolute]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a comparison between $S^\circ$ (absolute) and $\Delta H^\circ_f$ (relative to elements).
- Constraint: explanation must invoke the third law's zero-point reference.
- Contexts: any standard-entropy or standard-enthalpy table.
- Worked instantiation: see the study guide's self-check (why $\Delta H^\circ_f$ of an element is zero by definition, but $S^\circ$ isn't).

### Forward — interpreting a real $S^\circ$ value [anchor: interpret-diamond-entropy]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: diamond's $S^\circ=2.4$ J/K·mol at 25 °C.
- Constraint: interpretation must reference the small number of accessible microstates in a rigid crystal.
- Contexts: diamond, or another highly ordered crystalline solid.
- Worked instantiation: "Why is diamond's standard entropy so much smaller than that of a gas like $\ce{O2}$ ($S^\circ=205.2$ J/K·mol)?" → Diamond's carbon atoms are locked into a rigid, highly ordered crystal lattice with very few accessible microstates, while gas molecules can occupy a huge number of positions and momenta: far more microstates, and therefore far higher entropy.

### Predict-the-effect: temperature and entropy [anchor: predict-entropy-vs-temperature]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a substance at increasing temperature, starting from near 0 K.
- Constraint: prediction must state that entropy increases with temperature, approaching zero only at 0 K.
- Contexts: any pure crystalline substance.
- Worked instantiation: "Would you expect diamond's entropy at 200 °C to be higher, lower, or the same as at 25 °C? Why?" → Higher. Increasing temperature increases the number of thermally accessible microstates (more vibrational energy levels populated), so entropy increases with temperature.

### Error analysis: zero reference convention [anchor: error-zero-reference]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who assumes all substances have zero entropy at 25 °C, confusing standard enthalpy of formation's zero-reference convention with entropy.
- Constraint: correction must clarify the third law only applies to the *absolute zero* reference point, not to standard-state conditions generally.
- Contexts: any confusion between $\Delta H^\circ_f$'s elemental-zero convention and $S^\circ$'s third-law zero.
- Worked instantiation: "A student assumes $S^\circ$ of an element in its standard state must be zero, by analogy with $\Delta H^\circ_f$. What's wrong?" → These are different conventions. $\Delta H^\circ_f$ of an element is *defined* as zero by convention (formation enthalpies are always relative), but $S^\circ$ is an absolute quantity (via the third law's 0 K reference) and is essentially never zero at 25 °C for any real substance, element or not.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Understand | Explain the third law's significance; interpret 2–3 real $S^\circ$ values. |
| Group discussion | Analyze | Compare the "absolute" nature of $S^\circ$ with the "relative" nature of $\Delta H^\circ_f$. |
| Quiz | Understand | One third-law explanation item. |
| Exam | Analyze | Require interpreting a given $S^\circ$ value in terms of microstates and crystal order. |
| Project/activity | Evaluate | Research $S^\circ$ values for several related substances (e.g., diamond vs. graphite) and explain the difference. |

## Define Gibbs free energy and apply the spontaneity criterion [objective: gibbs-spontaneity]

**Cognitive level:** understand

#### Target understanding

A student can define $G=H-TS$, derive $\Delta G=\Delta H-T\Delta S$ as the spontaneity criterion from the second law, and correctly interpret the sign of $\Delta G$.

#### Question guides

### Conceptual — why $\Delta G$ combines $\Delta H$ and $\Delta S$ [anchor: why-dg-combines]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: any reaction, framed conceptually.
- Constraint: explanation must state that $\Delta G$ lets spontaneity be judged from system properties alone.
- Contexts: general thermodynamics.
- Worked instantiation: "Why is Gibbs free energy useful, given that the second law is fundamentally about the entropy of the universe, not just the system?" → $\Delta G=\Delta H-T\Delta S$ is derived directly from $\Delta S_\text{univ}>0$ by substituting $\Delta S_\text{surr}=-\Delta H_\text{sys}/T$. So checking the sign of $\Delta G$ (a system-only quantity) automatically accounts for the surroundings' entropy change too, without ever calculating it directly.

### Forward — classify spontaneity from $\Delta H$ and $\Delta S$ signs [anchor: classify-sign-combinations]

- **Type:** short-answer / multiple-choice
- **Count:** 1

- Variables & ranges: all four sign combinations of $\Delta H$ and $\Delta S$.
- Constraint: student must correctly identify which combinations are always spontaneous, always nonspontaneous, or temperature-dependent.
- Contexts: any reaction with known signs (not necessarily magnitudes) of $\Delta H$ and $\Delta S$.
- Worked instantiation: see the source's own practice item ($\Delta H^\circ<0$, $\Delta S^\circ>0$ → spontaneous at all temperatures, since $\Delta G=\Delta H-T\Delta S$ is negative regardless of $T$).

### Predict-the-effect: temperature-dependent spontaneity [anchor: predict-temperature-dependence]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: $\Delta H$ and $\Delta S$ with the same sign (both positive or both negative).
- Constraint: prediction must state that spontaneity depends on temperature in these cases.
- Contexts: any reaction where $\Delta H$ and $\Delta S$ share a sign.
- Worked instantiation: "A reaction has $\Delta H^\circ>0$ and $\Delta S^\circ>0$. Is it always spontaneous, always nonspontaneous, or does it depend on temperature?" → It depends on temperature. At low $T$, the $\Delta H$ term dominates ($\Delta G>0$, nonspontaneous); at sufficiently high $T$, the $-T\Delta S$ term dominates and becomes negative enough to make $\Delta G<0$ (spontaneous).

### Error analysis: $\Delta S$ alone [anchor: error-ds-alone]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who assumes only $\Delta S$ matters for spontaneity, ignoring $\Delta H$.
- Constraint: correction must reference the combined $\Delta G$ criterion.
- Contexts: any reaction with a strongly negative $\Delta H$ but negative $\Delta S$ (or vice versa).
- Worked instantiation: "A student says a reaction with $\Delta S^\circ<0$ can never be spontaneous. What's the flaw?" → Spontaneity depends on the combined quantity $\Delta G=\Delta H-T\Delta S$, not $\Delta S$ alone. A sufficiently negative $\Delta H$ can still make $\Delta G<0$ even when $\Delta S<0$, especially at lower temperatures.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Understand | Classify spontaneity for all four $\Delta H/\Delta S$ sign combinations. |
| Group discussion | Analyze | Debate why the $\Delta H/\Delta S$-same-sign cases are the "interesting" ones (temperature-dependent). |
| Quiz | Understand | One sign-combination classification item. |
| Exam | Analyze | Require deriving the direction of temperature-dependence for a given sign combination. |
| Project/activity | Evaluate | Research a real reaction from each of the four sign-combination categories. |

## Calculate standard free energy of reaction [objective: standard-free-energy-of-reaction]

**Cognitive level:** apply

#### Target understanding

A student can calculate $\Delta G^\circ_\text{rxn}$ from tabulated standard free energies of formation, using the same additive (Hess's-law-style) method as Chapter 6, including combining free energies of multiple summed reactions.

#### Question guides

### Forward — $\Delta G^\circ_\text{rxn}$ from $\Delta G^\circ_f$ values [anchor: calc-standard-dg]

- **Type:** workout
- **Count:** 1

- Variables & ranges: a balanced equation with given $\Delta G^\circ_f$ values.
- Constraint: correct stoichiometric weighting; elements in standard states contribute zero.
- Contexts: any reaction with tabulated formation free energies.
- Worked instantiation: see the study guide's worked example ($\ce{4Fe+3O2->2Fe2O3}$, $\Delta G^\circ_\text{rxn}=-1648.4$ kJ/mol).

### Forward — combining summed reactions [anchor: combine-summed-reactions]

- **Type:** workout
- **Count:** 1

- Variables & ranges: two reactions with known $\Delta G^\circ$ summing to a third.
- Constraint: correct addition (or subtraction, for a reversed component) of free energies.
- Contexts: any multi-step free-energy combination.
- Worked instantiation: given $\Delta G^\circ_1=201.3$ kJ/mol for $\ce{ZnS(s)->Zn(s)+S(s)}$ and $\Delta G^\circ_2=-33.4$ kJ/mol for $\ce{S(s)+H2(g)->H2S(g)}$, find $\Delta G^\circ_3$ for $\ce{ZnS(s)+H2(g)->Zn(s)+H2S(g)}$.

### Conceptual — why elements contribute zero [anchor: why-elements-zero]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: any reaction involving an element in its standard state.
- Constraint: explanation must reference the formation-reaction definition.
- Contexts: any reaction with an elemental reactant or product.
- Worked instantiation: "Why does $\ce{O2(g)}$ contribute zero to a $\Delta G^\circ_\text{rxn}$ calculation?" → $\Delta G^\circ_f$ is defined as the free-energy change to form a substance from its elements in their standard states. For an element already in its standard state, that "formation" is a null process, so its $\Delta G^\circ_f$ is defined as zero.

### Error analysis: unchecked summation [anchor: error-unchecked-sum]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who adds $\Delta G^\circ$ values for reactions that don't actually sum to the target reaction (species don't cancel correctly).
- Constraint: correction must require verifying the reactions actually add up to the target before combining.
- Contexts: any multi-step free-energy combination.
- Worked instantiation: "A student adds two reactions' $\Delta G^\circ$ values without checking that the intermediate species actually cancel out. What could go wrong?" → If the given reactions don't sum exactly to the target reaction (species left over, or a needed species missing), the resulting $\Delta G^\circ$ won't correspond to the intended reaction at all. Always verify by writing out the sum and canceling species explicitly before adding the energies.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | 2–3 $\Delta G^\circ_\text{rxn}$ calculations, including one multi-step combination. |
| Group discussion | Understand | Compare this method directly to Chapter 6's Hess's law. |
| Quiz | Apply | One $\Delta G^\circ_\text{rxn}$ calculation from formation values. |
| Exam | Analyze | Require verifying that combined reactions actually sum to the target before calculating. |
| Project/activity | Evaluate | Look up real $\Delta G^\circ_f$ values for a reaction of interest and calculate $\Delta G^\circ_\text{rxn}$. |

## Determine transition temperatures by setting $\Delta G = 0$ [objective: transition-temperature]

**Cognitive level:** apply

#### Target understanding

A student can find the temperature at which a reaction or phase transition becomes spontaneous (or reaches equilibrium) by setting $\Delta G=\Delta H-T\Delta S=0$ and solving for $T$, assuming $\Delta H$ and $\Delta S$ are temperature-independent.

#### Question guides

### Forward — reaction onset temperature [anchor: reaction-onset-temperature]

- **Type:** workout
- **Count:** 1

- Variables & ranges: a reaction with known $\Delta H^\circ$ and $\Delta S^\circ$ (same sign), find the crossover temperature.
- Constraint: isolate $T$ algebraically ($T=\Delta H/\Delta S$) before substituting numbers.
- Contexts: any endothermic, entropy-increasing decomposition reaction.
- Worked instantiation: see the study guide's worked example ($\ce{CaCO3<=>CaO+CO2}$, $T=1108$ K).

### Forward — phase-transition temperature [anchor: phase-transition-temperature]

- **Type:** workout
- **Count:** 1

- Variables & ranges: given $\Delta H$ and $\Delta S$ for a phase transition, find the transition temperature.
- Constraint: same $T=\Delta H/\Delta S$ method, applied to melting/boiling instead of a reaction.
- Contexts: melting point, boiling point, or sublimation point calculations.
- Worked instantiation: benzene has $\Delta H^\circ_\text{fus}=10.9$ kJ/mol and a melting point of 5.5 °C; find $\Delta S^\circ_\text{fus}$ (rearranging the same relationship in the other direction).

### Conceptual — assumptions behind the calculation [anchor: assumptions-transition-temperature]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: any transition-temperature calculation.
- Constraint: explanation must state the assumption that $\Delta H$ and $\Delta S$ don't change with temperature.
- Contexts: any $T=\Delta H/\Delta S$ calculation.
- Worked instantiation: "What assumption is required to calculate a transition temperature as $T=\Delta H/\Delta S$ using values measured at 25 °C?" → The calculation assumes $\Delta H$ and $\Delta S$ don't change significantly between 25 °C and the transition temperature. That is a good approximation over a modest temperature range, but increasingly less accurate the further the transition temperature is from 25 °C.

### Error analysis: substituting before isolating T [anchor: error-substitute-before-isolating]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who substitutes numbers into $\Delta G=\Delta H-T\Delta S=0$ without first isolating $T$, introducing a sign error.
- Constraint: correction must recommend isolating $T$ algebraically first.
- Contexts: any transition-temperature calculation.
- Worked instantiation: "A student substitutes numbers directly into $0=\Delta H-T\Delta S$ and solves in one messy step, arriving at a negative temperature. What likely went wrong, and what's the fix?" → A sign error was likely introduced during the substitution. Isolating $T$ algebraically first ($T=\Delta H/\Delta S$) before plugging in numbers avoids this. A negative or otherwise physically unreasonable temperature is a strong signal to re-check the algebra.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | 2 transition-temperature calculations, one reaction-based and one phase-based. |
| Group discussion | Analyze | Discuss why this calculation's accuracy degrades far from 25 °C. |
| Quiz | Apply | One transition-temperature calculation. |
| Exam | Analyze | Require identifying whether the reaction is spontaneous at a *given* temperature before finding the crossover point. |
| Project/activity | Evaluate | Look up $\Delta H$ and $\Delta S$ for a real phase transition and verify the calculated transition temperature against the known value. |

## Relate $\Delta G^\circ$ to the equilibrium constant K [objective: dg-standard-and-k]

**Cognitive level:** apply

#### Target understanding

A student can calculate $\Delta G^\circ$ from $K$ (or $K$ from $\Delta G^\circ$) using $\Delta G^\circ=-RT\ln K$, and can qualitatively predict whether $K$ should be greater or less than 1 from the sign of $\Delta G^\circ$ before calculating.

#### Question guides

### Forward — $\Delta G^\circ$ from $\Delta G^\circ_f$ values, then K [anchor: dg-from-formation-then-k]

- **Type:** workout
- **Count:** 1

- Variables & ranges: a reaction with given $\Delta G^\circ_f$ values, find $\Delta G^\circ_\text{rxn}$ and then $K$.
- Constraint: qualitative sign check before calculating the numeric $K$.
- Contexts: any gas-phase equilibrium with tabulated formation free energies.
- Worked instantiation: see the study guide's worked example ($\ce{N2O4<=>2NO2}$, $\Delta G^\circ=2.8$ kJ/mol, $K_p=0.323$).

### Inverse — $\Delta G^\circ$ from K [anchor: dg-from-k]

- **Type:** workout
- **Count:** 1

- Variables & ranges: a given equilibrium constant, find $\Delta G^\circ$.
- Constraint: correct sign handling in $\Delta G^\circ=-RT\ln K$.
- Contexts: any reaction with a known $K$.
- Worked instantiation: a reaction has $K=4.2\times10^{-3}$ at 298 K; find $\Delta G^\circ$ and state whether it is positive or negative before calculating.

### Conceptual — sign correspondence [anchor: sign-correspondence-k]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a general prompt about the $\Delta G^\circ$-K relationship.
- Constraint: explanation must state that $K>1 \Leftrightarrow \Delta G^\circ<0$ and vice versa.
- Contexts: any $\Delta G^\circ$-K pair.
- Worked instantiation: "Without calculating, would you expect $K>1$ or $K<1$ for a reaction with $\Delta G^\circ=-45$ kJ/mol?" → $K>1$. A negative $\Delta G^\circ$ always corresponds to $K>1$ (product-favored at equilibrium), since $\Delta G^\circ=-RT\ln K$ requires $\ln K>0$ when $\Delta G^\circ<0$.

### Error analysis: dropped minus sign [anchor: error-dropped-minus-sign]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who drops or mishandles the negative sign in $\Delta G^\circ=-RT\ln K$.
- Constraint: correction must restate the correct sign relationship.
- Contexts: any $\Delta G^\circ$-K calculation.
- Worked instantiation: "A student calculates $\Delta G^\circ=+RT\ln K$ (forgetting the negative sign) for a reaction with $K=10$, getting a positive $\Delta G^\circ$. What's wrong, and what should the sign be?" → The correct relationship is $\Delta G^\circ=-RT\ln K$. Since $K=10>1$, $\ln K>0$, so $\Delta G^\circ$ should be *negative*. The student's dropped sign gives the opposite (and qualitatively wrong) conclusion.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | 2 $\Delta G^\circ$-to-K (or K-to-$\Delta G^\circ$) calculations, each with a qualitative sign check first. |
| Group discussion | Analyze | Debate why a very large K (like for a strong acid's ionization) implies a very negative $\Delta G^\circ$. |
| Quiz | Apply | One $\Delta G^\circ$-K conversion, either direction. |
| Exam | Analyze | Require the qualitative prediction explicitly before the numeric answer for partial credit. |
| Project/activity | Evaluate | Research a real reaction's measured K and calculate its $\Delta G^\circ$, connecting to Ch. 14. |

## Calculate $\Delta G$ under non-standard conditions and predict reaction direction [objective: dg-nonstandard-direction]

**Cognitive level:** apply

#### Target understanding

A student can calculate $\Delta G=\Delta G^\circ+RT\ln Q$ given non-standard concentrations or pressures, and can predict reaction direction from the sign of the resulting $\Delta G$, connecting directly to Chapter 14's $Q$-vs-$K$ framework.

#### Question guides

### Forward — $\Delta G$ from given pressures [anchor: dg-from-pressures]

- **Type:** workout
- **Count:** 1

- Variables & ranges: a reaction with known $\Delta G^\circ$ and given non-standard partial pressures.
- Constraint: correct construction of $Q$ from the given pressures before substituting into the $\Delta G$ equation.
- Contexts: any gas-phase reaction with non-equilibrium pressures given.
- Worked instantiation: see the study guide's worked example ($\ce{2NH3->3H2+N2}$, $\Delta G=32.5$ kJ/mol).

### Conceptual — $\Delta G^\circ$ vs. $\Delta G$ [anchor: conceptual-dg-standard-vs-dg]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a prompt distinguishing the two symbols.
- Constraint: explanation must state $\Delta G^\circ$ is fixed while $\Delta G$ depends on current Q.
- Contexts: any reaction over the course of its progress toward equilibrium.
- Worked instantiation: "As a reaction proceeds toward equilibrium, does $\Delta G^\circ$ change? Does $\Delta G$ change?" → $\Delta G^\circ$ is a fixed constant for a given reaction and temperature; it never changes during the reaction. $\Delta G$ does change, because it depends on $Q$, which changes continuously as reactant and product concentrations shift toward their equilibrium values. $\Delta G$ approaches zero as the reaction approaches equilibrium.

### Predict-the-effect: direction from $\Delta G$ sign [anchor: predict-direction-from-dg]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a calculated $\Delta G$ value (positive or negative).
- Constraint: prediction must connect the sign of $\Delta G$ directly to reaction direction, mirroring Chapter 14's Q-vs-K rule.
- Contexts: any non-standard-condition $\Delta G$ calculation.
- Worked instantiation: "A calculated $\Delta G$ for a reaction is −12 kJ/mol under the given conditions. Which direction does the reaction proceed?" → Forward (left to right). A negative $\Delta G$ means the reaction is spontaneous in the forward direction under these specific conditions, equivalent to saying $Q<K$.

### Error analysis: $\Delta G^\circ$ in place of $\Delta G$ [anchor: error-dg-standard-for-dg]

- **Type:** short-answer
- **Count:** 1

- Variables & ranges: a student who uses $\Delta G^\circ$ in place of $\Delta G$ (or vice versa) when predicting direction under non-standard conditions.
- Constraint: correction must state that direction under specific, given (non-standard) conditions requires $\Delta G$, not $\Delta G^\circ$.
- Contexts: any problem giving specific non-standard concentrations/pressures.
- Worked instantiation: "A student is given specific non-standard pressures and uses the sign of $\Delta G^\circ$ (not $\Delta G$) to predict reaction direction. Why is this incorrect?" → $\Delta G^\circ$ only describes spontaneity under standard-state conditions (all species at 1 atm or 1 M). To predict direction under the actual, given non-standard conditions, the reaction quotient Q for those specific conditions must be incorporated via $\Delta G=\Delta G^\circ+RT\ln Q$, and the sign of that $\Delta G$ (not $\Delta G^\circ$) determines the true direction.

#### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | 2 $\Delta G$-under-non-standard-conditions calculations, each requiring a direction prediction. |
| Group discussion | Analyze | Debate why $\Delta G$ approaches zero as a reaction nears equilibrium. |
| Quiz | Apply | One $\Delta G$ calculation with given non-standard pressures/concentrations. |
| Exam | Analyze | Require distinguishing when $\Delta G^\circ$ alone suffices (standard conditions) vs. when $\Delta G$ is needed (non-standard). |
| Project/activity | Evaluate | Model how $\Delta G$ changes over the course of a reaction as Q evolves from its initial value toward K. |

## Rubric Themes for Chapter 17

| Evidence of mastery | What to look for |
|---|---|
| $\Delta S$ sign predicted from the two explicit rules | Student references phase change and/or gas-mole-count change explicitly, not vague intuition. |
| $\Delta G^\circ$ and $\Delta G$ kept visually and conceptually distinct | Student never uses one symbol's value or meaning in place of the other. |
| Transition temperature solved by isolating T first | Student rearranges $\Delta G=\Delta H-T\Delta S=0$ to $T=\Delta H/\Delta S$ before substituting numbers. |
| Qualitative K-vs-1 prediction made before calculating | Student states whether K should be greater or less than 1 from the sign of $\Delta G^\circ$, then verifies the numeric answer matches. |
| Second law applied to the universe, not just the system | Student correctly explains system-entropy-decreasing spontaneous processes via the surroundings' larger entropy increase. |
| $\Delta G$-Q relationship connected to Chapter 14 | Student explicitly ties Δ G = $\Delta G^\circ$ + RT ln Q back to the Q-vs-K reaction-direction rule from Chapter 14. |
