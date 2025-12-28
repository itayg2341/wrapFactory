# Developer Project Review — Graphite Style

## 1) How to Think About This System

WarpFactory is a **research-oriented numerical computing pipeline** rather than a traditional software application. Think of it as a **MATLAB-based physics laboratory** where each module represents a different experimental apparatus:

- **Metrics Module**: Your "spacetime generator" - creates the initial conditions
- **Solver Module**: Your "physics engine" - computes what happens given those conditions  
- **Analyzer Module**: Your "validation system" - checks if results make physical sense
- **Visualizer Module**: Your "microscope" - helps you see what's happening

**Key Mental Models:**
- **Pipeline Architecture**: Data flows like water through pipes - one direction, sequential processing
- **Tensor-Centric**: Everything revolves around 4x4 tensors represented as cell arrays of 4D matrices
- **Grid-Based**: Space is discretized into 3D grids, time is the 4th dimension
- **Optional GPU**: Think of GPU as a turbo boost - nice when available, but system works without it

## 2) Codebase Mental Model

```mermaid
graph TD
    subgraph "Your Development Universe"
        YOU[You: Developer/Researcher]
        
        subgraph "Code Navigation"
            ENTRY[Start Here:
Examples/1 Metrics/]
            CORE[Core Logic:
Metrics/Solver/Analyzer/]
            UTIL[Utilities:
Helper Functions]
            DOC[Documentation:
Function Headers]
        end
        
        subgraph "Data Flow"
            IN[Input: Parameters]
            STRUCT[Structs: Organized Data]
            OUT[Output: Results]
        end
        
        subgraph "Common Patterns"
            NARGIN[Parameter Handling:
if nargin < 2]
            GPU[GPU Check:
tryGPU flag]
            CELL[Cell Arrays:
4x4 tensor structure]
            STRUCT[Struct Creation:
organized output]
        end
    end
    
    YOU --> ENTRY
    ENTRY --> CORE
    CORE --> UTIL
    UTIL --> DOC
    
    IN --> STRUCT
    STRUCT --> OUT
    
    NARGIN --> GPU
    GPU --> CELL
    CELL --> STRUCT
    
    classDef you fill:#F5F5F5,stroke:#333,stroke-width:2px
    classDef code fill:#90EE90,stroke:#333,stroke-width:2px
    classDef data fill:#87CEEB,stroke:#333,stroke-width:2px
    classDef pattern fill:#FFA500,stroke:#333,stroke-width:2px
    
    class YOU you
    class ENTRY,CORE,UTIL,DOC code
    class IN,STRUCT,OUT data
    class NARGIN,GPU,CELL,STRUCT pattern
```

## 3) Entry Points & Lifecycles

### Primary Entry Points

**For Learning the System:**
```matlab
% Start with the examples - they're your tutorial
Examples/1 Metrics/M1_First_Metric.mlx    % Learn metric creation
Examples/2 Solver/M2_Default_Metrics.mlx  % See solver in action
Examples/3 Analyzer/M3_Building_a_Metric.mlx % Understand analysis
```

**For Using the System:**
```matlab
% Typical workflow entry points
Metrics/setMinkowski.m      % Start with simple flat spacetime
Metrics/setAlcubierre.m     % Try the famous warp drive metric
Solver/getEnergyTensor.m    % Convert metric to stress-energy
Analyzer/getEnergyConditions.m % Check if physics is valid
```

**For Extending the System:**
```matlab
% Where to add new capabilities
Metrics/                    % Add new spacetime models
Solver/                     % Add new numerical methods
Analyzer/                   % Add new physics checks
Visualizer/                 % Add new plotting functions
```

### Typical Development Lifecycle

```mermaid
sequenceDiagram
    participant Dev
    participant Examples
    participant Core
    participant Test
    
    Dev->>Examples: Study existing workflow
    Examples-->>Dev: Understand patterns
    Dev->>Core: Modify/add function
    Core->>Core: Add nargin checks
    Core->>Core: Add GPU flags
    Dev->>Test: Manual testing
    Test-->>Dev: Verify results
    Dev->>Examples: Update documentation
    
    Note over Dev,Examples: No automated testing framework - manual verification required
```

## 4) Key Modules Explained

### Metrics Module - "The Spacetime Factory"
**Purpose**: Creates and manipulates spacetime metric tensors
**Key Functions**:
- `setMinkowski.m`: Your "Hello World" - flat spacetime
- `setAlcubierre.m`: The famous warp drive (great for testing)
- `setVanDenBroeck.m`: More advanced warp drive variant

**Data Pattern**: Returns 4x4 cell array where each cell contains NxNxNxN array
```matlab
metric{1,1} = -ones(gridSize);  % Time-time component
metric{2,2} = ones(gridSize);   % Space-space components
```

### Solver Module - "The Physics Engine"
**Purpose**: Converts metrics to stress-energy tensors using Einstein's equations
**Key Functions**:
- `getEnergyTensor.m`: Main solver - handles GPU vs CPU
- `getChristoffel.m`: Computes connection coefficients
- `getCurvature.m`: Calculates curvature tensors

**Pattern**: Always check for GPU availability first
```matlab
if nargin < 2
    tryGPU = 0;  % Default to CPU
end
```

### Analyzer Module - "The Physics Validator"
**Purpose**: Checks if stress-energy violates physical energy conditions
**Key Functions**:
- `getEnergyConditions.m`: Main analysis function
- `getNullEnergyCondition.m`: Specific condition checks
- `getWeakEnergyCondition.m`: Different physics constraints

**Important**: This is where you catch unphysical results!

### Visualizer Module - "The Microscope"
**Purpose**: Makes pretty pictures for your research papers
**Key Functions**:
- `plotTensor.m`: Slices and visualizes tensor components
- `plotEnergyCondition.m`: Shows energy condition violations
- `animateEnergyCondition.m`: Creates movies of time evolution

## 5) Module Interactions & Dependencies

```mermaid
graph LR
    subgraph "How Modules Talk to Each Other"
        A[Metrics]
        B[Solver]
        C[Analyzer]
        D[Visualizer]
    end
    
    subgraph "Data Contracts"
        M_STRUCT[Metric Struct]
        E_STRUCT[Energy Struct]
        C_STRUCT[Condition Struct]
    end
    
    subgraph "Common Patterns"
        NARGIN[Parameter Defaults]
        GPU[GPU Detection]
        STRUCT[Struct Creation]
        CELL[Cell Arrays]
    end
    
    A -->|metric| M_STRUCT
    M_STRUCT --> B
    B -->|energy| E_STRUCT
    E_STRUCT --> C
    C -->|conditions| C_STRUCT
    C_STRUCT --> D
    
    NARGIN -.-> A
    NARGIN -.-> B
    NARGIN -.-> C
    GPU -.-> B
    GPU -.-> C
    STRUCT -.-> B
    STRUCT -.-> C
    CELL -.-> A
    CELL -.-> B
    
    classDef module fill:#90EE90,stroke:#333,stroke-width:2px
    classDef data fill:#87CEEB,stroke:#333,stroke-width:2px
    classDef pattern fill:#FFA500,stroke:#333,stroke-width:2px
    
    class A,B,C,D module
    class M_STRUCT,E_STRUCT,C_STRUCT data
    class NARGIN,GPU,STRUCT,CELL pattern
```

**Key Interaction Patterns:**
1. **Struct-Based Communication**: Modules pass MATLAB structs, not raw data
2. **Optional GPU**: Always provide CPU fallback
3. **Parameter Defaults**: Use nargin/nargout for flexibility
4. **Cell Array Tensors**: 4x4 cell arrays are the universal language

## 6) Configuration & Runtime Behavior

### Configuration Patterns

**Function Parameter Configuration** (Most Common):
```matlab
function result = myFunction(requiredParam, optionalParam1, optionalParam2)
    if nargin < 2
        optionalParam1 = defaultValue1;
    end
    if nargin < 3
        optionalParam2 = defaultValue2;
    end
end
```

**GPU Configuration Pattern**:
```matlab
if tryGPU && gpuDeviceCount > 0
    % Use GPU acceleration
    data = gpuArray(data);
else
    % Fall back to CPU
    tryGPU = 0;
end
```

**Grid Size Configuration**:
```matlab
% Always specify grid size as [t,x,y,z]
gridSize = [10, 100, 100, 100];  % Small time, large space
```

### Runtime Behavior

**Memory Management**:
- Large 4D arrays are created frequently
- No explicit memory cleanup (MATLAB handles it)
- Watch out for out-of-memory errors with large grids

**Error Handling**:
- Inconsistent patterns across modules
- Some functions use try-catch, others use error()
- Silent failures possible - always check outputs

**Performance Characteristics**:
- CPU: O(N⁴) complexity for N³ spatial grids
- GPU: 5-10x speedup for large grids (>50³)
- Memory bandwidth often the bottleneck

## 7) Developer Guidelines & Pitfalls

### Where to Add Code

**✅ GOOD Places to Add Code:**
- New metrics: `Metrics/yourNewMetric.m`
- New solvers: `Solver/yourNewSolver.m`
- New analysis: `Analyzer/yourNewAnalysis.m`
- New plots: `Visualizer/yourNewPlot.m`
- Utilities: `Utilities/yourUtility.m`

**❌ BAD Places to Add Code:**
- Don't modify core solver algorithms without deep physics knowledge
- Don't change tensor structure conventions
- Don't remove GPU fallback mechanisms
- Don't break the 4x4 cell array pattern

### Common Pitfalls

**The "Tensor Shape Trap"**:
```matlab
% WRONG - will break downstream functions
metric = zeros(4,4,gridSize);

% RIGHT - use cell arrays
metric = cell(4,4);
for i = 1:4
    for j = 1:4
        metric{i,j} = zeros(gridSize);
    end
end
```

**The "GPU Memory Trap"**:
```matlab
% WRONG - might run out of GPU memory
largeData = gpuArray(ones(1000,1000,1000,1000));

% RIGHT - check available memory first
g = gpuDevice;
availableMemory = g.AvailableMemory;
if availableMemory > requiredMemory
    gpuArray(data);
end
```

**The "Energy Condition Trap"**:
```matlab
% WRONG - assuming positive energy density
if energy.rho > 0
    % This might be wrong - check all conditions!
end

% RIGHT - use the analyzer functions
conditions = getEnergyConditions(energy, metric, 'Null');
if ~conditions.violated
    % Now you're sure
end
```

### Development Best Practices

**1. Always Provide CPU Fallback**:
```matlab
if tryGPU && gpuDeviceCount > 0
    % GPU code
else
    % CPU code - always provide this!
end
```

**2. Use Consistent Parameter Patterns**:
```matlab
function result = myFunction(required, optional1, optional2)
    % Handle defaults at the top
    if nargin < 2, optional1 = default1; end
    if nargin < 3, optional2 = default2; end
    
    % Your code here
end
```

**3. Return Structured Data**:
```matlab
% Good - return a struct with named fields
result.field1 = computedValue1;
result.field2 = computedValue2;
result.metadata = 'useful info';
```

**4. Document Your Physics**:
```matlab
% Add references to papers/equations
% Based on Alcubierre (2000) Eq. 3.2
% See https://arxiv.org/abs/gr-qc/0009013
```

## 8) Suggested Reading Order

**Week 1: Get Oriented**
1. Read this developer review completely
2. Run `Examples/1 Metrics/M1_First_Metric.mlx`
3. Study `Metrics/setMinkowski.m` (simplest metric)
4. Try modifying grid sizes and see what happens

**Week 2: Understand the Pipeline**
1. Work through `Examples/2 Solver/M2_Default_Metrics.mlx`
2. Study `Solver/getEnergyTensor.m` (focus on GPU patterns)
3. Run `Analyzer/getEnergyConditions.m` on your metrics
4. Try `Visualizer/plotTensor.m` with different slice planes

**Week 3: Deep Dive**
1. Pick a metric you're interested in (Alcubierre is good)
2. Trace through the entire pipeline with that metric
3. Study the physics in the comments and references
4. Try modifying parameters and observe changes

**Week 4: Start Contributing**
1. Identify a missing feature or improvement
2. Follow the patterns you've observed
3. Add your code in the appropriate module
4. Create an example showing your contribution

## 9) Glossary

**Alcubierre Metric**: The original warp drive spacetime model
**Christoffel Symbols**: Connection coefficients in curved spacetime
**Energy Conditions**: Physical constraints that "reasonable" matter should satisfy
**GPU Acceleration**: Using graphics cards for faster numerical computation
**Grid Size**: Discretization of spacetime (e.g., [10,100,100,100])
**Metric Tensor**: Mathematical object that defines distances in spacetime
**Stress-Energy Tensor**: Describes the distribution of matter and energy
**Warp Factor**: Parameter controlling the speed of the warp bubble

## 10) Diagram Legend & Severity Key

### Color Coding
- **Green**: Core modules and functions you can modify
- **Blue**: Data structures and interfaces
- **Orange**: Patterns and conventions to follow
- **Gray**: You (the developer) and your workflow

### Severity Tags in Code
```matlab
% [CRITICAL] - Don't break this or the system fails
% [HIGH] - Important pattern, follow carefully
% [MEDIUM] - Good practice, but system will survive
% [LOW] - Style preference, be consistent
```

---

*This developer review provides practical guidance for working with the WarpFactory codebase. For strategic and architectural analysis, refer to the Executive and Architect reviews.*
