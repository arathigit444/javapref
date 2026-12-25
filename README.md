# JavaPerf

**LLVM-Based Performance Analysis and Optimization Suggestions for Java Applications**

JavaPerf is a project presented as a Java-based tool for analysing Java applications and identifying potential performance inefficiencies using a custom LLVM analysis pass.

- **Institution:** JSS Academy of Technical Education, Bengaluru
- **Department:** Computer Science and Engineering
- **Subject:** Object Oriented Programming Using Java
- **Guide:** Dr. Pradeep H. K.

## Team Members

| Sr. No. | Name |
| :---: | :--- |
| 1 | Ananya Baadkar |
| 2 | Akshatha K H |
| 3 | D Arathi |
| 4 | Bhavana S |

## Project Overview

JavaPerf aims to examine the internal structure of supported Java programs, identify selected performance-related patterns, and present findings in a readable report.

The presentation describes these analysis goals:

- Identify nested loops and repeated work.
- Examine computationally significant instructions.
- Inspect memory load and store operations.
- Review function calls and call patterns.
- Detect redundant computations and highlight possible optimization opportunities.

## High-Level Workflow

1. **Input Java program:** Provide a Java application for analysis.
2. **Conversion to LLVM IR:** A compatible Java-to-LLVM frontend converts supported Java code into LLVM Intermediate Representation.
3. **LLVM pass analysis:** A custom analysis pass examines the generated IR for selected patterns.
4. **Report generation:** The Java-side report component presents findings and possible suggestions.

> The presentation describes this as the intended workflow. The exact frontend, build commands, supported Java features, and report implementation should be documented from the team's actual source code before claiming that the complete pipeline is runnable.

## Example Analysis: Repeated Computation

The presentation uses a nested-loop example in which `base * rate` is calculated inside the inner loop even though the values do not change. Moving that calculation outside the loops is shown as a potential optimization.

JavaPerf is described as identifying this opportunity and suggesting an improvement. It does not guarantee or automatically perform the optimization. Any actual performance improvement should be verified through benchmarking.

## Role of LLVM

LLVM provides the compiler infrastructure and intermediate representation used by the custom analysis pass. The pass inspects generated LLVM IR and identifies selected performance-related patterns.

## Project Documentation

- [Project presentation (PDF)](docs/JavaPerf_Presentation.pdf)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| `README.md` | Project overview and documentation |
| `docs/JavaPerf_Presentation.pdf` | Team presentation |
| `src/` | Add the team's actual LLVM pass and related source files here |
| `tests/` | Add the team's actual test programs and test instructions here |

## Build and Run

Build and execution instructions are not included here because the presentation does not specify the exact LLVM version, Java-to-LLVM frontend, build configuration, or run commands. Add verified commands from the team's implementation before publishing this section.

## Future Scope

- Support more Java language features.
- Add more advanced LLVM analysis passes.
- Integrate with Java IDEs.
- Compare static findings with runtime profiling.
- Generate more detailed optimization recommendations.
