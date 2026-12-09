---
sidebar_position: 2
---
# What's new in Consteel 20?

Consteel 20 brings new calculation methods, stability checks and more flexible modeling options, and it takes the first steps toward the **second-generation (2G) Eurocodes**. As the final 2G standards and most National Annexes are not yet available, the transition is planned over two releases: Consteel 20 lays the groundwork and introduces the first 2G EN 1990 and EN 1993 functions in BETA, while full implementation is planned for Consteel 21.

## 2G EUROCODES (BETA)

:::info
The 2G Eurocode functions are available as BETA until full analysis and design support is complete.
:::

- **Optimized EC3 design** – the standard design functions have been refactored for the new EC3 calculations and now run in parallel for faster checks.
- **Automated buckling mode classification** – a new post-process separates sway and non-sway modes, then classifies the non-sway modes (flexural, torsional, flexural-torsional, lateral-torsional) and links them to the relevant 2G EN 1993-1-1 buckling curves.
- **Non-uniform reduction factors** – the reduction factor along a member is derived from the actual buckling mode shape, offering an alternative to the General Method with results close to GNIA.
- **Elastic-plastic cross-section resistance** – semi-compact sections just beyond the Class 2 limits can be designed according to EN 1993-1-1 Annex B.
- **Updated load combinations** – automatic combination generation supports the 2G consequence classes CC1, CC2 and CC3.

For details, see [Standard design](../manual/9_0_standard-design/index.mdx).

![Non-uniform reduction factor](img/cs20-non-uniform-reduction-factor.png)


## NEW ANALYSIS AND DESIGN CAPABILITIES

#### Consistent analysis of model portions

Each load combination can now use only selected members or model parts, while the results remain linked to the global model. Typical uses are generating imperfection shapes for bracing systems, simplified construction-stage analysis with temporary supports, and excluding purlins or sheeting from fire combinations. See [Analysis settings](../manual/8_0_structural-analysis/8_3_analysis-settings.md).

![Consistent analysis of model portions](img/cs20-model-portions.png)


#### TRUSS finite element

The new **TRUSS element** handles trusses and bracings with many low-eigenvalue modes without the need to define model portions. For pinned-pinned members it provides analytical flexural buckling verification according to EN 1993-1-1 as an alternative to the General Method. See [Finite elements](../manual/8_0_structural-analysis/8_1_finite-elements.md).

#### Stability of solid round bars

Solid round bars, previously limited to tension, can now be verified for stability according to EN 1993-1-1.

#### Reaction force envelopes

Envelope diagrams show the extreme support reactions across load combinations, making foundation sizing easier. See [Analysis results](../manual/8_0_structural-analysis/8_5_analysis-results.md#envelope-figures).

![Reaction force envelopes](img/cs20-reaction-force-envelope.png)


## PARAMETRIC MODELING AND DESCRIPT LIBRARY

The **Project Center** offers new parametric configurations for photovoltaic support structures, cold-formed steel trusses and cold-formed wall panels. New scripts in the **Descript library** cover:

- end-wall parapets with load-bearing and slotted sliding connections,
- flange braces between main beams and purlins,
- crane runway brackets,
- member and surface extrusion for preparing FALCON wind simulations,
- snow loads on multi-span roofs (EN 1991-1-3, 5.3.4),
- wind loads on duo-pitch canopy roofs (EN 1991-1-4, 7.3).

## INTEROPERABILITY AND WORKFLOW

- **Smart Link** keeps rotated cross-sections and the eccentricity direction of members during data transfer.
- **French user interface** is now available.
- **Integrations** are updated for IDEA StatiCa Connection 26 and Tekla Structures 2026.
- **Smaller improvements:** more detailed analysis error messages, a new predefined zz,w-type support, safeguards against unintended duplicates when copying, and online user administration with subscription details in the personal account.