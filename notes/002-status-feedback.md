## Keep KNX status feedback separate from commands

A common KNX mistake is using the same group address for both a command and its status feedback. It may work in a small test, but it quickly makes visualization, logic, and troubleshooting harder.

A cleaner approach is to keep them separate:

- `1/1/1` — Living-room ceiling light, switch command
- `1/1/2` — Living-room ceiling light, status feedback

The wall switch or visualization sends the command to `1/1/1`. The actuator reports the actual output state on `1/1/2`.

This separation matters when more than one device can control the same light. The status address should show what the actuator is really doing, not simply repeat the last button press. It also makes ETS diagnostics clearer: you can see whether the problem is the command, the actuator, or the feedback path.
