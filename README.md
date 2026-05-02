# Framework Plugs

![Cover](cover.png)

Two-phase Framework procedure showing how to use plugs for persistent resources like test instruments.

## What's Inside

- `procedure.yaml`: declares a `Power Supply` plug used by both phases
- `instruments/power_supply.py`: mock programmable power supply class
- `phases/set_voltage.py`: configures the power supply
- `phases/measure_output.py`: reads voltage and validates against limits
- `pyproject.toml`: uv-managed Python project

## Use This Template

Clone it from the **New Procedure** flow in TofuPilot. TofuPilot creates the repository in your account, links a procedure, builds the first deployment, and pushes it to a station.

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

## Key Concepts

- **Plugs**: long-lived resources (instruments, sockets, hardware handles) instantiated once and shared across phases
- **Lifecycle**: `__init__` runs at start, `__del__` runs at teardown
- **Injection**: declare a plug in YAML; phases receive it as an argument by parameter name

## Next Steps

See the [TofuPilot guides](https://www.tofupilot.com/guides) for more templates.
