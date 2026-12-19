# Subnet Calculator

A C implementation of IPv4 subnet calculation comparing three different parsing approaches:
- **Approach A**: `sscanf`
- **Approach B**: `inet_pton`
- **Approach C**: Bytewise parsing

## Structure

```
subnet-calculator/
├── README.md
├── Makefile
├── src/
│   ├── approach_a_sscanf.c
│   ├── approach_b_inet_pton.c
│   └── approach_c_bytewise.c
├── tests/
│   └── run_tests.sh
└── docs/
    └── images/
        ├── output_a.png
        ├── output_b.png
        └── output_c.png
```

## Build & Test

```bash
make
./tests/run_tests.sh
```
# subnet-calculator
