# Exoplanet classification report

**Data:** NASA Exoplanet Archive, Planetary Systems Composite Parameters, exported 7 December 2026. It holds 6,476 planets.
**Per-planet results:** `exoplanets_classified.csv`. **Plot of Part B:** `data_driven_groups.png`.

## Read this first: much of the table is estimated

| Quantity | Planets with a usable measurement |
|---|---|
| Radius | 4,874 |
| Mass or m sin i | 3,171 |
| Both | 1,621 |

The archive fills many gaps by calculating radius from mass, or mass from radius. Classifying or clustering on those values would mostly rediscover the formula behind them. I treated estimated values and one-sided limits as missing wherever a real measurement could be used instead. The `radius_earth` and `mass_earth` columns in the CSV still show the catalog values, with `radius_measured` and `mass_measured` flags beside them.

# Part A: common classes

Each planet has exactly one **class**, plus **flags** and other labels. The thresholds are my own choices from common conventions. "Ice giant" and "Terrestrial" describe size groups here; composition is not confirmed.

## Classes

Radius is used when measured, otherwise mass. Radius and mass are in Earth units.

| Class | Rule | Planets |
|---|---|---|
| Terrestrial - Small rocky planet | Radius < 0.8 (mass < 0.5) | 87 |
| Terrestrial - Earth-size | Radius 0.8 to 1.25 (mass 0.5 to 2) | 503 |
| Terrestrial - Super-Earth | Radius 1.25 to 2 | 1,206 |
| Ice giant - Mini-Neptune | Radius 2 to 4 | 2,042 |
| Ice giant - Neptune-size | Radius 4 to 8 (mass 10 to 50) | 572 |
| Gas giant - Jupiter-size | Radius 8 or more (mass 50 or more), not in the two rows below | 824 |
| Gas giant - Hot Jupiter | Giant with period < 10 days and below 13 Jupiter masses | 768 |
| Gas giant - Massive companion | 4 Jupiter masses or more (13 or more if period < 10 days) | 474 |

A giant-sized planet with a measured mass below 30 Earths is filed under Neptune-size. For "Massive companion", a cut at 2 Jupiter masses would give 690 planets and one at 13 would give 148.

## Planets that were previously undecided

- **197 "Super-Earth or Mini-Neptune":** each was compared with the 25 most similar planets (mass, starlight, star mass) that have both radius and mass measured. This gave 63 Super-Earths and 134 Mini-Neptunes. In cross-validation the method was right 79% of the time (60% for always guessing the commoner class), so about 1 in 5 may be wrong.
- **7 "Unclassified":** assigned by hand, all with low confidence. KIC 10001893 b, c and d are Earth-size (discovery authors' estimate, disputed). LkCa 15 b and c and MWC 758 c are Jupiter-size (imaged protoplanet claims; I know the LkCa 15 ones to be disputed). TOI-1634 c is Neptune-size (I estimated about 16 Earth masses minimum from its published radial-velocity signal).

Confidence is **high** for 1,621 planets, **medium** for 4,607 and **low** for 248.

## Flags

| Flag | Rule | Planets |
|---|---|---|
| Rogue planet | No host star | 0 |
| Circumbinary planet | Archive flag | 53 |
| Pulsar planet | Found by pulsar timing | 8 |
| Water world candidate | Mass 1 to 10 and radius < 3, both measured (mass to within a third), size matching 25 to 100% water, below 1,000 K | 61 |
| Lava world candidate | Terrestrial class at 1,500 K or more | 193 |
| Carbon planet candidate | Named cases from the literature | 3 |
| Super-puff | Density below 0.3 g/cm³, mass < 30, both measured | 34 |
| Potentially habitable (Earth-size) | Earth-size class and in the optimistic habitable zone | 17 |

- **Rogue planets:** this table lists planets with host stars, so it contains none.
- **Water worlds:** a rocky planet with a thin hydrogen atmosphere can have the same mass and radius, so these are candidates only.
- **Carbon planets:** PSR J2322-2650 b has a carbon-rich atmosphere observed with JWST. PSR J1719-1438 b is the proposed "diamond planet". 55 Cnc e was proposed as carbon-rich, but that is doubtful. The two pulsar objects are filed as Hot Jupiters by mass and period, although they are probably remnants of stripped stars.
- **Potentially habitable:** GJ 1002 b and c, GJ 1061 c and d, Kepler-1649 c, Kepler-186 f, Kepler-438 b, Proxima Cen b, Ross 128 b, TOI-700 d and e, TRAPPIST-1 e, f and g, Teegarden's Star b and c, and Wolf 1069 b. This says nothing about atmosphere or water. Many have only a minimum mass, and stars below 2,600 K use extrapolated zone limits.

# Part B: groups derived from the data

## Method

I fitted a Gaussian mixture model, which looks for overlapping clouds of similar planets, to six quantities: orbital period, radius, mass, starlight received, host-star mass and host-star metallicity. All except metallicity were log-scaled. Missing and estimated values were left out for that planet rather than filled in beforehand.

No human type labels or thresholds went into the fit. It is still not free of judgment: I chose the six inputs and the number of groups, and I named the groups afterwards.

I chose **7 groups**. Fit kept improving slowly up to the largest number scored (10), but 7 gave nearly identical results across random restarts, while 8 to 10 did not.

## The groups

Values are medians. Radius and mass medians use measured values only.

| Group | Planets | Period (days) | Radius | Mass | Starlight (Earth = 1) | Star mass (Sun = 1) | In multi-planet systems |
|---|---|---|---|---|---|---|---|
| G1 Close-in small planets | 3,335 | 12 | 2.2 | 10 | 86 | 0.95 | 50% |
| G2 Low-density intermediate planets | 617 | 6 | 2.9 | 14 | 81 | 0.77 | 45% |
| G3 Small planets of low-mass stars | 417 | 7 | 1.5 | 4 | 5 | 0.38 | 58% |
| G4 Isolated irradiated giants | 787 | 3.6 | 13.5 | 293 | 669 | 1.09 | 6% |
| G5 Long-period massive giants | 850 | 964 | 10.9 | 836 | 0.7 | 1.08 | 43% |
| G6 Sparsely characterised long-period planets | 345 | 1,350 | few data | 170 | 45 | 0.49 | 17% |
| G7 Wide-orbit young massive companions | 125 | 43,600 | 13 | 4,130 | 0.0001 | 0.47 | 17% |

**G1, Close-in small planets.** The bulk of the catalog: small planets on tight orbits around roughly Sun-like stars, often with siblings. Examples: Kepler-122 f, Kepler-349 b.

**G2, Low-density intermediate planets.** Similar orbits to G1 but with a much wider spread of sizes, lower typical density (1.6 against 3.5 g/cm³) and slightly metal-poor stars. This is the fuzziest group: only 36% of members are assigned with at least 80% probability. Treat it as a halo of unusual cases around G1.

**G3, Small planets of low-mass stars.** Small, fairly dense planets around small stars. Their orbits are short, yet they receive little starlight. Examples: YZ Cet d, Gliese 12 b.

**G4, Isolated irradiated giants.** Large, low-density, strongly irradiated planets that rarely have known companions. This is the cleanest group (92% assigned with at least 80% probability). Examples: WASP-78 b, WASP-46 b.

**G5, Long-period massive giants.** Massive planets on long, often elongated orbits, mostly found by radial velocity. Examples: HD 80606 b, HD 12661 b.

**G6, Sparsely characterised long-period planets.** Mostly microlensing finds (59%) plus some radial-velocity planets. They share sparse information more than clear physics. I would not call this a natural type.

**G7, Wide-orbit young massive companions.** Very massive objects very far from their stars, often directly imaged while still young (median star age about 0.06 billion years). Some may have formed more like small stars than like planets.

## What seems real, and what does not

- **G4 stands out most clearly.** The number of planets in a system was not an input, yet only 6% of G4 has a known companion, against about half of G1 and G3. This independently supports it as a distinct population, although detection limits also affect that number.
- **Small planets form a continuum.** The model did not split them into super-Earths and mini-Neptunes. The measured radii show only a shallow dip near 1.7 to 1.9 Earth radii (the "radius valley").
- **Detection method shapes the map.** Transit surveys favor close-in planets, radial velocity favors massive ones, and imaging favors young, wide ones. Gaps between groups may be gaps in what we can see.
- **Robustness varies.** Agreement with the main result is scored from 0 (chance) to 1 (identical). Random restarts scored 0.98 to 1.00 and refits on 80% of the planets 0.69 to 0.99. Removing the two host-star inputs gave 0.77, and removing starlight gave 0.59. The exact borders depend on what is fed in.

## How Part B compares with Part A

| Class | G1 | G2 | G3 | G4 | G5 | G6 | G7 |
|---|---|---|---|---|---|---|---|
| Terrestrial (all three) | 1,346 | 160 | 262 | 0 | 0 | 25 | 3 |
| Ice giant - Mini-Neptune | 1,660 | 221 | 134 | 0 | 0 | 24 | 3 |
| Ice giant - Neptune-size | 263 | 191 | 20 | 6 | 23 | 67 | 2 |
| Gas giant - Jupiter-size | 57 | 25 | 1 | 38 | 522 | 177 | 4 |
| Gas giant - Hot Jupiter | 9 | 20 | 0 | 732 | 0 | 0 | 7 |
| Gas giant - Massive companion | 0 | 0 | 0 | 11 | 305 | 52 | 106 |

The data support a split among giants by orbit and environment, much like hot against cold Jupiters. Among small planets, the host star separates groups more than the usual size boundaries do.

# Using the CSV

- `A_class`, `A_class_basis`, `A_confidence`: the class and what it rests on.
- `prob_super_earth_if_estimated`: the estimate for the 197 formerly undecided planets.
- Columns starting `flag_`: True or False for each flag; `carbon_note` explains the carbon cases.
- `A_all_labels`: all labels, separated by semicolons. Filter with "contains".
- `B_group`, `B_group_name`, `B_membership_prob`: the data-driven group. Below 0.6 (550 planets) is borderline. A high probability means a good fit to this model, not certainty that the group exists in nature.
