# FMEDA Automation Tool - Complete Development Specification

## Summary

We are building an automated FMEDA (Failure Mode Effects and Diagnostic Analysis) tool for functional safety analysis in automotive and robotics systems. This tool transforms a traditionally manual, labor-intensive process into an automated workflow by combining circuit analysis, reliability calculations per IEC 62380, and AI-powered reasoning to generate comprehensive safety analysis documentation compliant with ISO 26262. The FMEDA is performed for every safety goal.

## Problem Statement

Creating FMEDA documentation for functional safety compliance is currently:
- **Time-intensive**: Engineers manually analyze each component's failure modes
- **Error-prone**: Manual calculations and consistency issues across large systems
- **Expertise-dependent**: Requires deep knowledge of both circuit behavior and safety standards
- **Repetitive**: Similar reasoning patterns applied across many components

## Solution Overview

Our tool automates the FMEDA process through:
1. **Automated Circuit Analysis**: Parse LTSpice netlists to extract components and topology
2. **Deterministic FIT Calculations**: Apply IEC 62380 formulas based on component types and mission profiles
3. **AI-Powered Safety Analysis**: Use LLMs to reason about failure causes, effects, and safety mechanism coverage
4. **Interactive Workflow**: Guide users through the process with intelligent defaults and validation
5. **Comprehensive Output**: Generate complete FMEDA tables ready for safety documentation

---

## Technical Architecture

### Architecture Pattern
**Layered Architecture with Domain Services** - Chosen for separation of concerns, testability, and Streamlit compatibility.

### Project Structure
```python
fmeda_tool/
├── app.py                    # Streamlit entry point
├── config/
│   ├── settings.py          # App configuration
│   └── constants.py         # IEC standards, ISO 26262 coverage values
├── domain/                  # Core business logic (no UI dependencies)
│   ├── models/
│   │   ├── component.py     # Component, FailureMode classes
│   │   ├── fmeda.py        # FMEDA, FMEDARow classes
│   │   ├── mission_profile.py # MissionProfile, Phase classes
│   │   └── safety.py        # SafetyMechanism, SafetyRequirement
│   ├── services/
│   │   ├── netlist_parser.py   # Parse LTSpice .net files
│   │   ├── fit_calculator.py   # IEC 62380 FIT calculations
│   │   ├── fmeda_processor.py  # Orchestrate FMEDA generation
│   │   └── ai_reasoner.py      # LLM-based reasoning
│   └── repositories/        # Data persistence layer
│       ├── base.py         # Abstract repository interfaces
│       └── fmeda_repository.py # FMEDA storage implementation
├── infrastructure/          # External dependencies
│   ├── llm/
│   │   ├── ollama_client.py   # Ollama API integration
│   │   └── prompts.py          # Prompt templates and management
│   └── storage/
│       ├── file_storage.py     # File-based persistence
│       └── database.py          # SQLite for metadata
├── presentation/            # Streamlit UI layer
│   ├── pages/
│   │   ├── 01_project_setup.py    # Name, standard, mission profile
│   │   ├── 02_schematic_upload.py # Netlist processing
│   │   ├── 03_safety_config.py    # Safety mechanisms/requirements
│   │   ├── 04_processing.py       # FMEDA generation progress
│   │   └── 05_results.py          # View and export results
│   ├── components/          # Reusable UI components
│   │   ├── component_editor.py    # Edit component properties
│   │   └── fmeda_table.py        # Display/edit FMEDA table
│   └── state/
│       └── session_manager.py     # Streamlit state management
├── data/                    # Static data
│   ├── iec_62380/
│   │   ├── failure_modes.json     # Component failure mode LUTs
│   │   └── fit_parameters.json    # FIT calculation parameters
│   └── mission_profiles/          # Saved mission profiles
└── tests/                   # Test suites for each layer
```

### Core Domain Models

```python
# domain/models/component.py
@dataclass
class Component:
    name: str                    # e.g., "R1", "Q1"
    type: ComponentType         # TRANSISTOR, CAPACITOR, etc.
    subtype: Optional[str]      # e.g., "Low power transistor"
    connections: Dict[str, str] # Node connections
    parameters: Dict[str, float] # Component values
    subcircuit: Optional[str]   # Subcircuit membership
    
@dataclass
class FailureMode:
    mode: str                   # e.g., "Open circuit"
    distribution: float         # Percentage (0-100)
    cause: Optional[str]        # AI-reasoned cause
    effect: Optional[str]       # AI-reasoned effect on circuit

# domain/models/fmeda.py
@dataclass
class FMEDARow:
    component_name: str
    component_type: str
    failure_rate_fit: float
    failure_mode: str
    failure_mode_distribution: float
    failure_cause: str
    violates_safety_goal: bool
    effect_of_failure: str
    safety_mechanism: Optional[str]
    failure_mode_coverage: float  # 0%, 60%, 90%, 99%
    residual_fit: float           # Calculated
    latent_fault_possible: bool
    latent_failure_cause: Optional[str]
    latent_safety_mechanism: Optional[str]
    latent_coverage: float        # 0%, 60%, 80%, 90%
    latent_fit: float            # Calculated
    custom_columns: Dict[str, Any]  # User-defined columns
```

### Service Layer Design

```python
# domain/services/fmeda_processor.py
class FMEDAProcessor:
    """Orchestrates the complete FMEDA generation process"""
    
    def process_fmeda(self, 
                      netlist_content: str,
                      circuit_description: str,
                      mission_profile: MissionProfile,
                      safety_mechanisms: List[SafetyMechanism],
                      safety_requirements: List[SafetyRequirement]) -> FMEDA:
        
        # 1. Parse netlist to extract components
        components = self.parser.parse(netlist_content)
        
        # 2. For each safety requirement
        for safety_requirement in safety_requirements:
          fmeda_rows = []
          # 3. Process each component
          for component in components:
              # Calculate base FIT rate
              fit_rate = self.calculator.calculate(component, mission_profile)
              
              # Get failure modes from LUT or user input
              failure_modes = self.get_failure_modes(component)
              
              # Process each failure mode
              for failure_mode in failure_modes:
                  row = self._process_failure_mode(
                      component, 
                      failure_mode, 
                      fit_rate,
                      circuit_description,
                      safety_mechanisms,
                      safety_requirement
                  )
                  fmeda_rows.append(row)
        
        return FMEDA(rows=fmeda_rows)
```

### State Management for Streamlit

```python
# presentation/state/session_manager.py
class SessionManager:
    """Manages persistent state across Streamlit page navigation"""
    
    @staticmethod
    def init_session():
        defaults = {
            'fmeda_project': FMEDAProject(),
            'current_step': 1,
            'processing_status': ProcessingStatus(),
            'components_needing_attention': [],
            'components_ready': []
        }
        for key, value in defaults.items():
            if key not in st.session_state:
                st.session_state[key] = value
```

### Persistence Strategy

```python
# Hybrid approach: SQLite for metadata, files for data
projects.db                 # SQLite database
├── projects table          # Project metadata
├── mission_profiles table  # Saved custom profiles
└── settings table         # User preferences

data/
├── project_[uuid]/
│   ├── fmeda_v[n].parquet    # FMEDA table data
│   ├── components.json        # Component definitions
│   ├── mission_profile.json  # Project mission profile
│   ├── safety_config.json    # Safety mechanisms/requirements
│   └── original_netlist.net  # Uploaded netlist
```

---

## Detailed Specifications

### Inputs

#### 1. FMEDA Metadata
- **Name**: Project identifier
- **Description**: Optional project description
- **Reliability Standard**: IEC 62380 (only option for MVP)
- **Mission Profile**: Environmental conditions affecting FIT calculations

#### 2. Circuit Schematic
- **File Format**: LTSpice Netlist (.net file)
- **Parsed Elements**:
  - Components (transistors, capacitors, resistors, inductors)
  - Connections (nodes and topology)
  - Subcircuits (require user description)

#### 3. Circuit Description
- **Functionality**: What the circuit does
- **Inputs/Outputs**: Circuit I/O specifications
- **Subcircuits**: Role each subcircuit plays in overall functionality

#### 4. Safety Configuration
- **Safety Requirements** (max 3 for MVP):
  - ID (format: SE\<N>)
  - Name
  - Detailed description
  
- **Safety Mechanisms** (max 5 to manage LLM context):
  - ID (format: SM\<N>)
  - Name
  - Detailed description

### Component Type Mappings

The tool supports automatic FIT calculation for these IEC 62380 component types:

#### Transistors (Chapter 8)
- **[Default]** Low power transistors
- Power transistors
- *Note: Requires junction temperature (ΔTj) for calculations*

#### Capacitors (Chapter 10)
- **[Default]** Fixed plastic, paper, dielectric capacitors
- Fixed ceramic dielectric - Class I
- Fixed ceramic dielectric - Class II
- Tantalum capacitors, solid electrolyte
- Aluminum non-solid electrolyte capacitors
- Aluminum solid electrolyte capacitors
- Aluminum polymer electrolyte capacitors
- Variable ceramic capacitors

#### Resistors (Chapter 11)
- **[Default]** Fixed, low dissipation film resistors
- Hot molded carbon composition resistors
- Fixed, high dissipation film resistors
- Low dissipation wirewound resistors
- High dissipation wirewound resistors
- Fixed, low dissipation surface mounting resistors

#### Inductors (Chapter 12)
- **[Default]** Standard inductors and transformers

### FMEDA Table Columns

#### Default Columns (Always Generated)
1. **Component Name** - From schematic (e.g., R1, C1, Q1)
2. **Component Type** - Mapped or user-specified
3. **Failure Rate/FIT** - Calculated or user-provided
4. **Failure Mode** - From LUT or user-specified
5. **Failure Mode Distribution** - From LUT or user-specified (%)
6. **Failure Cause** - AI-reasoned
7. **Violates Safety Goal** - Default: True
8. **Effect of Failure Mode** - AI-reasoned
9. **Safety Mechanism** - AI-selected from available mechanisms
10. **Failure Mode Coverage** - AI-reasoned (0%, 60%, 90%, 99%)
11. **Residual/Single-Point FIT** - Calculated: `FIT × Distribution × (1 - Coverage)`
12. **Latent Fault Possible** - Default: True
13. **Latent Failure Cause** - AI-reasoned
14. **Latent Safety Mechanism** - AI-selected
15. **Latent Coverage** - AI-reasoned (0%, 60%, 80%, 90%)
16. **Latent/Multi-Point FIT** - Calculated: `FIT × Distribution × Coverage × (1 - Latent Coverage)`

#### Custom Columns
- User-defined columns for project-specific requirements
- Manually populated by users

### Mission Profiles

Mission profiles define environmental conditions affecting reliability:

#### Structure
```python
MissionProfile:
  - name: str
  - description: str
  - phases: List[Phase]
  
Phase:
  - name: str
  - description: str
  - t_ae_i: float     # Ambient temperature (°C)
  - t_ac_i: float     # Case temperature (°C)
  - tau_i: float      # Phase duration ratio
  - tau_on: float     # On-time ratio
  - tau_off: float    # Off-time ratio (tau_on + tau_off = 1)
  - n_i: int          # Cycles per year
  - delta_T_i: float  # Temperature delta (If the user has not provided the Temperature Delta, ask the required value to calculate it (i.e.: ΔTj) from them if appropriate values not found during Schematic Upload)
    # For on/off phases: Calculated as [(ΔTj/3) + t_ac_i] - t_ae_i
```

#### Predefined Profiles
1. **Automotive - Motor Control**
2. **Automotive - Passenger Compartment**
3. **Custom** (user-defined, saveable for reuse)

### Summary Metrics
- **Total Failure Rate**: Sum of all component FIT rates
- **Single-Point Failure Rate**: Sum of residual FIT rates
- **Latent Failure Rate**: Sum of latent FIT rates

---

## AI Reasoning Process

### LLM Configuration
- **Model**: Ollama with gpt-oss:20b (preferred for STEM tasks)
- **Processing**: Sequential, component-by-component to manage context
- **Consistency**: ISO 26262 examples provided in prompts

### Reasoning Flow (Pseudocode)

```python
def perform_fmeda_reasoning(component, circuit_info, safety_config):
    component_context = {
        'name': component.name,
        'type': component.type,
        'connections': component.connections,
        'subcircuit': component.subcircuit,
        'circuit_function': circuit_info.description
    }
    
    for failure_mode in component.failure_modes:
        # Step 1: Determine failure cause
        failure_cause = llm.reason(
            f"Why would {failure_mode} occur in {component.type}?"
        )
        
        # Step 2: Analyze failure effect on circuit
        failure_effect = llm.reason(
            f"What happens to {circuit_info} if {component.name} "
            f"experiences {failure_mode}?",
            context=component_context
        )
        
        # Step 3: Evaluate safety mechanism effectiveness
        best_mechanism = None
        best_coverage = 0
        
        for mechanism in safety_config.mechanisms:
            coverage = llm.evaluate_coverage(
                component, failure_mode, mechanism
            )  # Returns 0%, 60%, 90%, or 99%
            
            if coverage > best_coverage:
                best_mechanism = mechanism
                best_coverage = coverage
        
        # Step 4: Analyze latent failure scenarios
        if best_coverage > 0:
            latent_cause = llm.reason(
                f"Why might {best_mechanism} fail to detect/prevent "
                f"{failure_mode} in {component.name}?"
            )
            
            # Evaluate secondary safety mechanisms for latent faults
            latent_coverage = llm.evaluate_latent_coverage(
                best_mechanism, safety_config.mechanisms
            )  # Returns 0%, 60%, 80%, or 90%
```

### Prompt Engineering Strategy

```python
# infrastructure/llm/prompts.py
class PromptManager:
    def build_failure_cause_prompt(self, component, failure_mode):
        return f"""
        You are a functional safety expert analyzing circuit components.
        
        Component: {component.type} ({component.name})
        Failure Mode: {failure_mode}
        
        Provide ONE concise reason why this failure mode occurs.
        Consider physical stress, aging, environmental factors.
        
        Response format: Single sentence, technical but clear.
        Example: "Thermal cycling causes solder joint fatigue"
        """
    
    def build_coverage_evaluation_prompt(self, component, failure, mechanism, latent):
        if not latent:
          return f"""
          Evaluate safety mechanism effectiveness per ISO 26262.
          
          Component: {component.name} ({component.type})
          Failure: {failure.mode} - {failure.effect}
          Safety Mechanism: {mechanism.name} - {mechanism.description}
          
          Determine diagnostic coverage level:
          - None: 0% (No detection capability)
          - Low: 60% (basic detection)
          - Medium: 90% (good detection, some gaps)
          - High: 99% (comprehensive detection)
          
          Return ONLY one of: None, Low, Medium, High
          """

        else:
          return f"""
          Evaluate safety mechanism's effectiveness from the other safety mechanism from failing per ISO 26262.
          
          Component: {component.name} ({component.type})
          Safety Mechanism: {mechanism.name} - {mechanism.description}
          Failing Safety Mechanism: {failure.safety_mechanism}
          Failure: {failure.mode} - {failure.effect}
          
          Determine diagnostic coverage level:
          - None: 0% (No detection capability)
          - Low: 60% (basic detection)
          - Medium: 80% (good detection, some gaps)
          - High: 90% (comprehensive detection)
          
          Return ONLY one of: None, Low, Medium, High
          """
```

---

## User Flow

### Page 1: Project Setup
- Enter FMEDA name and optional description
- Select reliability standard (IEC 62380)
- Choose or create mission profile
  - For custom profiles: Define phases with environmental parameters
- Configure columns (default + custom)

### Page 2: Schematic Upload
- Upload LTSpice netlist (.net file)
- System parses and displays components in two categories:
  - **Needs Attention**: Missing required information
  - **Ready for Analysis**: Complete component definitions
- For each component, user can:
  - View/edit properties
  - Specify subtype if not default
  - Provide additional parameters (e.g., ΔTj for transistors)
  - Define failure modes and distributions

### Page 3: Safety Configuration
- Define Safety Requirement (effect to prevent)
- Add Safety Mechanisms (up to 5)
  - Each with detailed description
  - May specify component associations

### Page 4: Processing
- Progress bar showing component processing status
- Real-time status updates
- Option to pause/resume

### Page 5: Results
- Summary cards: Total FIT, Single-Point FIT, Latent FIT
- Interactive FMEDA table with:
  - Filtering capabilities
  - In-line editing
  - Column sorting
- Export to Excel functionality

---

## Technical Requirements

### Functional Requirements

#### Core Processing
- ✅ Parse LTSpice netlist files to extract components and topology
- ✅ Identify subcircuits (require user description)
- ✅ Calculate FIT rates for all supported component types
- ✅ Apply mission profiles to FIT calculations
- ✅ Generate all default FMEDA columns

#### AI Integration
- ✅ Reason about failure causes for each component
- ✅ Analyze failure effects on circuit operation
- ✅ Evaluate safety mechanism effectiveness (ISO 26262 coverage levels)
- ✅ Identify latent failure scenarios
- ✅ Assess secondary safety mechanism coverage

#### User Interface
- ✅ Multi-page workflow with state persistence
- ✅ Component editor with validation
- ✅ Mission profile builder with phase management
- ✅ Real-time processing status
- ✅ Interactive results table with filtering and editing

#### Data Management
- ✅ Save/load FMEDA projects
- ✅ Export to Excel format
- ✅ Store custom mission profiles
- ✅ Maintain project history

### Non-Functional Requirements

#### Performance
- Process typical circuit (50-100 components) in < 10 minutes
- Handle up to 500 components (with warning about AI context limits)
- Responsive UI during processing

#### Reliability
- Graceful handling of LLM failures with retry logic
- Validation of user inputs
- Consistent AI responses through structured prompts

#### Usability
- Intuitive workflow for safety engineers
- Clear feedback on missing information
- Helpful defaults based on component types

---

## Technology Stack

### Core Technologies
- **Python 3.11+**: Primary language
- **uv**: Package management and virtual environment
- **Docker**: Containerization for deployment

### Frameworks & Libraries
- **Streamlit**: Web UI framework
- **Pandas**: Data manipulation and Excel export
- **Ollama**: Local LLM runtime (gpt-oss:20b model)
- **SQLite**: Metadata storage
- **Parquet**: Efficient FMEDA data storage

### Development Tools
- **pytest**: Testing framework
- **black**: Code formatting
- **pyrefly**: Type checking

---

## Implementation Priorities

### Phase 1: Core Foundation
1. Domain models and data structures
2. Netlist parser for basic components
3. FIT calculator for default component types
4. Mission profile builder
5. Basic file storage

### Phase 2: AI Integration
1. Ollama integration
2. Prompt templates for each reasoning task
3. Sequential processing pipeline
4. Error handling and retry logic

### Phase 3: User Interface
1. Streamlit page structure
2. Component editor interface
3. Results visualization

### Phase 4: Polish & Testing
1. Excel export functionality
2. Comprehensive testing
3. Performance optimization
4. Docker containerization

---

## Open Questions & Decisions

### Resolved Architecture Decisions
1. **Persistence**: Hybrid - SQLite + file storage approach
2. **State Management**: Streamlit session state with SessionManager
3. **Architecture Pattern**: Layered architecture with domain services
4. **LLM Processing**: Sequential, component-by-component approach

### Remaining Open Questions
1. **ΔTj Calculation**: Currently requires user input for transistors - could potentially calculate in some cases
2. **Complex Circuits**: Need strategy for handling > 500 components (chunking, summarization?)
3. **Consistency Validation**: Additional mechanisms beyond prompting for consistent AI responses?
4. **Version Control**: Strategy for FMEDA versioning and change tracking?
5. **Collaboration Features**: How to have several people work on one FMEDA?

---

## Developer Onboarding

### Prerequisites
- Python 3.11+ development experience
- Basic understanding of functional safety concepts (ISO 26262)
- Familiarity with circuit analysis concepts
- Docker basics for deployment

### Getting Started
```bash
# Clone repository
git clone <repository-url>
cd fmeda-tool

# Install uv and dependencies
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv
uv pip install -r requirements.txt

# Install and start Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama pull gpt-oss:20b

# Run development server
streamlit run app.py

# Run tests
pytest tests/
```

### Development Workflow
1. Domain changes go in `domain/` - pure Python, no dependencies
2. UI changes in `presentation/` - Streamlit-specific code
3. External integrations in `infrastructure/`
4. Always write tests for domain logic
5. Use type hints and docstrings

---

## Success Metrics

- **Efficiency**: Significant reduction (need to test for a number) in FMEDA creation time
- **Accuracy**: Consistent application of IEC 62380 formulas
- **Quality**: AI reasoning comparable to experienced safety engineer
- **Usability**: New users productive within 1 hour of training
- **Adoption**: Replace manual FMEDA process for target teams

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **FMEDA** | Failure Mode Effects and Diagnostic Analysis - systematic method for evaluating component failures |
| **FIT** | Failures In Time - number of failures per billion hours of operation |
| **ISO 26262** | International standard for functional safety of automotive E/E systems |
| **IEC 62380** | Reliability data handbook providing failure rate models for electronic components |
| **Safety Mechanism** | Technical solution to detect faults or control failures |
| **Diagnostic Coverage** | Percentage of dangerous failures detected by safety mechanisms |
| **Single-Point Fault** | Fault that leads directly to violation of safety goal |
| **Latent Fault** | Multiple-point fault whose presence is not detected |
| **Mission Profile** | Description of environmental and operational conditions |
| **Netlist** | Text representation of electronic circuit connectivity |

## Appendix B: ISO 26262 Coverage Levels

### Failure Mode Coverage
- **0%**: No diagnostic capability
- **60%**: Low diagnostic coverage
- **90%**: Medium diagnostic coverage  
- **99%**: High diagnostic coverage

### Latent Fault Coverage
- **0%**: No detection capability
- **60%**: Low diagnostic coverage
- **80%**: Medium diagnostic coverage
- **90%**: High diagnostic coverage

## Appendix C: Component Default Mappings

| Component Type | Default Subtype | IEC 62380 Chapter |
|---------------|-----------------|-------------------|
| Transistor | Low power transistor | Chapter 8 |
| Capacitor | Fixed plastic/paper dielectric | Chapter 10 |
| Resistor | Fixed, low dissipation film | Chapter 11 |
| Inductor | Standard inductor/transformer | Chapter 12 |

## Appendix D: Mission Profile Defaults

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

## Appendix E: Diagnostic Coverage Examples for Various Safety Mechanisms

| Safety Mechanisms | Diagnostic Coverage | Aim | Description |
| :--- | :--- | :--- | :--- |
| **Table D.2 — E/E Systems** | | | |
| Failure detection by on-line monitoring | Low | To detect failures by monitoring the behaviour of the system in response to the normal (on-line) operation. | Under certain conditions, failures can be detected using information about (for example) the time behaviour of the system. For example, if a switch is normally actuated and does not change state at the expected time, a failure will have been detected. It is not usually possible to localize the failure. |
| Comparator | High | To detect, as early as possible, failures in independent hardware or software. | The output signals of independent hardware or output information of independent software, are compared cyclically or continuously by a comparator. Detected differences lead to a failure message. For instance: two processing units exchange data (including results, intermediate results and test data) reciprocally. A comparison of the data is carried out using software in each unit and detected differences lead to a failure message. |
| Majority voter | High | To detect and mask failures in one of at least three channels. | A voting unit using the majority principle (2 out of 3, 3 out of 4, or $m$ out of $n$) is used to detect and mask failures. |
| Dynamic principles | Medium | To detect static failures by dynamic signal processing. | A forced change of otherwise static signals (internally or externally generated) helps to detect static failures in elements. This technique is often associated with electromechanical elements. |
| Analogue monitoring of digital signals | Low | To improve confidence in measured signals. | A binary signal is evaluated on an analogue level in order to detect illegal signal levels. |
| Self-test by software cross exchange between two independent units | Medium | To detect, as early as possible, failures in the processing unit consisting of physical storage (for example registers) and functional units (for example, instruction decoder). | The failure detection is realised entirely by software of two or more processing units each executing additional software functions which perform self-tests (for example walking-bit pattern to test the physical storage (data and address registers) and the functional units (for example instruction decoder). The processing units exchange the results. This test provides very limited or no coverage for soft errors. |
| **Table D.4 — Processing units** | | | |
| Self-test by software: limited number of patterns (one channel) | Medium | To detect, as early as possible, failures in the processing unit and other sub-elements consisting of physical storage (for example, registers) or functional units (for example, instruction decoder or an EDC coder/decoder), or both, by means of software. | The failure detection is realised entirely by software which perform self-tests using a data pattern, or set of data patterns, to test the physical storage (for example, data and address registers) or the functional units (for example, the instruction decoder) or both. |
| Self-test by software cross exchange between two independent units | Medium | To detect, as early as possible, failures in the processing unit consisting of physical storage (for example registers) and functional units (for example, instruction decoder). | The failure detection is realised entirely by software of two or more processing units each executing additional software functions which perform self-tests (for example walking-bit pattern to test the physical storage (data and address registers) and the functional units (for example instruction decoder). The processing units exchange the results. This test provides very limited or no coverage for soft errors. |
| Self-test supported by hardware (one-channel) | Medium | To detect, as early as possible, failures in the processing unit and other sub-elements, using special hardware that increases the speed and extends the scope of failure detection. | Additional special hardware facilities support self-test functions to detect failures in the processing unit and other sub-elements (for example an EDC coder/decoder) at a gate level. The test can achieve high coverage, typically only run at the initialization or power-down of the processing unit due to its intrusive nature. Typical usage is for multiple-point fault detection. |
| Software diversified redundancy (one hardware channel) | High | To detect, as early as possible, failures in the processing unit, by dynamic software comparison. | The design consists of two redundant diverse software implementations in one hardware channel. In some cases, using different hardware resources (e.g. different RAM, ROM memory ranges) can increase the diagnostic coverage. |
| Reciprocal comparison by software | High | To detect, as early as possible, failures in the processing unit, by dynamic software comparison. | Two processing units exchange data (including results, intermediate results and test data) reciprocally. A comparison of the data is carried out using software in each unit and detected differences lead to a failure message (see Figure D.3). This approach allows for hardware and software diversity if different processor types are used as well as separate algorithm designs, code and compilers. |
| HW redundancy (e.g. dual core lockstep, asymmetric redundancy, coded processing) | High | To detect, as early as possible, failures in the processing unit, by step-by-step comparison of internal or external results or both produced by two processing units operating in lockstep. | In one version of this type of diagnostic technique, the Dual Core Lockstep, two symmetrical processing units are contained on one die... The processing units run duplicate operations in lockstep (or delayed by a fixed period) and the results are compared. Any mismatch results in an error condition and usually a reset condition. |
| Configuration register test | High | To detect, as early as possible, failures in the configuration registers of a processing unit. Failures can be hardware related (stuck values or soft error induced bit flips) or software related (incorrect value stored or register corrupted by software error). | Configuration register settings are read and then compared to an encoding of the expected settings (e.g. a mask). If the settings do not match, the registers are reloaded with their intended value. If the error persists for a pre-determined number of checks, the fault condition is reported. |
| Stack over/under flow detection | Low | To detect, as early as possible, stack over or under flows. | Periodically, the values are checked and if they have changed, an over or under flow is detected. A test is not needed if writes outside stack boundaries are controlled by a memory management unit. |
| Integrated hardware consistency monitoring | High | To detect, as early as possible, illegal conditions in the processing unit. | Most processors are equipped with mechanisms that trigger hardware exceptions when errors are detected (division by zero and invalid op-codes, for example). Interrupt processing of these errors can then be used to trap these conditions to isolate the system from their effects. |
| **Table D.5 — Analogue and digital I/O** | | | |
| Failure detection by on-line monitoring (Digital I/O) | Low | To detect failures by monitoring the behaviour of the system in response to the normal (on-line) operation. | Under certain conditions, failures can be detected using information about (for example) the time behaviour of the system. |
| Test pattern | High | To detect static failures (stuck-at failures) and cross-talk. | This is a dataflow-independent cyclical test of input and output units. It uses a defined test pattern to compare observations with the corresponding expected values. |
| Code protection for digital I/O | Medium | To detect random hardware and systematic failures in the input/output dataflow. | This procedure protects the input and output information from both systematic and random hardware failures. Code protection gives dataflow-dependent failure detection of the input and output units, based on information redundancy, or time redundancy, or both. |
| Multi-channel parallel output | Medium | To detect random hardware failures (stuck-at failures), failures caused by external influences, timing failures, addressing failures, drift failures, and transient failures. | This is a dataflow-dependent multi-channel parallel output with independent comparators for the detection of random hardware failures. |
| Monitored outputs | High | To detect individual failures, failures caused by external influences, timing failures, addressing failures, drift failures (for analogue signals) and transient failures. | This is a dataflow-dependent comparison of outputs with independent inputs to ensure compliance with a defined tolerance range (time, value). |
| Input comparison/voting (1oo2, 2oo3 or better redundancy) | High | To detect individual failures, failures caused by external influences, timing failures, addressing failures, drift failures (for analogue signals), and transient failures. | This is a dataflow-dependent comparison of independent inputs to ensure compliance with a defined tolerance range (time, value). There will be 1 out of 2, 2 out of 3, or better redundancy. |
| **Table D.6 — Communication bus (serial, parallel)** | | | |
| One-bit hardware redundancy | Low | To detect each odd-bit failure, i.e. 50 % of all the possible bit failures in the data stream. | The communication bus is extended by one line (bit) and this additional line (bit) is used to detect failures by parity checking. |
| Multi-bit hardware redundancy | Medium | To detect failures during the communication on a bus and in serial transmission links. | The communication bus is extended by two or more lines and these additional lines are used in order to detect failures by using block codes (e.g. Hamming code, CRC, Low Density Parity Check code). |
| Read back of sent message | Medium | To detect failures in bus communication. | The transmitter reads back its sent message from the bus and compares it with the original message. |
| Complete hardware redundancy | High | To detect failures during the communication by comparing the signals on two buses. | The bus is duplicated and the additional lines are used to detect failures. |
| Inspection using test patterns | High | To detect static failures (stuck-at failure) and cross-talk. | This is a dataflow-independent cyclical test of data paths. It uses a defined test pattern to compare observations with the corresponding expected values. |
| Transmission redundancy | Medium | To detect transient failures in bus communication. | The information is transferred several times in sequence. The technique is only effective in detecting transient failures. |
| Information redundancy | Medium | To detect failures in bus communication. | Data is transmitted in blocks, together with a calculated checksum or CRC (cyclic redundancy check) for each block. The receiver then re-calculates the checksum of the received data and compares the result with the received checksum. |
| Frame counter | Medium | To detect frame losses. A frame is a coherent set of data sent from one controller to other controller(s). The unique frame is identified by a message ID. | Each unique safety-related frame includes a counter as part of the message which is transmitted on the bus. The counter is then incremented (with roll-over) during the creation of each successive frame transmitted. |
| Timeout monitoring | Medium | To detect loss of data between the sending node and the receiving node. | The receiver monitors each expected safety-related message ID for time between the receipt of valid frames with this message ID. A failure would be indicated by too long a period elapsing between messages. |
| Combination of information redundancy, frame counter and timeout counter | High | | |
| **Table D.7 — Power supply** | | | |
| Voltage or current control (input) | Low | To detect as soon as possible wrong behaviour of input current or voltage values. | Monitoring of input voltage or current. |
| Voltage or current control (output) | High | To detect as soon as possible wrong behaviour of output current or voltage values. | Monitoring of output voltage or current. |
| **Table D.8 — Programme sequence monitoring/Clock** | | | |
| Watchdog with separate time base without time-window | Low | To monitor the behaviour and the plausibility of the programme sequence. | External timing elements with a separate time base (for example, watchdog timers) are periodically triggered to monitor the processor’s behaviour and the plausibility of the programme sequence. The watchdog is not triggered at a fixed period, but a maximum interval is specified. |
| Watchdog with separate time base and time-window | Medium | To monitor the behaviour and the plausibility of the programme sequence. | External timing elements with a separate time base (for example watchdog timers) are periodically triggered to monitor the processor's behaviour and the plausibility of the programme sequence. It is important that the re-triggering points are correctly placed in the programme (e.g. not in an interrupt service routine). |
| Logical monitoring of programme sequence | Medium | To monitor the correct sequence of the individual programme sections. | Monitoring the correct sequence of the individual programme sections is monitored using software (counting procedure, key procedure) or using external monitoring facilities. |
| Combination of temporal and logical monitoring of programme sequence | High | To monitor the behaviour and the correct sequence of the individual programme sections. | A temporal facility (for example a watchdog timer) monitoring the programme sequence is retriggered only if the sequence of the programme sections is also executed correctly. This is a combination of the technique in D.2.7.3 and either D.2.7.1 or D.2.7.2. |
| Combination of temporal and logical monitoring of programme sequences with time dependency | High | To monitor the behaviour, correct sequencing and the execution time interval of the individual programme sections. | A Programme Flow Monitoring strategy is implemented where software update points are expected to occur within a relative time window. The PFM sequence result and time calculation are monitored by external monitoring facilities. |
| **Table D.9 — Sensors** | | | |
| Failure detection by on-line monitoring | Low | To detect failures by monitoring the behaviour of the system in response to the normal (on-line) operation. | Under certain conditions, failures can be detected using information about (for example) the time behaviour of the system. |
| Test pattern | High | To detect static failures (stuck-at failures) and cross-talk. | This is a dataflow-independent cyclical test of input and output units. It uses a defined test pattern to compare observations with the corresponding expected values. |
| Input comparison/voting (1oo2, 2oo3 or better redundancy) | High | To detect individual failures, failures caused by external influences, timing failures, addressing failures, drift failures (for analogue signals), and transient failures. | This is a dataflow-dependent comparison of independent inputs to ensure compliance with a defined tolerance range (time, value). There will be 1 out of 2, 2 out of 3, or better redundancy. |
| Sensor valid range | Low | To detect sensor shorts to ground or power, and some open circuits. | Limit valid reading to the middle part of the sensor electrical range. If a sensor reading is in an invalid region, this indicates an electrical problem with the sensor such as a short to power or to ground. |
| Sensor correlation | Medium | To detect sensor-in-range drifts, offsets, or other errors using a redundant sensor. | Comparison of two identical or similar sensors to detect in-range failures such as drifts, offsets, or stuck-at failures. |
| Sensor rationality check | High | To detect sensor-in-range drifts, offsets, or other errors using multiple diverse sensors. | Comparison of two (or more) sensors measuring different properties to detect in-range failures such as drifts, offsets, or stuck-at failures. The sensor measurements are converted to equivalent values using a model to provide values that can be compared. |
| **Table D.10 — Actuators** | | | |
| Failure detection by on-line monitoring | Low | To detect failures by monitoring the behaviour of the system in response to the normal (on-line) operation. | Under certain conditions, failures can be detected using information about (for example) the time behaviour of the system. |
| Test pattern | High | To detect static failures (stuck-at failures) and cross-talk. | This is a dataflow-independent cyclical test of input and output units. It uses a defined test pattern to compare observations with the corresponding expected values. |
| Monitoring (i.e. coherence control) | High | To detect the incorrect operation of an actuator. | The operation of the actuator is monitored. |


---

*Document Version: 1.0*  
*Last Updated: 09/29/25*
*Status: In Review*
*Author: Andrei Biswas (andrei@safelinkinnovations.com)*