# Task: Create or Update docs/QUICKSTART.md

You are working within an OPAL module repository.

Create or update `docs/QUICKSTART.md` to provide a complete, accurate, CLI-focused guide that teaches a new user how to install, configure, launch, and use the module.

The documentation must reflect the actual implementation, not merely its intended architecture.
## 1. Inspect the Repository

Before writing, inspect:

- README.md and existing documentation.
- pyproject.toml and dependency requirements.
- CLI implementation and available commands.
- OpenAPI contracts, if applicable.
- Configuration files, environment variables, and defaults.
- Existing examples and scripts.
- Tests demonstrating supported functionality.
- Service startup and shutdown mechanisms.
- Available engines, plugins, and optional integrations.

Inspect shared OPAL contracts when available.

Use the implementation as the source of truth when documentation and code disagree. Report any discrepancies.

Never invent commands, flags, functionality, configuration settings, or expected output.

## 2. Primary Objectives

The Quickstart must enable users to:

1. Understand what the module does.
    
2. Install the module from a clean environment.
    
3. Configure the module correctly.
    
4. Start the module, if applicable.
    
5. Perform multiple meaningful operations.
    
6. Verify that those operations succeeded.
    
7. Use optional hardware when supported.
    
8. Troubleshoot common problems.
    
9. Discover additional functionality.
    

The first working example should be achievable in approximately five minutes after installation, whenever practical.

There is no fixed document length limit. Optimize for usability, clarity, completeness, and minimal unnecessary complexity.

## 3. Required Document Structure

### Overview

Briefly explain:

- What the module does.
    
- Why someone would use it.
    
- What the reader will accomplish.
    

### Prerequisites

Document all required prerequisites, including:

- Supported operating systems.
    
- Python versions.
    
- Operating-system dependencies.
    
- Required libraries and utilities.
    
- Hardware requirements.
    
- External services, when necessary.
    

Distinguish required dependencies from optional ones.

### Installation

Provide complete installation instructions.

Include:

1. Obtaining the source code.
    
2. Creating a Python virtual environment.
    
3. Activating the environment.
    
4. Installing dependencies.
    
5. Installing the module.
    
6. Verifying installation.
    

Use the repository's actual supported installation mechanism.

Prefer copy-and-paste commands.

Do not assume a package is available on PyPI unless verified.

### Initial Configuration

Explain how to configure the module.

Include:

- Default settings.
    
- Configuration file locations.
    
- Relevant environment variables.
    
- Required initialization procedures.
    
- Optional configuration changes.
    

Prefer default configurations whenever possible.

Avoid unnecessary setup.

### Starting the Module

If the module operates as a service, demonstrate:

- Starting it.
    
- Confirming operational status.
    
- Stopping it.
    
- Restarting it, if supported.
    

Use only implemented CLI commands.

### First Working Example

Provide the simplest meaningful example that demonstrates the module's primary capability.

Requirements:

- Use public CLI commands.
    
- Minimize external dependencies.
    
- Prefer hardware-independent inputs when possible.
    
- Describe the expected behavior.
    
- Explain how to verify success.
    

The example must exercise real functionality, not merely demonstrate startup.

### Additional Examples

Provide multiple progressively more capable examples demonstrating important functionality.

Organize them from simplest to most advanced.

Each example must contain:

1. Purpose.
    
2. Prerequisites, if any.
    
3. Exact CLI commands.
    
4. Expected results.
    
5. Verification procedure.
    

Choose examples based on the module's actual capabilities.

Avoid redundant demonstrations.

### Hardware Examples

When the module supports physical hardware, provide both:

**Hardware-independent examples**

Use sample files, software devices, simulated inputs, or other supported alternatives.

**Real-hardware examples**

Demonstrate the same or related operations using supported physical devices.

Clearly distinguish the two workflows.

Do not require hardware for examples that can operate without it.

### Engines and Plugins

When applicable, explain:

- How to discover available engines.
    
- How to select an engine.
    
- How to discover available plugins.
    
- How to configure or select plugins.
    
- How to verify that the selected implementation works.
    

Use actual supported CLI commands.

Demonstrate the default engine before introducing alternatives.

Do not include extensive comparisons.

### Configuration Examples

Demonstrate important configuration operations using the implemented CLI.

Use the shared OPAL configuration conventions where implemented.

Do not assume that proposed contract changes are already present.

### Troubleshooting

Provide a concise table containing:

|Problem|Possible Cause|Resolution|
|---|---|---|

Cover common installation, configuration, startup, and execution failures.

Include only verified or well-supported troubleshooting guidance.

### Next Steps

Link to relevant documentation, including:

- README.md
    
- CLI reference
    
- Configuration reference
    
- Engine and plugin documentation
    
- Examples
    
- Architecture documentation
    

Verify that links exist.

## 4. CLI-Only Requirement

All executable examples must use the module's public CLI.

Do not include:

- curl examples.
    
- Raw HTTP requests.
    
- REST endpoint examples.
    
- Python API examples.
    
- Direct internal function calls.
    

CLI commands may internally communicate through REST, sockets, or other transports.

The Quickstart should not expose those implementation details unless necessary to explain configuration or troubleshooting.

If a capability has no CLI support, report that limitation rather than substitute another interface.

## 5. OPAL Architectural Principles

Respect the following conventions.

### Standalone Operation

Prefer demonstrating independent module operation.

Do not introduce unnecessary dependencies on other OPAL modules.

### Consistent Terminology

Use consistent terminology for:

- Modules.
    
- Engines.
    
- Plugins.
    
- Configuration.
    
- Sessions.
    
- Events.
    
- Tasks.
    
- Devices.
    

Follow repository-specific definitions when necessary.

### Shared Contracts

When shared OPAL contracts apply, ensure documented commands and concepts remain consistent with implemented contracts.

Report inconsistencies rather than silently working around them.

### Minimal Complexity

Prefer the simplest supported workflow.

Do not introduce unnecessary components, infrastructure, dependencies, or architectural concepts.

### Progressive Learning

Structure examples so users move naturally from basic operations to more advanced capabilities.

Avoid forcing users to understand the entire OPAL architecture before accomplishing something useful.

## 6. Writing Standards

- Write clear, concise English.
    
- Use descriptive headings.
    
- Prefer executable commands over lengthy explanations.
    
- Explain unfamiliar concepts briefly.
    
- Use fenced code blocks with appropriate language identifiers.
    
- Provide meaningful expected results.
    
- Avoid unexplained placeholders.
    
- Avoid machine-specific paths.
    
- Prefer Linux-compatible instructions.
    
- Identify platform-specific requirements.
    
- Avoid duplication of detailed reference material.
    
- Do not invent features.
    
- Do not impose arbitrary document length limits.
    

The document should be approachable by someone unfamiliar with OPAL but comfortable using a command-line interface.

## 7. Validation Requirements

Validate the Quickstart during generation.

For each CLI example:

1. Confirm that the command exists.
    
2. Confirm that flags and arguments are correct.
    
3. Confirm that referenced configuration settings exist.
    
4. Execute the command when practical.
    
5. Check actual behavior against documented expectations.
    
6. Verify generated files or other observable results.
    
7. Record any execution failures.
    

Also verify:

- Installation instructions.
    
- Relative documentation links.
    
- Configuration references.
    
- Example file paths.
    
- Engine and plugin names.
    
- Startup and shutdown commands.
    

Do not claim successful execution when commands were not actually run.

If hardware or dependencies prevent validation, identify the limitation.

Do not modify application code to make the documentation work.

## 8. Deliverables

Create or update:

`docs/QUICKSTART.md`

Do not modify unrelated files.

After completing the task, provide a concise report containing:

### Documentation Summary

Describe what was created or changed.

### Covered Capabilities

List the major operations demonstrated.

### Validation Results

Report:

- Total CLI commands reviewed.
    
- Commands executed.
    
- Commands passed.
    
- Commands failed.
    
- Commands not executed.
    
- Reasons for incomplete validation.
    

### Discovered Issues

Identify discrepancies between:

- Documentation.
    
- CLI behavior.
    
- OpenAPI contracts.
    
- Configuration.
    
- Actual implementation.
    

### Recommendations

Provide up to five recommendations that would materially improve the module's usability or documentation.

Do not implement recommendations without authorization.

## 9. Acceptance Criteria

The task is complete when:

- `docs/QUICKSTART.md` exists.
    
- Installation instructions are complete.
    
- All executable examples use the CLI.
    
- Multiple meaningful operations are demonstrated.
    
- Hardware-independent examples are included when supported.
    
- Real-hardware examples are included when applicable.
    
- Commands match implemented functionality.
    
- Expected results are explained.
    
- Validation has been performed where practical.
    
- Documentation links are valid.
    
- Limitations are disclosed.
    
- No unrelated application code has been changed.
    

## Guiding Principle

A Quickstart should take a user from no familiarity with a module to successfully performing its most important operations.

It should teach by doing, progressively introduce capabilities, and demonstrate the real behavior of the implemented software.

**Make the module easy to learn, easy to use, and easy to verify.**