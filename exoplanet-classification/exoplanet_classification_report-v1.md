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

# Part A: known astronomical types

Each planet has one **size class** and any number of **extra labels**. The thresholds are common conventions that I chose; the literature does not agree on a single set. (I could not open the Wikipedia category page you linked.)

## Size classes

Radius is used when measured, otherwise mass.

| Size class | Radius (Earth = 1) | Mass, if no radius (Earth = 1) | Planets |
|---|---|---|---|
| Sub-Earth | < 0.8 | < 0.5 | 87 |
| Earth-size | 0.8 to 1.25 | 0.5 to 2 | 500 |
| Super-Earth | 1.25 to 2 | (see next row) | 1,143 |
| Super-Earth or Mini-Neptune | not measured | 2 to 10 | 197 |
| Mini-Neptune | 2 to 4 | (see row above) | 1,908 |
| Neptune-to-Saturn | 4 to 8 | 10 to 50 | 571 |
| Gas giant | 8 or more | 50 or more | 2,063 |
| Unclassified | no data | no data | 7 |

A planet with a giant-sized radius but a measured mass below 30 Earths is filed under Neptune-to-Saturn, because it is puffed up and not a true giant.

Confidence is **high** (radius and mass both measured) for 1,621 planets, **medium** (one of them) for 4,803, and **low** (neither) for 52.

## Extra labels (a planet can have several)

| Label | Rule | Planets |
|---|---|---|
| Small planet | Radius < 2, or Earth-size or smaller by mass | 1,728 |
| Terrestrial (likely rocky) | Radius < 1.6 without a low density, or < 2 with rocky density, or mass < 2 | 1,190 |
| Neptune-like | Radius 3 to 8, or mass 10 to 50 | 1,017 |
| Ice giant analogue (candidate) | Radius 3 to 6 (or mass 10 to 50) and cold | 95 |
| Hot Jupiter | Gas giant, period < 10 days | 780 |
| Warm Jupiter | Gas giant, period 10 days or more, orbit < 1 au | 394 |
| Cold Jupiter | Gas giant, orbit 1 au or more | 884 |
| Ultra-hot Jupiter | Hot Jupiter at 2,200 K or more | 35 |
| Super-Jupiter | 2 Jupiter masses or more | 828 |
| Above 13 Jupiter masses | May be a brown dwarf rather than a planet | 148 |
| Wide-orbit giant | Orbit 10 au or more | 143 |
| Hot Neptune | Neptune-like, period < 10 days | 328 |
| Neptune-desert resident | Neptune-like, period < 3 days | 46 |
| Ultra-short-period | Period < 1 day | 167 |
| Lava world candidate | Likely rocky, 1,500 K or more | 144 |
| Mega-Earth | 10 Earth masses or more with rocky density | 46 |
| Iron-rich candidate | Much denser than an Earth-like mix | 22 |
| Super-puff candidate | Density below 0.3 g/cm³, mass < 30 | 34 |
| In habitable zone | Optimistic limits of Kopparapu et al. | 294 |
| Habitable-zone rocky candidate | In the zone and small (radius < 1.6 or mass < 5) | 38 |
| Eccentric orbit | Eccentricity above 0.3 | 413 |
| Multi-planet system | 2 or more known planets | 2,691 |
| Low-mass-star host | Star below 0.6 solar masses | 916 |
| Evolved-star host | Subgiant or giant star | 238 |
| Circumbinary | Orbits two stars | 53 |
| Directly imaged / Pulsar planet | By discovery method | 99 / 8 |
| Controversial | Flagged by the archive | 58 |

**Caveats**

- "Ice giant", "rocky" and "iron-rich" are statements about composition that this table cannot confirm.
- Only 4 of the 38 habitable-zone rocky candidates have both radius and mass measured (TRAPPIST-1 d, e, f and g). The label says nothing about atmosphere or water.
- For stars cooler than 2,600 K, I applied the habitable-zone limits for 2,600 K, which is an extrapolation.
- Ocean, carbon and diamond planets are not labelled, because these data cannot identify them.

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

| Size class | G1 | G2 | G3 | G4 | G5 | G6 | G7 |
|---|---|---|---|---|---|---|---|
| Sub-Earth and Earth-size | 393 | 67 | 119 | 0 | 0 | 8 | 0 |
| Super-Earth, Mini-Neptune or either | 2,613 | 314 | 277 | 0 | 0 | 41 | 3 |
| Neptune-to-Saturn | 263 | 191 | 19 | 6 | 23 | 67 | 2 |
| Gas giant | 66 | 45 | 1 | 781 | 824 | 229 | 117 |

The data support a split among giants by orbit and environment, much like hot against cold Jupiters. Among small planets, the host star separates groups more than the usual size boundaries do.

# Using the CSV

- `A_size_class`, `A_class_basis`, `A_confidence`: the size class and what it rests on.
- `A_all_labels`: all labels, separated by semicolons. Filter with "contains".
- `B_group`, `B_group_name`, `B_membership_prob`: the data-driven group. Below 0.6 (550 planets) is borderline. A high probability means a good fit to this model, not certainty that the group exists in nature.
