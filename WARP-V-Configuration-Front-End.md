# WARP-V Configuration Front-End Project Outline

This page outlines a project to create an online front-end for configuring WARP-V and deploying it using 1st CLaaS. (It is not clear whether this project should be part of this WARP-V repo, the 1st CLaaS repo, or its own repo.)

## Phase 1: Configuration

WARP-V is configurable via parameters in the code. These parameters take the form of M4 macro preprocessor defines. For example:

```
m4_default(['M4_BRANCH_PRED'], ['fallthrough'])
```

Other configurations include pipeline staging, and support for M, F, and B extensions, as well as parameters for many-core.

These parameters will evolve over time, so it is important that the configuration front-end be easy to extend for someone who is not proficient with web technologies. There may be an opportunity to leverage an existing open-source settings panel with a well-documented API for defining parameters, though we'll want the GUI for some parameters to be custom. Perhaps a JSON parameter spec should be used as input.

The configuration front-end will produce JSON output characterizing the configuration.

### Configuration JSON

Here is a sketch of some example JSON describing a CPU configuration:

```
{ "": ...
}
```

## Phase 2: TL-Verilog
 
JSON CPU configuration will be translated to a main TL-Verilog file that produces a WARP-V core with the given configuration. This translation will be performed by a microservice that receives a GET or POST request with a JSON configuration parameter and returns the TL-Verilog code. With this, the output of the front-end can be updated to also produce a URL that will load the configured CPU in Makerchip.

## Phase 3: Assembly Code

The pre-existing WARP-V example app in 1st CLaaS provides a front-end capable of assembling assembly code via the built-in WARP-V assembler by calling SandPiper SaaS with TL-V code that references a WARP-V include file. This binary code can then be delivered to a WARP-V microservice.

This assembler front-end should be incorporated into the configuration front-end, where the assembly code becomes part of the configuration, to generate a CPU with a hard-coded program. (The WARP-V assembler is only available for RISC-V configurations, today.)

The pre-existing flow should also be supported, where the code is assembled and then loaded into the CPU's instruction memory via the 1st CLaaS WebSocket.

## Phase 4: Versioning WARP-V

The WARP-V codebase on which the 1st CLaaS build operates and the WARP-V used by the front-end configuration and assembler should be the same.

## Phase 5: Deployment via Front-End

Let's hold off on this. If we can load in Makerchip, we should focus on general deployment via Makerchip. We could, however, provide clear instructions and automation for bundling the CPU as a 1st CLaaS app.

## Phase 6: Marketing

Provide a great landing page and make noise on social media.

## Phase 7: Better GUI

For pipeline staging we could provide a GUI like:

![Pipeline Diagram](https://drive.google.com/file/d/1iuKyrvTMSQGl-dYlskFH2Xl_qeYZJiQ8/view?usp=sharing)

We could also consider using these parameters in a simplified mock-up CPU to using SandPiper SaaS to generate logic diagrams from configured code.