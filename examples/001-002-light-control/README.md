# Practical example: switch a light and read its status

This example belongs to the first two notes: group-address structure and keeping commands separate from status feedback.

## ETS group addresses

| Address | Use | Data type |
|---|---|---|
| `1/1/1` | Living-room ceiling light, switch command | DPT 1.001 |
| `1/1/2` | Living-room ceiling light, status feedback | DPT 1.001 |

In ETS, link the actuator switch object to `1/1/1` and its status object to `1/1/2`. The wall switch only sends the command; the actuator reports the real state.

## Run the code

```bash
pip install xknx
python light_control.py
```

The code switches the light on, waits two seconds, prints the status, then switches it off. Run it only on a KNX/IP installation you are allowed to control.
