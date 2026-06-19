# Hollow-Channel Canted Fin Architecture

*This document is licensed under [CC BY 4.0](../LICENSE-CC-BY-4.0).*

Originator: Charles Walter Dowd Jr. / OpenSourcePatents LLC. Published as defensive prior art.

## Field

Passive stabilization and instrumentation of unguided and lightly guided flight bodies, including model and amateur rockets, unguided sounding rockets and atmospheric darts, and unmanned aerial vehicle stabilizing surfaces.

## Background

Aft fin sets provide static stability by placing the center of pressure behind the center of gravity, and canted fins induce an axial roll moment that spins the body, both well established. What is disclosed here is the integration of a velocity-dependent acoustic function into that same fin geometry: the fins carry hollow channels open to the airflow, so they act as flow-excited resonators and emit a tone whose fundamental frequency varies with flight speed, with no onboard electronics or power.

## Coupled mechanism

A conventional aft fin set provides static stability by moving the center of pressure behind the center of gravity; canting the fins induces an axial roll moment that spins the body, per standard Barrowman roll theory. The disclosed addition is that each fin carries one or more hollow internal channels open to the airflow, so the same surfaces that stabilize and spin the body also act as flow-excited acoustic resonators. As airspeed changes, the frequency content of the channel's flow excitation changes, producing a tone whose fundamental tracks flight velocity. Static stability, supplementary spin, and the velocity-dependent tone are thus all consequences of one canted hollow-channel fin geometry, and each is independently tunable: stability by fin planform area and longitudinal position relative to the center of gravity, spin by cant angle and planform, and acoustic behavior by channel cross-section, length, count, and termination.

## Disclosed embodiments

1. A fin-stabilized flight body with a plurality of canted fins disposed about the aft portion, each fin having at least one hollow internal channel open to airflow, where the fins place the center of pressure aft of the center of gravity for static stability, the cant induces an axial rolling moment providing supplementary spin, and airflow associated with the channels generates an acoustic tone whose fundamental frequency varies with flight velocity, such that all three functions arise in whole or in part from the common canted-fin hollow-channel geometry.

2. The body of embodiment 1 in which the fundamental frequency increases monotonically with increasing flight velocity over a range of subsonic velocities, providing a passive velocity indication, PROVIDED the channel is dimensioned so that its acoustic resonance band lies outside the vortex-shedding frequency range across the intended readout band, so that vortex shedding remains the controlling mechanism and the frequency-velocity relation does not flatten through resonance lock-in. (Whether this condition holds across the full operating range is an open empirical item; see Boundary of Validity.)

3. The channel configured as an open-open tube, an open-closed tube, or a flow-excited cavity, dimensioned to produce a fundamental tone in an audible or instrument-detectable band over the intended velocity range.

4. Three to six fins canted between approximately 0.5 and 15 degrees relative to the body axis.

5. A channel cross-sectional dimension between approximately 3 and 8 millimeters and length between approximately 10 and 30 millimeters.

6. A configuration in which static stability is governed substantially by fin planform area and longitudinal position, and acoustic behavior substantially by channel cross-section, length, count, and termination, so that the stabilization and acoustic functions are independently tunable while arising from the common structure.

7. The body configured as a model or amateur rocket, fins integrally formed in a fin-can or individually attached, with a static stability margin of approximately 1.0 to 2.5 calibers.

8. The body configured as an unguided sounding rocket or atmospheric research dart. A static stability margin of approximately 2.0 to 4.0 calibers is disclosed and supported by the Barrowman component-buildup method for the subsonic regime below approximately Mach 0.85 and for the established supersonic regime above approximately Mach 1.05. Across the transonic interval of approximately Mach 0.85 to 1.05 the center of pressure of a slender finned body migrates non-monotonically, as documented by measured ARCAS data in NASA TN D-4013, and is not predicted by the component-buildup method used here; the stability margin in that interval is therefore not asserted and is reserved for resolution by a mechanistic transonic (CFD) model.

9. The body configured as an educational demonstration apparatus by which the relationship between flight velocity and acoustic frequency is made audible.

10. The body configured as a stabilizing surface or recovery drogue for an unmanned aerial vehicle.

11. The body configured as a control-augmented system at neutral, low, or negative static stability margin, where the hollow-channel acoustic mechanism provides passive velocity indication independent of the active control system.

12. A method of providing passive velocity indication, comprising: providing the canted hollow-channel fins; placing the center of pressure aft of the center of gravity through fin planform and position; allowing the cant to induce axial spin per Barrowman roll-moment theory; and allowing channel airflow to generate a tone whose fundamental frequency varies with flight velocity through coupling of vortex shedding with channel resonance.

13. The method of embodiment 12 further comprising capturing the tone with a microphone and determining flight velocity from the measured fundamental frequency via the Strouhal relationship for the channel geometry, optionally with a Doppler correction for relative motion between body and microphone.

14. Any of the above in which the body and its canted hollow-channel fins are manufactured as a single integrated part by molding, additive manufacturing, or machining.

## Validation Status

| Element | Status |
| --- | --- |
| Subsonic static stability | Supported. Barrowman component-buildup is valid in this regime and is the basis for the disclosed subsonic margins. |
| Supersonic static stability (above ~Mach 1.05) | Supported by established component-buildup methods. |
| Transonic static stability (~Mach 0.85 to 1.05) | OPEN. Not predicted by the method used here; requires CFD. See Boundary of Validity. |
| Supplementary spin from cant | Sound. Standard Barrowman roll-moment theory. |
| Acoustic tone generation | Sound in mechanism. Flow-excited channel resonance is well established. |
| Monotonic velocity-to-frequency readout | OPEN. Threatened by resonance lock-in; needs bench or wind-tunnel confirmation. See Boundary of Validity. |

## Boundary of Validity

This section states where the method stops. It is the deliverable, not a disclaimer.

Open item 1, aerodynamic. The forward dip in center of pressure through the transonic region (approximately Mach 0.85 to 1.05) cannot be reproduced by the Barrowman component-buildup method, nor by any monotone interpolation between a subsonic anchor and a supersonic anchor, because a monotone function cannot have an interior minimum. Measured ARCAS data, flat near 76 percent of body length subsonic, dipping forward to roughly 71 percent near Mach 0.9, then climbing to roughly 86 percent by Mach 1.2 (NASA TN D-4013), shows exactly such an interior minimum. Resolving transonic stability for the sounding-rocket embodiment therefore requires a mechanistic transonic model (CFD). Until that exists, transonic stability is undisclosed, not merely unstated. This is the same limit established in the OpenSourcePatents CrossMach project: https://github.com/OpenSourcePatents/CrossMach

Open item 2, acoustic. The monotonic velocity-to-frequency readout (embodiment 2), which is the central instrumentation function, is threatened by resonance lock-in: when channel resonance and vortex shedding couple, the emitted frequency can stay pinned across a band of airspeeds instead of tracking speed, flattening the readout. The disclosed detuning rule, placing the channel resonance band outside the shedding band across the operating range so shedding stays dominant, is correct in principle but unproven in practice. Whether lock-in is genuinely suppressed across the full intended velocity range for a given channel geometry is an empirical question that requires bench or wind-tunnel measurement of the frequency-velocity curve. Without that data the readout is a design target with a stated mechanism, not a validated property.

These two open items live in unrelated physical domains, one a center-of-pressure (stability) question and one an acoustic (frequency) question, and neither resolves the other.
