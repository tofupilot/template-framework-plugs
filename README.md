# Framework Plugs

![Cover](cover.png)

Persistent resources like test instruments.

## What's Inside

- `procedure.yaml`: declares a `Power Supply` plug used by both phases
- `instruments/power_supply.py`: mock programmable power supply class
- `phases/set_voltage.py`: configures the power supply
- `phases/measure_output.py`: reads voltage and validates against limits
- `pyproject.toml`: uv-managed Python project

## Get Started

1. Sign up for a free TofuPilot account at [tofupilot.app](https://www.tofupilot.app/auth/signup).
2. Open the **New Procedure** flow in the dashboard and clone this template.
3. Follow the dashboard's instructions to set up a station and run the procedure.

For deeper guides, see the [TofuPilot docs](https://www.tofupilot.com/docs/framework).

## Structure

```
.
├── procedure.yaml
├── instruments/
│   └── power_supply.py
├── phases/
│   ├── set_voltage.py
│   └── measure_output.py
├── pyproject.toml
└── README.md
```
