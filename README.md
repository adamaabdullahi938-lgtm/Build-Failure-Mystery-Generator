# Build Failure Mystery Generator

A decentralized smart contract system designed to synthesize flakiness across layers for artisanal, unreproducible failures in continuous integration environments.

## Overview

The Build Failure Mystery Generator is a sophisticated smart contract platform built on the Stacks blockchain using Clarity. This system orchestrates and manages unpredictable build failures that only manifest under specific conditions, creating valuable chaos engineering scenarios for testing resilience and debugging capabilities.

## Architecture

The system consists of two primary smart contracts that work independently to generate different types of build failures:

### 1. Heisen-Flake Orchestrator
This contract manages CI-specific failures that are notoriously difficult to reproduce in local development environments. It specializes in generating error code 137-ish failures accompanied by helpful blank logs, mimicking real-world memory exhaustion scenarios.

**Key Features:**
- Failure tracking and probability management
- CI environment detection simulation
- Error code generation with varying severity levels
- Blank log generation for maximum confusion
- Historical failure pattern analysis

### 2. Transitive Dependency Roulette
This contract governs the chaotic world of indirect dependency management, randomly selecting unstable dependency versions based on temporal patterns like day of the week.

**Key Features:**
- Dependency version management (latest-prealpha variants)
- Temporal-based randomization (alternate Tuesday logic)
- Dependency chain tracking
- Version history and rollback capabilities
- Failure attribution system

## Technical Specifications

- **Blockchain:** Stacks
- **Smart Contract Language:** Clarity
- **Contract Architecture:** Independent, non-interacting contracts
- **No Cross-Contract Calls:** Each contract operates autonomously
- **No Trait Usage:** Pure Clarity implementation

## Use Cases

1. **Chaos Engineering:** Intentionally introduce failures to test system resilience
2. **Developer Training:** Help teams learn debugging skills with unpredictable failures
3. **CI/CD Testing:** Validate failure handling and recovery mechanisms
4. **Dependency Auditing:** Track and analyze dependency-related failures

## Smart Contract Features

Both contracts implement:
- Secure ownership and access control
- State management for failure scenarios
- Event logging for failure tracking
- Configurable parameters for customization
- Read-only functions for querying state
- Public functions for triggering failures

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
git clone <repository-url>
cd Build-Failure-Mystery-Generator
npm install
```

### Development

```bash
# Check contract syntax
clarinet check

# Run tests
clarinet test

# Open Clarinet console
clarinet console
```

## Contract Interactions

### Heisen-Flake Orchestrator
- Initialize failure scenarios
- Configure error code ranges
- Query failure history
- Simulate CI environment conditions

### Transitive Dependency Roulette
- Register dependencies
- Set temporal rules
- Query dependency versions
- Trigger version roulette

## Security Considerations

- All contracts implement proper authorization checks
- State changes are validated before execution
- No external dependencies or trait imports
- Pure Clarity implementation ensures predictable behavior

## Testing

Comprehensive test suites are provided for both contracts:
- Unit tests for individual functions
- Integration tests for complete workflows
- Edge case testing for boundary conditions

## Contributing

This project follows standard Clarity development practices. Please ensure all contracts pass `clarinet check` before submitting changes.

## License

MIT

## Disclaimer

This system is designed for testing and chaos engineering purposes. Use responsibly and only in appropriate development/testing environments.
