# Hermes_test

A test repository for Hermes Agent integration testing. This project provides a sandbox environment for validating Hermes Agent behaviors, integrations, and workflows.

## Description

Hermes_test serves as a controlled environment to exercise the Hermes Agent across representative scenarios. It is intended for development, regression testing, and experimentation — not for production use.

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-org/Hermes_test.git
cd Hermes_test
```

If the project includes language-specific dependencies, install them with the appropriate package manager:

```bash
# Python
pip install -r requirements.txt

# Node.js
npm install
```

## Usage

Basic usage example:

```bash
# Run the default test suite
./run-tests.sh

# Execute a specific integration scenario
hermes-test run --scenario basic
```

For more advanced configurations, refer to the scenario files inside the `scenarios/` directory.

## Hermes Integration with Claude Code

This project demonstrates standard Hermes integration patterns with Claude Code:

### Standard Integration Methods

#### Method 1: Print Mode (Recommended for Automation)
```bash
claude -p "Your task here" --max-turns 10 --allowedTools "Read,Edit,Bash"
```
- Non-interactive execution
- Exits when task completes
- Perfect for CI/CD pipelines
- Structured JSON output

#### Method 2: Interactive PTY via tmux
```bash
# Start tmux session
tmux new-session -d -s claude-work -x 140 -y 40

# Launch Claude Code
tmux send-keys -t claude-work 'cd /path/to/project && claude' Enter

# Send task
tmux send-keys -t claude-work 'Refactor the auth module' Enter

# Monitor progress
tmux capture-pane -t claude-work -p -S -50
```
- Full conversational REPL
- Use slash commands (`/review`, `/plan`, etc.)
- Real-time interaction

### Prerequisites

**Installation:**
```bash
npm install -g @anthropic-ai/claude-code
```

**Authentication:**
```bash
claude auth login  # Browser OAuth
# OR
claude auth login --console  # API key billing
```

### Usage Examples

```bash
# Create a new file
claude -p "Create a basic Python structure with main.py" --max-turns 2 --allowedTools "Write"

# Run tests
claude -p "Execute the test suite and report results" --max-turns 5 --allowedTools "Bash,Read"

# Code review
claude -p "Review all Python files for security issues" --max-turns 3 --allowedTools "Read,Bash"
```

For more details, see the [claude-code skill documentation](https://hermes-agent.nousresearch.com/docs/skills/claude-code).

## Project Structure

```
Hermes_test/
├── README.md           # This file
├── LICENSE             # MIT license
├── scenarios/          # Integration test scenarios
├── fixtures/           # Test data and mock payloads
├── scripts/            # Helper scripts for setup and execution
└── tests/              # Automated test cases
```

## License

This project is licensed under the MIT License. See the `LICENSE` file for the full text.

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository and create a feature branch (`git checkout -b feature/my-change`).
2. Make your changes with clear, focused commits.
3. Ensure existing tests pass and add new ones where appropriate.
4. Open a pull request describing the change and its motivation.

Please keep changes scoped and follow the existing code style. For larger proposals, open an issue first to discuss the approach.
