# satellite-onboard-computer

```
satellite-onboard-computer/
├── .github/                # CI/CD pipelines (STRICT static analysis, hardware-in-the-loop tests)
├── docs/                   # Architectural design, interface control documents (ICDs)
├── drivers/                # Hardware Abstraction Layer (HAL) for sensors, actuators, transceivers
├── flight-software/        # Core flight application logic
│   ├── telecommand/        # Uplink decoding and parsing
│   ├── telemetry/          # Downlink packet generation and health monitoring
│   └── thermal-power/      # Subsystem state machines
├── lib/                    # Validated, zero-allocation custom libraries
├── tests/                  # Unit tests, integration tests, and fault-injection suites
├── tools/                  # Ground segment simulators and flashing scripts
├── CHANGELOG.md            # Mandatory audit trail of every change
├── LICENSE
└── README.md               # The project entry point and guardrails
