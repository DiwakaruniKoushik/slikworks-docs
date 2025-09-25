# MVP Dev Spec

Each FMEDA consists of

### Name of FMEDA

### Description of FMEDA (Optional)

### Schematic of the Circuit Diagram
* Parse schematic components from
    * LTSpice
    * PDF
* Map the following components from the Reliability Prediction Standard
    * Transistors
    * Capacitors
    * Resistors
    * Inductors

#### Specific implementations
* Chapter 8: Diodes and thyristors, transistors, optocouplers
    >Note: Evaluate the junction temperature of diodes and transistors
    <!-- * Lower power diodes
    * Power diodes -->
    * [Default] Low power transistors
    * Power transistors
    <!-- * Optocouplers -->
* Chapter 10: Capacitors and thermistors (ntc)
    * [Default] Fixed plastic, paper, dielectric capacitors - Radio interference suppression capacitors (plastic, paper)
    * Fixed ceramic dielectric capacitors - Defined temperature coefficient - Class I
    * Fixed ceramic dielectric capacitors - Non defined temperature coefficient - Class II - Radio interference supression capacitors (Ceramic, class II)
    * Tantalum capacitors, solid electrolyte
    * Aluminum, non-solid electrolyte capactiros - Life expectancy
    * Aluminum electrolytic capacitor, solid electrolyte
    * Aluminum electrolytic capacitor, polymer electrolyte
    * Variable ceramic capacitors, disks (Dielectric ceramic)
    <!-- * Thermistors with negative temperature coefficient -->
* Chapter 11: Resistors and potentiometers
    * [Default] Fixed, low dissipation film resistors - High stability (rs), general purpose (rc), "minimelf"
    * Hot molded carbon composition, fixed resistors
    * Fixed, high dissipation film resistors
    * Low dissipation wirewound resistors
    * High dissipation wirewound resistors
    * Fixed, low dissipation surface mounting resistors and resistive array
    <!-- * Non wirewound cermet potentiometer (one or several turn) -->
* [Default] Chapter 12: Inductors and transformers
* For each component of the chapters above, implement their FIT formula.
    * Chapter 7.3.1 consists of the General form of the model for an active device (i.e.: IC)

### Description of Schematic
User must describe the circuit diagram. Notably: 
- Functionality of circuit
- Inputs of the circuit
- Outputs of the circuit

### Columns to generate

There are 2 types of columns:
* **Default Columns:** Columns that will be populated by Slikworks FMEDA. These are:
    * Component Name
        * From schematic
    * Component Type
        * Platform-supported mappings:
            * Transistor
                * Low power transistor
                * Power transistor
            * Capacitor
                * Fixed plastic, paper, dielectric capacitors - Radio interference suppression capacitors (plastic, paper)
                * Fixed ceramic dielectric capacitors - Defined temperature coefficient - Class I
                * Fixed ceramic dielectric capacitors - Non defined temperature coefficient - Class II - Radio interference supression capacitors (Ceramic, class II)
                * Tantalum capacitors, solid electrolyte
                * Aluminum, non-solid electrolyte capactiros - Life expectancy
                * Aluminum electrolytic capacitor, solid electrolyte
                * Aluminum electrolytic capacitor, polymer electrolyte
                * Variable ceramic capacitors, disks (Dielectric ceramic)
            * Resistor
                * Fixed, low dissipation film resistors - High stability (rs), general purpose (rc), "minimelf"
                * Hot molded carbon composition, fixed resistors
                * Fixed, high dissipation film resistors
                * Low dissipation wirewound resistors
                * High dissipation wirewound resistors
                * Fixed, low dissipation surface mounting resistors and resistive array
            * Inductor
        * Specified by the user
    * Failure rate/FIT
        * If platform-supported mapping, then it is calculated deterministically
        * If `Component Type` was specified by the user, then given by user
    * Safety-related component to be considered in calculations?
        * `True` by default 
    * Failure mode
        * If platform-supported mapping, then it is found using Look-Up Table (LUT)
        * If `Component Type` was specified by the user, then given by user
    * Failure mode distribution
        * If platform-supported mapping, then it is found using Look-Up Table (LUT)
        * If `Component Type` was specified by the user, then given by user
    * Failure cause
        * Reasoned using AI
    * Failure mode has the potential to violate the safety goal in absence of safety mechanisms
        * `True` by default 
    * Effect of Failure Mode
        * Reasoned using AI using the Component Name + Component Type + Failure Mode + Failure Cause + Description of the FMEDA project
    * Safety mechanism allowing to prevent the failure mode from violating the safety goal
        * Reasoned using AI. Just select 1.
    * Failure mode coverage w.r.t. violation of safety goal
        * Reasoned using AI. Must be 0%, 60%, 90%, 99% based on ISO 26262
    * Residual or Single-Point Fault failure rate/FIT
        * Calculated deterministically = FIT * Failure mode distribution * (1-Failure mode coverage)
    * Failure mode that may lead to the violation of safety goal in combination with failure of safety mechanism
        * `True` by default
    * Failure cause for failure of safety mechanism
        * Reasoned using AI
    * Safety mechanism(s) allowing to prevent the failure mode from being latent?
        * Reasoned using AI
    * Failure mode coverage w.r.t. latent failures
        * Reasoned using AI. Must be 0%, 60%, 80%, 90% based on ISO 26262
    * Latent or Multi-Point Failure Rate/FIT
        * Calculated deterministically = FIT * Failure mode distribution * Failure mode coverage * (1 - latent failure mode coverage)

* **Custom Columns:** Columns specific to user's custom FMEDA requirements

Slikworks FMEDA will **always** generate the default columns. Additionally, the user can add their own custom columns, which they will have to populate manually. If they want to populate it automatically, then they must provide the following information:
* Column name
* Column description

### Safety Mechanisms
* A list of safety mechanisms for the system. Each safety mechanism consists of:
    * Name of Safety Mechanism
    * Description
    * ID (Optional). Will be in the format SM<X> for easy readability

### Safety Requirements
* A list of safety requirements for the system. Each safety requirement consists of:
    * Name of Safety Requirement
    * Description
    * ID (Optional). Will be in the format SR<X> for easy readability

### Selection of Reliability Prediction Standard
* A list of reliability prediction standards to select from. Consists of:
    * IEC 62380

### Selection of Mission Profile
* Automotive - Motor Control
* Automotive - Passenger compartment
* Custom

#### For IEC 62308 - Mission Profile Selection
* Every Mission Profile consists of the following:
    * Name of Mission Profile
    * Description of Mission Profile
    * Phases of Mission Profile. Each Phase consists of:
        * Name of Phase
        * Description of Phase
        * The following values:
            * $(t_{ae})_i$) measured in degrees C
            * $(t_{ac})_i$) measured in degrees C
            * $\tau_i$
            * $\tau_{on}$
            * $\tau_{off}$
                * Note: $\tau_{on} + \tau_{off} = 1$
            * $n_i$ in $\frac{cycles}{year}$
            * $\Delta{T_i}$ 
                * Note: For an on/off phase, this value can be derived using the following relationship:
                $$
                \Delta{T_i} = \left[\frac{\Delta{T_j}}{3} + (t_{ac})_i\right] - (t_{ae})_i
                $$
                * **$\Delta{T_j}$** represents the junction temperature increase for an integrated circuit or discrete device, or the surface temperature increase for a passive device.

### Total Failure Rate
Sum of `Failure rate/FIT` column

### Single-Point Failure Rate
Sum of `Residual or Single-Point Failure Rate` column

### Latent Failure Rate
Sum of `Latent or Multi-Point Failure Rate/FIT` column