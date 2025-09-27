# MVP Dev Spec

## Inputs are:

### Name of FMEDA

### Description of FMEDA (Optional)

### Schematic of the Circuit Diagram
* Parse schematic components from
    * LTSpice's Netlist file (Netlist files describes the component of how the components are connected. .ASC describes the placement of the components.)
* Map the following components from the Reliability Prediction Standard
    * Transistors
    * Capacitors
    * Resistors
    * Inductors

#### Specific implementations of FIT formulas for the components
>Note: Chapter 7.3.1 consists of the General form of the model for an active device

* Chapter 8: Diodes and thyristors, transistors, optocouplers
    **Note:** Must find the junction temperature of transistors to compute transistors' FIT
    * [Default] Low power transistors
    * Power transistors
* Chapter 10: Capacitors and thermistors (ntc)
    * [Default] Fixed plastic, paper, dielectric capacitors - Radio interference suppression capacitors (plastic, paper)
    * Fixed ceramic dielectric capacitors - Defined temperature coefficient - Class I
    * Fixed ceramic dielectric capacitors - Non defined temperature coefficient - Class II - Radio interference supression capacitors (Ceramic, class II)
    * Tantalum capacitors, solid electrolyte
    * Aluminum, non-solid electrolyte capactiros - Life expectancy
    * Aluminum electrolytic capacitor, solid electrolyte
    * Aluminum electrolytic capacitor, polymer electrolyte
    * Variable ceramic capacitors, disks (Dielectric ceramic)
* Chapter 11: Resistors and potentiometers
    * [Default] Fixed, low dissipation film resistors - High stability (rs), general purpose (rc), "minimelf"
    * Hot molded carbon composition, fixed resistors
    * Fixed, high dissipation film resistors
    * Low dissipation wirewound resistors
    * High dissipation wirewound resistors
    * Fixed, low dissipation surface mounting resistors and resistive array
* [Default] Chapter 12: Inductors and transformers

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
        * Reasoned by AI using the Component Name + Component Type + Failure Mode + Failure Cause + Description of the circuit
    * Safety mechanism allowing to prevent the failure mode from violating the safety goal
        * Reasoned using AI. Just select 1.
    * Failure mode coverage w.r.t. violation of safety goal
        * Reasoned using AI. Must be 0%, 60%, 90%, 99% based on ISO 26262
    * Residual or Single-Point Fault failure rate/FIT
        * Calculated deterministically by the equation: FIT * Failure mode distribution * (1-Failure mode coverage)
    * Failure mode that may lead to the violation of safety goal in combination with failure of safety mechanism
        * `True` by default
    * Failure cause for failure of safety mechanism
        * Reasoned using AI
    * Safety mechanism(s) allowing to prevent the failure mode from being latent?
        * Reasoned using AI
    * Failure mode coverage w.r.t. latent failures
        * Reasoned using AI. Must be 0%, 60%, 80%, 90% based on ISO 26262
    * Latent or Multi-Point Failure Rate/FIT
        * Calculated deterministically by the equation: FIT * Failure mode distribution * Failure mode coverage * (1 - latent failure mode coverage)

* **Custom Columns:** Columns specific to user's custom FMEDA requirements

Slikworks FMEDA will **always** generate the default columns. Additionally, the user can add their own custom columns, which they will have to populate manually.

### Safety Mechanisms
* A list of safety mechanisms for the system. Each safety mechanism consists of:
    * ID (Optional). Will be in the format SM<X> for easy readability
    * Name of Safety Mechanism
    * Description

### Safety Requirements
* A list of safety requirements for the system. Each safety requirement consists of:
    * ID (Optional). Will be in the format SR<X> for easy readability
    * Name of Safety Requirement
    * Description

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


# Technical Architecture
- Python
    - uv for code management
- Ollama for AI 
    - Start with gpt-oss:20b because people prefer it for STEM tasks.
- Pandas for Excel manipulation
- Streamlit for Frontend
- Docker for containerization

# Technical Requirements
- Ability to add FMEDA Name and Description, choosing Reliability Prediction Standard (limited to IEC 62380 for MVP), and Mission Profile
- Supporting "Automotive - Motor Control" Mission Profile
- Supporting "Automotive - Passenger Compartment" Mission Profile
- Ability to add custom Mission Profiles
- Ability to save custom Mission Profiles
- Ability to fill out all Default Columns of FMEDA table
- Ability to add new columns (for manual edits) to FMEDA table
- Ability to upload Netlist (.net) file
- Ability to process Netlist file to understand the connections between various components
- Ability to describe what the circuit's task(s) are
- Ability to describe the subcircuits and the role it plays to ensure that the circuit's task(s) are performed
- Ability to show areas of Netlist file that needs information vs. what has been successfully processed
- Ability for user to edit Netlist file's component information (i.e.: Component Type, Failure Modes and each Failure Mode Distribution)
- Ability to input Safety Effects (i.e.: Safety Requirements)
- Ability to input Safety Mechanisms (i.e.: Safety Measures)
- Ability for user to manually input FIT
- Ability to calculate FIT for: [Default] Low power transistors
- Ability to calculate FIT for: Power transistors
- Ability to calculate FIT for: [Default] Fixed plastic, paper, dielectric capacitors - Radio interference suppression capacitors (plastic, paper)
- Ability to calculate FIT for: Fixed ceramic dielectric capacitors - Defined temperature coefficient - Class I
- Ability to calculate FIT for: Fixed ceramic dielectric capacitors - Non defined temperature coefficient - Class II - Radio interference supression capacitors (Ceramic, class II)
- Ability to calculate FIT for: Tantalum capacitors, solid electrolyte
- Ability to calculate FIT for: Aluminum, non-solid electrolyte capactiros - Life expectancy
- Ability to calculate FIT for: Aluminum electrolytic capacitor, solid electrolyte
- Ability to calculate FIT for: Aluminum electrolytic capacitor, polymer electrolyte
- Ability to calculate FIT for: Variable ceramic capacitors, disks (Dielectric ceramic)
- Ability to calculate FIT for: [Default] Fixed, low dissipation film resistors - High stability (rs), general purpose (rc), "minimelf"
- Ability to calculate FIT for: Hot molded carbon composition, fixed resistors
- Ability to calculate FIT for: Fixed, high dissipation film resistors
- Ability to calculate FIT for: Low dissipation wirewound resistors
- Ability to calculate FIT for: High dissipation wirewound resistors
- Ability to calculate FIT for: Fixed, low dissipation surface mounting resistors and resistive array
- Ability to calculate FIT for: Inductors and transformers
- FMEDA AI: Finding why failure mode happens for a given component
- FMEDA AI: Give a description of the effect on the circuit as to what happens if failure mode happened to the component
- FMEDA AI: Find the efficacy of preventing failure mode of component or detect the effect of failure mode given Safety Mechanism
- FMEDA AI: Find why safety mechanism might fail given the circuit
- FMEDA AI: Find the efficacy of the safety mechanism which prevents the safety mechanism that prevents the failure mode of the component from violating the safety requirement or detecting the effect of failure mode from failing
- Display Total Failure Rate
- Display Single-Point Failure Rate
- Display Latent Failure Rate
- Ability to save FMEDA table
- Ability to edit FMEDA table
- Ability to filter FMEDA table
- Ability to export FMEDA table to Excel

# Open Questions
- How do we create persistent storage for the app? When the user closes the app and reopens it, they should be able to see earlier FMEDA files generated and interact with them
- Cannot calculate $\Delta{T_j}$ (needed for on/off phases) organically for:
    - Transistors: Need to ask user for the value after uploading the schematic.
- What software architecture should I use? (i.e: MVC, MVVC, etc.)

# Performing a FMEDA: LLM Reasoning Pseudocode

```python

circuit_info = input("What is the circuit's function?")

list_of_how_subcircuits_impacts_circuit = list()

for subcircuit in subcircuits:
    list_of_how_subcircuits_impacts_circuit.append(input(f"What is this subcircuit's function? What role does it play in the circuit's function: {circuit_info}"))

for component in components:

    # Default is True
    if safety_related_component_considered_in_calculations:

        # Gather information about the component
        component_info = {
            component_name, 
            component_type,
            # TODO: Is I/O info necessary if I know which nodes the component impacts? Perhaps the 'nodes the component is part of' is the I/O information that is needed, making this redundant
            input_output_information,
            nodes_component_part_of,
            list_of_subcircuits_node_part_of,
            list_of_how_subcircuits_impacts_circuit
        }

        # Given various failure modes
        for failure_mode in component.failure_modes:

            # Find the failure cause (Col. 7)
            failure_cause = LLM(f"Give one short reason why {failure_mode} happens for given component: {component_info[component_type]}")

            # Find the effect of the failure mode
            effect_of_failure_mode = LLM(f"Give one short description of the effect on the {circuit_info} as to what happens if {failure_mode} happens given {component_info}")

            # Default is True
            if failure_mode_has_potential_to_violate_safety_requirement_in_absence_of_safety_mechanism:
                dict_failure_mode_coverage_wrt_violation_of_safety_goal = dict()

                # For every safety mechanism available
                for safety_mechanism in safety_mechanisms:
                    failure_mode_coverage = LLM(f"Given the ability of {safety_mechanism}, what's the efficacy of it (i.e.: must be 0%, 60%, 90%, 99% based on ISO 26262) to either prevent the {failure_mode} of {component_info} from violating the {safety_requirement} or detect the {effect_of_failure_mode}?")
                    dict_failure_mode_coverage_wrt_violation_of_safety_goal[safety_mechanism] = failure_mode_coverage

                # If all the safety mechanisms fail to provide any failure mode coverage, then set the appropriate column to "None"
                if all(coverage == 0 for coverage in dict_failure_mode_coverage_wrt_violation_of_safety_goal.values()):
                    safety_mechanism_allowing_to_prevent_failure_mode_from_violating_the_safety_goal = "None"
                    failure_mode_coverage_wrt_violation_of_safety_goal = 0

                # Otherwise, pick the highest ranked safety mechanism to provide the failure mode coverage 
                else:
                    best_safety_mechanism = max(dict_failure_mode_coverage_wrt_violation_of_safety_goal.items(), key=lambda item: item[1])
                    safety_mechanism_allowing_to_prevent_failure_mode_from_violating_the_safety_goal = best_safety_mechanism[0]
                    failure_mode_coverage_wrt_violation_of_safety_goal = best_safety_mechanism[1]

                    # Latent calculations
                    
                    # Default is True
                    if failure_mode_that_may_lead_to_the_violation_of_safety_goal_in_combination_with_failure_of_safety_mechanism:
                        # Find the failure cause for safety mechanism to fail
                        failure_cause_of_safety_mechanism = LLM(f"Give only one short reason why {safety_mechanism_allowing_to_prevent_failure_mode_from_violating_the_safety_goal} fails given {circuit_info}")

                        dict_safety_mechanism_failing_given_failure_mode = dict()

                        # For every safety mechanism available
                        for safety_mechanism in safety_mechanisms:
                            failure_mode_coverage = LLM(f"Given the ability of {safety_mechanism}, what's the efficacy of it (i.e.: must be 0%, 60%, 80%, 90% based on ISO 26262) that it prevents the safety mechanism:{safety_mechanism_allowing_to_prevent_failure_mode_from_violating_the_safety_goal} which prevents the {failure_mode} of {component_info} from violating the {safety_requirement} or detect the {effect_of_failure_mode} from failing")
                            dict_safety_mechanism_failing_given_failure_mode[safety_mechanism] = failure_mode_coverage

                        # If all the safety mechanisms fail to provide any failure mode coverage for latent situations, then set the appropriate column to "None"
                        if all(coverage == 0 for coverage in dict_safety_mechanism_failing_given_failure_mode.values()):
                            safety_mechanism_allowing_to_prevent_failure_mode_from_being_latent = "None"
                            failure_mode_coverage_wrt_latent_failures = 0

                        # Otherwise, pick the highest ranked safety mechanism to provide the latent failure coverage
                        else:
                            best_safety_mechanism = max(dict_safety_mechanism_failing_given_failure_mode.items(), key=lambda item: item[1])
                            safety_mechanism_allowing_to_prevent_failure_mode_from_being_latent = best_safety_mechanism[0]
                            failure_mode_coverage_wrt_latent_failures = best_safety_mechanism[1]

                    else:
                        # If failure_mode_that_may_lead_to_the_violation_of_safety_goal_in_combination_with_failure_of_safety_mechanism == False, continue to the next failure mode
                        continue

            else:
                # If failure_mode_has_potential_to_violate_safety_requirement_in_absence_of_safety_mechanism == False, continue to the next failure mode
                continue

    else:
        # If safety_related_component_considered_in_calculations == False, continue to the next component
        continue

        
```


# User Flow

## Page 1 - FMEDA Name, Description, Reliability Prediction Standard, and Mission Profile
- Name: Single-line text box
- Description (Optional): Multi-line text box
- Reliability Prediction Standard: Dropdown
    - IEC 62380
- Mission Profile given Reliability Prediction Standard: Dropdown
    - Automotive - Motor Control
    - Automotive - Passenger Compartment
    - Custom (If custom, the user must be able to save it and in the future, it needs to show up as an option in the dropdown)
- Selectable list of columns to process
    - All Default Columns
    - A button to add new columns to this list. Selecting this button opens a modal requesting:
        - Column name: Single-line text box
        - Column description (optional): Multi-line text box

- For Mission Profile:
    - Name of Mission Profile: Single-line text box
    - Description of Mission Profile (Optional): Multi-line text box
    - Phases of Mission Profile (At least 1 phase required). Each Phase consists of:
        - Name of Phase: Single-line text box
        - Description of Phase: Multi-line text box
        - The following values:
            - $(t_{ae})_i$) measured in degrees C: Single-line text box that accepts float
            - $(t_{ac})_i$) measured in degrees C: Single-line text box that accepts float
            - $\tau_i$: Single-line text box that accepts float
            - $\tau_{on}$: Single-line text box that accepts float
            - $\tau_{off}$: Single-line text box that accepts float
                - Note: $\tau_{on} + \tau_{off} = 1$. Therefore, if the user edits one of the other values, the other one should automatically adjust.
            - $n_i$ in $\frac{cycles}{year}$: Single-line text box that accepts int
            - If $\Delta{T_i}$ is on/off phase: Checkbox
                - If true: 
                    $\Delta{T_i}$: Show uneditable text that says "Component dependent"
                - If false:
                    $\Delta{T_i}$: Single line-text box that accepts float


## Page 2 - Upload Schematic
- Prompt the user to upload Netlist (.net) file
- When the Netlist has been parsed, create 2 drawers:
    - Needs attention: These are components that have missing required values. When the user has successfully put in the values, it goes to "Ready for analysis" drawer.
    - Ready for analysis: These are components that have all required values.
- For each drawer, list out:
    - Component name: Label
    - Component type: Label
    - Input: Label
    - Output: Label
    - Whether to be considered in calculation?: Checkbox (default is checked)
    - `Edit` button
        - When `Edit` button is selected, display a modal consisting of the following:
            - Component name: Single-line text box
            - Component type: Single-line text box
                - If "Component type" is a "Subcircuit", require the user to describe the subcircuit. This is likely going to be the "brains" of the system.
            - Component subtype: Single-line text box
            - Input: Single-line text box
            - Output: Single-line text box
            - FIT: Single-line text box which accepts float
                - If it is FIT for a mapped component but we need an unknown value (like $\Delta{T_j}$), then request it from the user here.
            - Failure modes and distributions
                - A table with the following headers
                    - Failure mode
                    - Its distribution value
                - To add to the table of `Failure modes and distributions`, user must select a button to create entry
                    - Failure mode: Single-line text box
                    - Failure mode description (Optional): Multi-line text box
                    - Its distribution value: Single-line text box accepting floats (must be in percentage)

## Page 3 - Safety Requirements/Effects and Safety Mechanisms/Measures
- List of the following
    - **Safety Effects** (max 1): Table
        - ID (Optional): Single-line text box which is prepopulated in the format SE\<N>, where N is the index+1
        - Name: Single-line text box
        - Description: Multi-line text box describing the safety effect in as much detail as possible
    - **Safety Measures** (max 5 as to not overflow the LLM's context window): Table
        - ID (Optional): Single-line text box which is prepopulated in the format SM\<N>, where N is the index+1
        - Name: Single-line text box
        - Description: Multi-line text box describing the safety measure in as much detail as possible

## Page 4 - Performing FMEDA
- Progress bar where 100% is all the components have been processed
- Give a high-level description (i.e.: Processing `Column name` for `component X`) about the progress

## Page 5 - Results
- Display 3 cards with
    - Total Failure Rate
    - Single-Point Failure Rate
    - Latent Failure Rate
- Sidebar with filter option
    - By default: Selection for which component to view FMEDA for
- Table with all the columns as selected in Page 1 with the option to edit any values and save that.
    - Option to export to Excel

---

# Sources

## For model choices
* https://artificialanalysis.ai/methodology