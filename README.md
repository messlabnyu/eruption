# Eruption: LAVA's exploit module
This python package is an extension to LAVA. It reads the outputs of Rode0Day generated Tarballs and utilizing an AI agent to create an exploit.

However, given AI guardrails issues, it was decided to keep the exploit component seperate to avoid any LAVA work utilizing an agent accidentally tripping up because it clearly sees some components are for exploit development, even if on synthetic bugs.

## Assumptions
This assumes you already created tarballs for Rode0Days competition in `~/rode0day/` 


## Usage
