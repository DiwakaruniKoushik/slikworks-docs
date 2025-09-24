# Transforming Functional Safety: An AI-Assisted FMEDA Solution in Slikworks

---

# Understanding FMEDA

## What is FMEDA?

**Failure Modes, Effects, and Diagnostic Analysis (FMEDA)** is a systematic and quantitative process used to analyze potential failures in electronic and mechanical systems. Employing a bottom-up approach, it begins at the component level to identify specific failure modes and their associated rates, subsequently mapping these back to the overall device failure modes. This technique is crucial for ensuring a product's safety and reliability, especially when adhering to stringent functional safety standards such like IEC 61508.

FMEDA is an extension of a general **Failure Modes and Effects Analysis (FMEA)**. It builds upon the FMEA foundation by incorporating a quantitative analysis of a system's built-in diagnostics – evaluating its ability to detect and respond to failures.

The FMEDA process meticulously examines several key aspects of a system's design and operation:

* Individual components within the design and their specific functions.
* The potential failure modes of each component and the effects these failures have on the product's functionality.
* The effectiveness of any automatic diagnostics in detecting identified failures.
* The design's inherent strength, including applied safety factors.
* The impact and effectiveness of latent fault tests.
* The system's operational profile, encompassing environmental stress factors.

## Why is FMEDA Important?

Fundamentally, the purpose of FMEDA is to proactively identify and mitigate risks to ensure systems operate safely and reliably. By combining a comprehensive component database with accurate field failure data, FMEDA provides powerful predictive insights:

* **Failure Rates:** It accurately predicts a device's failure rate for each specific failure mode.
* **Useful Life:** It estimates the product's expected useful life under defined operating conditions.
* **Diagnostic Effectiveness:** It quantifies the effectiveness of automatic diagnostics and latent fault tests in detecting failures, a critical factor for functional safety.

These insights enable engineers to make quantitative, data-driven design decisions and rigorously demonstrate that their hardware designs meet the stringent requirements of functional safety standards like IEC 61508 and ISO 26262. While primarily associated with electrical and electronic systems, FMEDA principles are applicable to both electrical and mechanical components.

## How is FMEDA Performed?

The FMEDA process follows a structured, logical flow:

* **Inputs:** A comprehensive FMEDA requires foundational documents, including an FMEA of the device, the hardware architecture, detailed component schematics, a Bill of Materials (BOM), and component specifications.
* **Process:** The analysis is typically conducted after the hardware design and component selection are finalized but ideally before the construction of a physical prototype. Historically, this process is highly manual, often relying on spreadsheets or specialized, standalone software tools like Medini.
* **Outputs:** The outcome is a detailed report on the design’s reliability, availability, and probability of failure. Key Performance Indicators (KPIs) derived include safe and dangerous failure rates, diagnostic coverage, useful life, and proof test coverage.

## Key Pain Points and Challenges

Despite its critical importance, the traditional FMEDA process is fraught with challenges that make it a difficult, time-consuming, and resource-intensive task for safety engineers.

* **Manual & Repetitive "Busy-Work":** A significant portion of the FMEDA involves tedious, repetitive data entry from schematics and BOMs into analysis sheets. This "busy-work" is not true analysis and consumes vast amounts of time, making the process inefficient and highly susceptible to human error.
* **Lack of Standardized Data:** Sourcing and validating up-to-date component failure rate data is a major hurdle. Data from various manufacturers and reliability databases (e.g., IEC 62380, MIL-HDBK-217) often use differing formats, assumptions (e.g., environmental factors, temperature), and mission profiles. This lack of standardization requires extensive manual effort to normalize data and hinders consistent comparisons.
* **Knowledge Silos and Inconsistency:** FMEDA heavily relies on the "tribal knowledge" and subjective judgment of experienced safety engineers. Critical insights regarding specific failure modes, diagnostic coverage assumptions, and latent fault detection are frequently undocumented, residing only with a few experts. This leads to inconsistencies across projects and the risk of knowledge loss when experts depart.
* **Resistance to New Tools:** Given the safety-critical nature of their work, many engineers are inherently conservative and hesitant to adopt new software that deviates from established (even if inefficient) manual processes or familiar tools like Excel. This "if it ain't broke, don't fix it" mentality, even for a cumbersome process, presents a barrier to innovation.
* **Poor Integration with Other Tools:** FMEDA is rarely a standalone activity. The absence of seamless integration with other essential engineering tools—such as schematic capture software, Product Lifecycle Management (PLM) systems, or requirements management platforms—necessitates manual data transfer. This creates multiple points of potential error and significantly increases the time overhead.
* **Documentation and Auditing Burden:** Functional safety standards demand meticulous and extensive documentation to demonstrate compliance. Generating a comprehensive, clear, and auditable FMEDA report is a substantial and often painstaking task that requires careful formatting and cross-referencing.

---

# Slikworks FMEDA Tool: An AI-Assisted Solution

By directly addressing the core pain points identified above, the Slikworks FMEDA Tool is designed to revolutionize the analysis process. This AI-assisted solution will not only accelerate FMEDA execution but also significantly improve its accuracy, consistency, and overall value by transforming it from a manual, error-prone task into a streamlined, automated workflow.

## What is the Tool?

The Slikworks FMEDA Tool is a comprehensive, AI-assisted solution that automates the core functions of Failure Modes, Effects, and Diagnostic Analysis. It is engineered to ingest critical design data and generate detailed, quantitative safety analysis reports efficiently.

**User Inputs:**
* **Design Data:** Circuit schematic files (e.g., LTSpice, PDF).
* **Safety Requirements:** Clearly defined functional safety goals and associated requirements.
* **Diagnostic/Safety Mechanisms:** Detailed descriptions of all implemented safety features and diagnostics.
* **Mission Profile:** Comprehensive information describing the system's operational environment and usage patterns.

**Automated Outputs:**
The tool generates a complete and structured FMEDA table, automating the data extraction, analysis, and calculation steps typically performed manually. Key columns generated include:

* Component Name
* Failure In Time (FIT)
* Safety-Related Component Designation
* Failure Mode
* Failure Mode Distribution
* Potential to Violate Safety Goal (in absence of a safety mechanism)
* Preventative Safety Mechanism(s)
* Failure Mode Coverage (with respect to safety goal violation)
* Residual/Single-Point Fault Failure Rate/FIT
* Potential for Latent Multiple-Point Fault (in combination with another independent failure)
* Detection Means (e.g., Safety mechanism(s) to prevent the failure mode from being latent)
* Failure Mode Coverage (with respect to latent failures)
* Latent Multiple-Point Fault Failure Rate/FIT

### Minimum Viable Product (MVP) Features

The MVP will concentrate on delivering a core set of features to provide immediate value to safety engineers and validate the solution's effectiveness.

**Inputs & Configuration:**
* **Circuit Diagram Upload:** Support for uploading circuit diagrams in industry-standard formats, including LTSpice and PDF.
* **FMEDA Template Upload:** Capability to upload existing company-specific FMEDA templates in Excel format for seamless integration and mapping.
* **Mission Profile Selection:** Users can select a mission profile from predefined options (e.g., "Automotive - Motor Control," "Automotive - Passenger Compartment") or define a "Custom" profile with manual input.
* **Reliability Standard Selection:** Users choose a reliability prediction standard database for calculations, with IEC 62380 as a primary option.

**Core Functionality:**
* **Automated Component Identification:** The AI engine will automatically identify and map supported electronic components (e.g., resistors, capacitors, inductors, transistors) from the circuit schematic to their corresponding entries in the selected reliability database.
* **Failure Analysis:** Identification of relevant failure modes and their statistical distribution based on the chosen reliability prediction standard.
* **Failure In Time (FIT) Calculation:** Automatic calculation of the Failure In Time (FIT) for each component, leveraging the selected mission profile and reliability standard.
* **Diagnostic Prediction:** AI-assisted prediction and analysis of the effectiveness of both Single-Point Fault and Latent Fault Safety Mechanisms.
* **Coverage Prediction:** Automated calculation of Diagnostic Coverage for both Single-Point Fault and Latent Fault Safety Mechanisms.

**Dashboard & Metrics:**
* **Display Key Metrics:** A clear, intuitive dashboard will present essential safety metrics, including:
    * Single-Point Failure Metric (SPFM)
    * Latent Fault Metric (LFM)
    * Total Failure Rate
    * Total Safety-Relevant Failure Rate
    * Total Non-Safety Relevant Failure Rate

## Why Slikworks?

The Slikworks FMEDA Tool directly addresses the most significant pain points confronting safety engineers today, offering a transformative approach to functional safety analysis:

* **Eliminates Busy-Work:** By automating tedious data entry from schematics and complex failure rate calculations, Slikworks frees engineers from repetitive, low-value tasks, allowing them to dedicate their expertise to critical thinking, problem-solving, and design optimization.
* **Standardizes Data:** The tool provides a centralized, consistent source for component reliability data and calculations. This eradicates the need for manual normalization of disparate data formats and significantly reduces inconsistencies across different projects and teams.
* **Captures and Scales Expertise:** Slikworks standardizes the analytical process and embeds expert knowledge, effectively mitigating the "tribal knowledge" problem. This ensures consistent, high-quality analysis, even when new or less experienced engineers join a project.
* **Improves Efficiency and Accuracy:** Automation of calculations and built-in data validation mechanisms drastically reduce human error and dramatically cut down the time required to complete a comprehensive FMEDA.
* **Streamlines Documentation:** The tool generates clean, structured, and auditable reports automatically, simplifying the documentation burden and ensuring compliance with functional safety standards.
* **Enables Collaborative Workflows:** Slikworks is designed to support real-time collaboration, allowing multiple team members to work on the same analysis file and see updates instantly, thereby preventing merge conflicts and fostering efficient teamwork.

## How is Slikworks built?

Refer to the `dev_spec.md` to learn more about the technical implementation and architecture.

---

# Glossary

* **Failure Mode:** The specific way in which a component, sub-system, or system can fail. It is a detailed description of "what" the failure is, as opposed to a simple statement that a failure occurred. For example, a failure mode for a light bulb is not simply "the bulb failed" but rather "the filament broke" or "the bulb burned out." Identifying these specific modes is a critical step in a safety analysis.

* **Failure In Time (FIT):** A unit of measurement for a device's failure rate, representing the number of failures to be expected in one billion ($10^9$) operating hours. This metric is a statistical prediction of reliability over a large population. For example, a device with a FIT of 1 does not mean a single device will last for a billion years. Instead, it means that if you have one million of these devices running for 1,000 hours, you can statistically expect one failure.

# Frequently Asked Questions

### What is the difference between a "Failure Mode" and a "Failure Cause"?

A **Failure Mode** is the "what"—it describes the observable way in which a component or system fails. A **Failure Cause** is the "why"—it explains the underlying reason or mechanism that led to the failure mode. For example:
* **Failure Mode:** "Open circuit" or "Short circuit"
* **Failure Cause:** "High temperature stress," "Material fatigue," or "Manufacturing defect"

### How does Slikworks handle different FMEDA templates?

Every company often has its own unique FMEDA template. The Slikworks tool provides a robust default template that serves as the foundation for the analysis. When a user uploads their company-specific template, they must perform an initial mapping between the Slikworks default columns and their custom columns. The tool's AI will then automatically "smart-populate" the default columns, while the user can manually input or review data for any company-specific columns.

### How is a Safety Mechanism defined?

A Safety Mechanism is a diagnostic or protective function within a system designed to prevent a potential failure from violating a safety goal. Within the Slikworks tool, a safety mechanism is defined by:
* A descriptive name (e.g., "SM0: Redundancy Check").
* A clear explanation of its function (e.g., "SM0 detects an open-circuit error by monitoring a redundant signal from the XYZ sensor").
* Its effectiveness, which can be reasoned and quantified. Following standards like ISO 26262, effectiveness is often categorized as:
    * **None** (e.g., 0% coverage)
    * **Low** (e.g., approximately 60% diagnostic coverage)
    * **Medium** (e.g., approximately 90% diagnostic coverage)
    * **High** (e.g., approximately 99% diagnostic coverage)

### What if the user does not define a mission profile?

The mission profile is a critical input for a valid FMEDA, as it significantly influences the component failure rates. If a user does not define a custom mission profile, the Slikworks tool will require them to select from one of three predefined profiles, which align with established standards:
* **Automotive - Motor Control:** A profile tailored for components operating in high-stress motor control environments.
* **Automotive - Passenger Compartment:** A profile suitable for components in a more benign, controlled passenger compartment environment.
* **Custom:** This option requires the user to manually input all mission profile parameters, such as temperature, humidity, and operational hours.

### What is $\Delta T_j$ and how is it provided?

$\Delta T_j$ refers to the change in the component's junction temperature, which is a key environmental stress factor influencing its failure rate. This value is integral to reliability calculations. Within the Slikworks tool, this value can be provided in one of two ways:
* **Automated Extraction:** The tool can automatically parse the value from an uploaded LTSpice schematic, which often contains thermal simulation data.
* **Manual User Input:** If the schematic does not contain this data, the user will be prompted to manually enter the value based on their design analysis or estimations.

---

# Mission Profile Details and Default Values

## Mission Profile Parameters for IEC 62380

For a robust and accurate reliability analysis, particularly when using IEC 62380 as the reliability prediction standard, a mission profile must be meticulously defined. A mission profile decomposes a typical year of the equipment's use into several distinct, homogeneous working phases. This comprehensive approach ensures that all operational and environmental stresses are thoroughly accounted for in the reliability calculations.

The following phases are typically considered within a mission profile:

* **On/Off Working Phases:** Periods where the equipment is cycled on and off, experiencing various average ambient temperatures.
* **Permanent-Working Phases:** Periods where the equipment is continuously powered and operational, experiencing various stable or average ambient temperatures.
* **Storage or Dormant Phases:** Periods where the equipment is not in active use but is still subjected to various average ambient temperature swings.

For reliability calculations based on field returns from an equipment population, the time quantity to be considered is the total number of calendar hours for the installed equipment population. This includes both active working hours and storage/dormant hours.

### Necessary Parameters to Define the Mission Profile

The following parameters are essential for a complete and accurate mission profile definition:

* **Average Outside Ambient Temperature ($(t_{ae})_i$):** The average ambient temperature surrounding the equipment, measured in degrees Celsius ($\degree{C}$), during the $i^{th}$ phase of the mission profile.

* **Average PCB Ambient Temperature ($(t_{ac})_i$):** The average ambient temperature of the Printed Circuit Board (PCB) in the vicinity of the components, measured in degrees Celsius ($\degree{C}$), during the $i^{th}$ phase. This is typically measured where the temperature gradient is minimized or at the location of the most critical component for reliability.

* **Annual Operating Ratio ($\tau_i$):** The annual ratio of time for the PCB when it is in a permanent working mode with power supply, operating at the temperature $(t_{ac})_i$.

* **Total Annual Working Ratio ($\tau_{on}$):** The aggregate annual ratio of time the PCB is in a permanent working mode with power supply. This is the sum of all individual phase ratios: $\tau_{on} = \sum_{i=1}^{y}{\tau_i}$.

* **Total Annual Non-Working Ratio ($\tau_{off}$):** The aggregate annual ratio of time the PCB is in a non-working or storage/dormant mode. The sum of the working and non-working ratios must equal one: $\tau_{on} + \tau_{off} = 1$.

* **Annual Thermal Cycles ($n_i$):** The number of thermal cycles experienced annually by the components on the PCB, corresponding to the $i^{th}$ phase of the mission profile. The unit is cycles per year ($\frac{cycles}{year}$).

* **Average Thermal Swing ($\Delta{T_i}$):** The average temperature swing experienced by the components on the PCB during the $i^{th}$ phase, measured in degrees Celsius per cycle ($\frac{\degree{C}}{cycle}$). For an on/off phase, this value can be derived using the following relationship:

    $$
    \Delta{T_i} = \left[\frac{\Delta{T_j}}{3} + (t_{ac})_i\right] - (t_{ae})_i
    $$

    * **$\Delta{T_j}$** represents the junction temperature increase for an integrated circuit or discrete device, or the surface temperature increase for a passive device.

### Default Mission Profiles in Slikworks FMEDA

Slikworks FMEDA provides two default mission profiles based on the IEC 62380 standard (specifically Tables 8 and 11, pages 23 and 24, respectively). These profiles assume a "World-wide" climate type for the $(t_{ae})$ values, offering a reasonable baseline for common automotive applications.

| Parameter                      | Automotive - Motor Control   | Automotive - Passenger Compartment | Unit        |
| :----------------------------- | :--------------------------- | :--------------------------------- | :---------- |
| **Phase 1: 2 Night Starts** |                              |                                    |             |
| $(t_{ae})_1$                   | 5                            | 5                                  | °C          |
| $(t_{ac})_1$                   | 32                           | 27                                 | °C          |
| $\tau_1$                       | 0.020                        | 0.006                              |             |
| $\tau_{on}$                    | 0.058                        | 0.058                              |             |
| $\tau_{off}$                   | 0.942                        | 0.942                              |             |
| $n_1$                          | 670                          | 670                                | cycles/year |
| $\Delta{T_1}$                  | $\frac{\Delta{T_j}}{3} + 55$ | $\frac{\Delta{T_j}}{3} + 30$       | °C/cycle    |
| **Phase 2: 4 Day-light Starts**|                              |                                    |             |
| $(t_{ae})_2$                   | 15                           | 15                                 | °C          |
| $(t_{ac})_2$                   | 60                           | 30                                 | °C          |
| $\tau_2$                       | 0.015                        | 0.046                              |             |
| $\tau_{on}$                    | 0.058                        | 0.058                              |             |
| $\tau_{off}$                   | 0.942                        | 0.942                              |             |
| $n_2$                          | 1340                         | 1340                               | cycles/year |
| $\Delta{T_2}$                  | $\frac{\Delta{T_j}}{3} + 45$ | $\frac{\Delta{T_j}}{3} + 20$       | °C/cycle    |
| **Phase 3: Dormant** |                              |                                    |             |
| $(t_{ae})_3$                   | 14                           | 14                                 | °C          |
| $(t_{ac})_3$                   | 85                           | 85                                 | °C          |
| $\tau_3$                       | 0.023                        | 0.006                              |             |
| $\tau_{on}$                    | 0.058                        | 0.058                              |             |
| $\tau_{off}$                   | 0.942                        | 0.942                              |             |
| $n_3$                          | 30                           | 30                                 | cycles/year |
| $\Delta{T_3}$                  | 10                           | 10                                 | °C/cycle    |

---

# Sources
* [Failure Modes, Effects, and Diagnostic Analysis - Wikipedia](https://en.wikipedia.org/wiki/Failure_modes,_effects,_and_diagnostic_analysis)
* [What is an FMEDA? - exida](https://www.exida.com/blog/what-is-a-fmeda)
* [Using FMEDA to Predict Electronic Design Failures for ISO 26262 and IEC 61508 Safety Compliance - YouTube](https://www.youtube.com/watch?v=4V1rfvlgkvw)
* [Reliability Predictions for Integrated Circuits - Analog Devices](https://ez.analog.com/ez-blogs/b/engineerzone-spotlight/posts/reliability-predictions-for-integrated-circuits)
* IEC 62380 Handbook
* ISO 26262 Handbook