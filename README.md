# MVAI Pattern Demo

> **Model-View-Agent-Interface**: A software architecture pattern for AI-first applications

[![Paper](https://img.shields.io/badge/Paper-Zenodo-blue)](https://zenodo.org/records/17497688)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This repository demonstrates the MVAI pattern introduced in the paper "[MVAI: Model-View-Agent-Interface](https://zenodo.org/records/17497688)" by Mohammad Omar.

## Overview

MVAI extends traditional Model-View patterns (MVC, MVVM) for AI-first applications by adding:
- **Agent Layer**: AI reasoning and orchestration
- **Interface Layer**: Explicit contracts and observability

This separation enables applications that combine non-deterministic AI reasoning with deterministic business logic while maintaining testability, reliability, and auditability.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     View Layer (V)                       │
│        Presentation & User Interfaces                    │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                   Agent Layer (A)                        │
│        AI Reasoning & Orchestration                      │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                 Interface Layer (I)                      │
│           Contracts & Protocols                          │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                   Model Layer (M)                        │
│          Business Logic & Data                           │
└─────────────────────────────────────────────────────────┘
```

## Case Studies

This repository includes three complete implementations:

1. **E-Commerce Customer Support** - AI-powered customer service with refunds, tracking, and knowledge base
2. **Enterprise Workflow Automation** - Employee onboarding orchestration across multiple systems
3. **Financial Analysis Assistant** - Portfolio analysis with deterministic calculations and AI insights

## Quick Start

### Prerequisites

- Python 3.9+
- OpenAI API key (or Anthropic Claude API key)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/mvai-pattern-demo.git
cd mvai-pattern-demo

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env and add your API keys
```

### Run Examples

```bash
# Run the e-commerce customer support demo
python examples/ecommerce_support.py

# Run the enterprise workflow demo
python examples/enterprise_workflow.py

# Run the financial analysis demo
python examples/financial_analysis.py

# Run all tests
pytest tests/
```

## Project Structure

```
mvai-pattern-demo/
├── core/
│   ├── agent.py          # Base Agent layer implementation
│   ├── interface.py      # Base Interface layer implementation
│   └── model.py          # Base Model layer implementation
├── examples/
│   ├── ecommerce/        # Case Study 1: Customer Support
│   │   ├── model.py      # Business logic (orders, refunds, etc.)
│   │   ├── interface.py  # Tool schemas
│   │   ├── agent.py      # AI orchestration
│   │   └── view.py       # Chat interface
│   ├── enterprise/       # Case Study 2: Workflow Automation
│   │   ├── model.py      # HR, IT, Payroll services
│   │   ├── interface.py  # Workflow tools
│   │   ├── agent.py      # Workflow orchestrator
│   │   └── view.py       # Slack bot interface
│   └── finance/          # Case Study 3: Financial Analysis
│       ├── model.py      # Portfolio & risk calculations
│       ├── interface.py  # Analysis tools
│       ├── agent.py      # Analysis orchestrator
│       └── view.py       # Analyst dashboard
├── tests/
│   ├── test_model.py     # Model layer tests (deterministic)
│   ├── test_interface.py # Interface contract tests
│   ├── test_agent.py     # Agent behavior tests (mocked)
│   └── test_integration.py # Integration tests
├── docs/
│   ├── architecture.md   # Detailed architecture guide
│   ├── testing.md        # Testing strategies
│   └── migration.md      # Migration from existing systems
├── requirements.txt
├── .env.example
└── README.md
```

## Key Concepts

### Model Layer
- **Responsibility**: Deterministic business logic and data
- **Testing**: Traditional unit tests with 100% coverage
- **Characteristics**: No AI dependencies, predictable behavior

### Agent Layer
- **Responsibility**: AI reasoning, intent understanding, tool orchestration
- **Testing**: Behavior tests with mocked LLM responses
- **Characteristics**: Non-deterministic, stateful, adaptive

### Interface Layer
- **Responsibility**: Contracts between Agent and Model
- **Testing**: Contract conformance tests
- **Characteristics**: Explicit schemas, versioned, observable

### View Layer
- **Responsibility**: Presentation and user interaction
- **Testing**: UI/presentation logic tests
- **Characteristics**: Multiple implementations (web, mobile, API, chat)

## Testing Strategy

MVAI enables comprehensive testing at three levels:

```bash
# Level 1: Component tests (isolated)
pytest tests/unit/

# Level 2: Integration tests (partial mocking)
pytest tests/integration/

# Level 3: End-to-end tests (golden prompts)
pytest tests/e2e/
```

## Anti-Patterns to Avoid

1. ❌ **Business Logic in Agent** - Keep business rules in Model
2. ❌ **Direct Model-View Communication** - Route through Agent when AI reasoning is needed
3. ❌ **Agent Dependency in Model** - Model should never call Agent
4. ❌ **Prompt Injection Vulnerability** - Sanitize inputs and use proper framing

## When to Use MVAI

✅ **Use MVAI when:**
- AI orchestrates multiple backend operations
- Mix of AI reasoning and deterministic business rules
- Need systematic testing and observability
- Business-critical accuracy required
- Building for long-term maintainability

❌ **Don't use MVAI when:**
- Single, isolated AI feature
- No deterministic business logic
- Simple prototyping/MVP phase
- Read-only, stateless operations

## Documentation

- [Architecture Guide](docs/architecture.md) - Detailed design decisions
- [Testing Guide](docs/testing.md) - Comprehensive testing strategies
- [Migration Guide](docs/migration.md) - Moving from existing systems
- [API Reference](docs/api.md) - Complete API documentation

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Citation

If you use MVAI in your research or project, please cite:

```bibtex
@article{omar2025mvai,
  title={MVAI: Model-View-Agent-Interface: An Architectural Pattern for AI-First Applications},
  author={Omar, Mohammad},
  year={2025},
  url={https://zenodo.org/records/17497688}
}
```

## Resources

- 📄 [Paper on Zenodo](https://zenodo.org/records/17497688)
- 💬 [Discussions](https://github.com/yourusername/mvai-pattern-demo/discussions)
- 🐛 [Issue Tracker](https://github.com/yourusername/mvai-pattern-demo/issues)
- 📧 [Contact](mailto:your.email@example.com)

## Acknowledgments

Thanks to all early adopters and contributors who helped refine the MVAI pattern through real-world application."
