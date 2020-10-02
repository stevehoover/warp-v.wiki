# WARP-V Configuration Front-End Project Outline

This page outlines a project to create an online front-end for configuring WARP-V and deploying it using 1st CLaaS. (It is not clear whether this project should be part of this WARP-V repo, the 1st CLaaS repo, or its own repo.)

## Phase 1: Configuration

WARP-V is configurable via parameters in the code. These parameters take the form of M4 macro preprocessor defines. For example:

```
m4_default(['M4_BRANCH_PRED'], ['fallthrough'])
```

Other configuration includes pipeline staging, and support for M, F, and B extensions, as well as parameters for many-core.

These parameters will evolve over time, so it is important that the configuration front-end be easy to extend for someone who is not proficient with web technologies. There may be an opportunity to leverage an existing open-source settings panel with a well-documented API for defining parameters. Perhaps a JSON parameter spec should be used as input.

The configuration front-end will produce JSON output characterizing the configuration.

## Phase 2: TL-Verilog
 
JSON CPU configuration will be translated to a main TL-Verilog file that produces a WARP-V core with the given configuration. This translation will be performed by a microservice that receives a GET request with a JSON configuration parameter and returns the TL-Verilog code. With this, the output of the front-end can be updated to also produce a URL that will load the configured CPU in Makerchip.

## Phase 3: Assembly Code

The pre-existing WARP-V example app in 1st CLaaS provides a front-end capable of assem...