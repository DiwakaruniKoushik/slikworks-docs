# FMEDA: Necessities and SafeLink's Solution

# Understanding FMEDA

## What

>FMEDA is the actual work of combining the information from the component database with the requirements of a safety standard like IEC 61508 to make a product that is safe and reliable. It's a bottom-up approach that looks at the component level to analyze failure rates and modes then maps them back to device failure modes.

### More high-level definition
FMEDA is a process that is used to analyze the failure modes of a system, including its components, to identify the potential causes of failures and the effects that these failures could have on the system.

The process involves examining 3 major components of the system to identify potential failure modes:
1. The design of the system
2. The components that make up the system
3. The operating environment of the system


### More technical definition
Failure Modes, Effects, and Diagnostic Analysis (FMEDA) is a systematic process to identify failure rates, failure modes, diagnostic capability, and useful life in each component of a system. This technique considers:

* All components of a design
* The functionality of each component
* The failure modes of each component
* The effect of each component failure mode on the product functionality
* The ability off any automatic diagnostics to detect the failure
* The design strength (i.e.: safety factors)
* The impact of any latent fault tests
* The operational profile (i.e.: environmental stress factors)

## Why

At its core, FMEDA is used to identify potential failure modes and their effects so that engineers can address the risks and ensure that the systems operate safely.

When a component database is calibrated with field failure data that is _reasonably accurate_, the method can predict
* Device failure rate per failure mode
* Useful life
* Automatic diagnostic effectiveness
* Latent fault test effectiveness for a given application

In other words, its purpose is:
* To provide device/element level failure rates as a function of each failure mode.
* To measure the effectiveness of automatic diagnostic functions
* To use quantitative reliability analysis to make deesign decisions in multiple failure mode situations
* To show that resulting designs were better than alternatives
* To show that hardware designs meet the requirements of functional safety standards (such as IEC 61508)

>FMEDA can be done for both electrical and mechanical components. However, the IEC 61508 standard is usually associated with electrical and electronic systems.

In industry, this analysis has provided more accurate predictions for the above points compared to others.

## How

>* Input: FMEA of device, hardware architecture, component schematics, BOM, and component specifications
>* Output: Reliability, availability, and probability of failure of a design. KPIs include:
>   * Safe/dangerious failure rates
>   * Diagnostic coverage
>   * Useful life
>   * Proof test coverage

* Currently, this is done mostly manually through Excel sheets or using software like Medini.
* FMEDA is usually performed after hardware design and component selection are finalized but before building a physical prototype
* **FMEA is a more general to FMEDA**. Note that FMEDA builds upon the foundation of a FMEA by taking the list of failure modes from the FMEA and adding a quantitative analysis of a system's ability to detect failure using its built-in diagnostics.

## Pain points
* Most safety engineers are not open to using new software that replaces old ways of doing this because safety is a critical part of engineering
* These processes take a very long time because of their intricate nature. However, much of it is less analysis and more "busy-work".
* There is a lot of guessing safety engineers have to do (i.e.: they may not know defaults, so they have to either ask others or guess/set the default component)

# SLIKWORKS FMEDA Tool

## What

A tool that automates FMEDA. 

**User's input:**
* Schematic
* Safety requirements
* Diagnostics/Safety mechanisms
* Mission profile

**Output:**
* Component name
* FIT
* Safety-related component to be considered in calculations?
* Failure mode
* Failure mode distribution
* Failure mode that has the potential to violate the safety goal in absence of safety mechanism?
* Safety mechanism(s) allowing to prevent the failure mode from violating the safety goal?
* Failure mode coverate w.r.t. violation of safety goal
* Residual or Single-Point Fault Failure Rate
* Failure mode that may lead to the violation of safety goal in combination with an independent failure of another component
* Detection means (Safety mechanism(s) allowing to prevent the failure mode from being latent)?
* Failure mode coverage with respect to latent failures
* Latent Multiple-Point Fault Falure Rate


### MVP
* Upload an architecture
  * LTSpice
  * PDF
* Upload FMEDA template
  * Excel
* Select a mission profile
  * Automotive - Motor Control
  * Automotive - Passenger Compartment
  * Custom (Manual user input)
* Select a database for reliability prediction standard
  * MVP mapping: IEC 62380
* Identify elements from the architecture and map it to elements in reliability prediction standard
  * MVP mapping: Resistors, Capacitors, Inductors Transistors
* Identify failure modes and its distribution based on reliability prediction standard
* Calculate their Failure In Time (FIT) from reliability prediction standard
* Predict Safety Mechanism
  * Single Point Safety Mechanism
  * Latent Fault Safety Mechanism
* Predict Diagnostic Coverage
  * Single Point Safety Mechanism
  * Latent Fault Safety Mechanism
* Display Metrics
  * Single Point Failure Metric
  * Latent Failure Metric
  * Total Failure Rate
  * Total Safety Relevant Failure Rate
  * Total Non-Safety Relevant Failure Rate

**Default columns to generate**
* Component name (From schematic)
* FIT (Calculated)
* Safety-related component to be considered in calculations? (Yes by default)
* Failure mode (Provided)
* Failure mode distribution (From failure mode)
* Failure mode that has the potential to violate the safety goal in absence of safety mechanism? (Reasoned)
* Safety mechanism(s) allowing to prevent the failure mode from violating the safety goal? (Reasoned)
* Failure mode coverate w.r.t. violation of safety goal (Reasoned)
* Residual or Single-Point Fault Failure Rate/FIT (Calculated)
* Failure mode that may lead to the violation of safety goal in combination with an independent failure of another component (Reasoned)
* Detection means (Safety mechanism(s) allowing to prevent the failure mode from being latent)? (Reasoned)
* Failure mode coverage with respect to latent failures (Reasoned)
* Latent Multiple-Point Fault Falure Rate/FIT (Calculated)

## Why

* To address the pain points described above.

## How


# Glossary
* Failure modes: Specific ways in which a component or a system can fail
  * A failure mode for a light bulb is not just that "it failed", but more specifically the nuance between "it burned out" vs. "the filament broke". Identifying these specific modes is a critical step in a safety analysis.
* Failure In Time (FIT): The number of failures to be expected in an operating time of $10^9$ years (1 billion years).
  * If something has a FIT of 1, that is not to say that the device has a lifetime of 1 billion years but rather if you have 1 million devices running for 1000 hours, you can expect one failure due to random hardware failure issues if the FIT is 1.


# Questions
* What is the difference between "Failure mode" and "Failure cause"?
  * Failure Mode is the "what" and a Failure Cause is the "why"
* What are the different kinds of FMEDA templates?
  * Every company has its own template.
  * Slikworks FMEDA has its default template. User must map between our default template and the company template. Default columns can be "smart populated", the others have to be done by the user.
* How is a Safety Mechanism defined?
  * A description of the diagnostic.
    * "Name of Diagnostic (e.g.: SM1): Description (e.g.: SM1 can detect an open-circuit error by monitoring XYZ)"
  * The effectiveness of SM must be reasoned (Low (60%), Medium (90%), High (99%), and None (0%) from ISO 26262) - Check what examples it gives from the ISO 26262 handbook
* If the user does not define a mission profile, then how can we provide a valid FMEDA?
  * 3 Mission Profiles
    * Automotive - Motor Control (Refer to Page 24 of IEC 62380)
    * Automotive - Passenger Compartment (Refer to Page 24 of IEC 62380)
    * Custom (All user input)
* What is $\Delta{T_j}$ (Mission profile-related)?
  * This will be provided by the LTSpice schematic or by the user

---

---

# Resources

## Mission profile parameters
* A mission profile has to be decomposed in several homogeneous working phases, on the basis of a typical year of use. The following phases are to be considered:
  * On/off working phases with various average outside temperatures seen by the equipment
  * Permanent-working phases with various average outside temperature swings seen by the equipment
  * Storage or dormant phases mode with various average outside temperature swings seen by the equipment
  
  For a reliability calculation, the time quantity which has to be taken into account on a field return coming from an equipment population, is therefore, the number of calendar hours of the einstalled population of this equipment, including working as well as storage or dormant hours.

### Necessary parameters to define the mission profile of equipment
* $(t_{ae})_i$ ($\degree{C}$): Average outside ambient temperature surrounding the equipment, during the ith phase of the mission profile
* $(t_{ac})_i$ ($\degree{C}$): Average ambient temperature of the PCB near the components, where the temperature gradient is cancelled (or one of the components considered as the most critical for reliability, during the ith phase of the mission profile)
* $\tau_i$: Annual ratio of times for the PCB, in permananent working mode with supply, and at the $(t_{ac})_i$ temperature
* $\tau_{on}$: Total annual ratio of time for the PCB, in permananent working mode with supply $(\tau_{on} = \sum_{i=1}^{y}{\tau_i})$
* $\tau_{off}$: Total annual ratio of time for the PCB, in non-working or storage/dormant modes ($\tau_{on} + \tau_{off} = 1$)
* $n_i$ ($\frac{cycles}{year}$): Annual number of thermal cycles seen by the components of the PCB, corresponding to the ith phase of the mission profile with an average swing $\Delta{T_i}$
* $\Delta{T_i}$ ($\frac{\degree{C}}{cycle}$): Average swing of the thermal variation seen by the components of the PCB, ccorresponding to the ith phase of the mission profile.
  * For an on/off phase the following relation exists: 
    $$\Delta{T_i} = \left[\frac{\Delta{T_j}}{3} + (t_{ac})_i\right] - (t_{ae})_i$$
    where $\Delta{T_j}$ is the junction temperature increase for an integrated circuit or a discrete device or surface temperature increase for a passive device. 

### Default Mission Profiles in Slikworks FMEDA

**Note:** Using Tables 8 and 11 (pages 23 and 24, respectively, of the IEC 62380) to create these Mission Profiles. For $t_{ae}$ values, assuming **Climate type** is **World-wide**.

| Parameter                       | Automotive - Motor Control   | Automotive - Passenger Compartment | Unit        |
| :------------------------------ | :--------------------------- | :--------------------------------- | :---------- |
| **Phase 1: 2 Night Starts**     |                              |                                    |             |
| $(t_{ae})_1$                    | 5                            | 5                                  | °C          |
| $(t_{ac})_1$                    | 32                           | 27                                 | °C          |
| $\tau_1$                        | 0.020                        | 0.006                              |             |
| $\tau_{on}$                     | 0.058                        | 0.058                              |             |
| $\tau_{off}$                    | 0.942                        | 0.942                              |             |
| $n_1$                           | 670                          | 670                                | cycles/year |
| $\Delta{T_1}$                   | $\frac{\Delta{T_j}}{3} + 55$ | $\frac{\Delta{T_j}}{3} + 30$       | °C/cycle    |
| **Phase 2: 4 Day-light Starts** |                              |                                    |             |
| $(t_{ae})_2$                    | 15                           | 15                                 | °C          |
| $(t_{ac})_2$                    | 60                           | 30                                 | °C          |
| $\tau_2$                        | 0.015                        | 0.046                              |             |
| $\tau_{on}$                     | 0.058                        | 0.058                              |             |
| $\tau_{off}$                    | 0.942                        | 0.942                              |             |
| $n_2$                           | 1340                         | 1340                               | cycles/year |
| $\Delta{T_2}$                   | $\frac{\Delta{T_j}}{3} + 45$ | $\frac{\Delta{T_j}}{3} + 20$       | °C/cycle    |
| **Phase 3: Dormant**            |                              |                                    |             |
| $(t_{ae})_3$                    | 14                           | 14                                 | °C          |
| $(t_{ac})_3$                    | 85                           | 85                                 | °C          |
| $\tau_3$                        | 0.023                        | 0.006                              |             |
| $\tau_{on}$                     | 0.058                        | 0.058                              |             |
| $\tau_{off}$                    | 0.942                        | 0.942                              |             |
| $n_3$                           | 30                           | 30                                 | cycles/year |
| $\Delta{T_3}$                   | 10                           | 10                                 | °C/cycle    |

## Sources
* https://en.wikipedia.org/wiki/Failure_modes,_effects,_and_diagnostic_analysis
* https://www.exida.com/blog/what-is-a-fmeda
* https://www.youtube.com/watch?v=tT1KXyovJTc
* https://ez.analog.com/ez-blogs/b/engineerzone-spotlight/posts/reliability-predictions-for-integrated-circuits
