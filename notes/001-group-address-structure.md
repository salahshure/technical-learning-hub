## A clean KNX group-address structure

A group address is easier to maintain when its structure answers three questions:

1. **Where?** — floor or area
2. **What function?** — lighting, shading, heating, status
3. **Which object?** — the specific light, blind, or room

Example with a three-level structure:

- `1/1/1` — Ground floor / Lighting / Living-room ceiling light, switch
- `1/1/2` — Ground floor / Lighting / Living-room ceiling light, status
- `1/2/1` — Ground floor / Shading / Living-room blind, up/down
- `1/2/2` — Ground floor / Shading / Living-room blind, stop/step

Keeping command and status addresses next to each other makes ETS projects easier to read, troubleshoot, and hand over. The exact scheme matters less than using it consistently and documenting it in the project.
