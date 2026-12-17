# Aisha Salimgereyeva

I study Computer Engineering at Texas A&M and build tools for hardware verification. I research how reliably AI agents can help verify digital circuit designs at the register-transfer level.

[Portfolio](https://aishasalim.github.io/) · [LinkedIn](https://www.linkedin.com/in/aisha-salimgereyeva/) · [Email](mailto:aishasalimg@gmail.com)

## Projects

**[Cadproof](https://github.com/aishasalim/cadproof)** · Rust, Python, MCP<br>
I built Cadproof to catch mechanical problems when AI agents edit CAD models. In the [Raspberry Pi Pico example](https://github.com/aishasalim/cadproof/blob/main/docs/pico.md), it checks whether the mounting holes still line up, the lid clears the board and a USB plug can reach the connector.

**[64-bit ARMv8-style processor](https://github.com/aishasalim/single-cycle-armv8)** · Verilog, SystemVerilog, Python<br>
I built a single-cycle CPU and a Python assembler for its test programs. I used assertions and a self-checking testbench to verify the design, then wrote additional tests for registers the [coverage report](https://github.com/aishasalim/single-cycle-armv8/blob/main/docs/COVERAGE.md) showed I’d missed.

## Merged contributions

| Project | What I changed |
| --- | --- |
| Verilator | [Added multiple-driver checks for clocking block outputs](https://github.com/verilator/verilator/pull/7987) and [fixed a naming warning for parameters](https://github.com/verilator/verilator/pull/8226). |
| Verible | [Added an output path option](https://github.com/chipsalliance/verible/pull/2574) so the Kythe extractor can write indexing data to a file. |
| Intel ROHD | [Added an exception for duplicate interface port names](https://github.com/intel/rohd/pull/694). |
| cocotb | [Refocused the First and Combine tests](https://github.com/cocotb/cocotb/pull/5713) on the behavior of the wrappers. |
