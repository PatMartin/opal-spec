# OPAL Configuration Architecture Standardization

## Objective

Review and refactor the current module's configuration architecture to conform to the common OPAL configuration principles defined below.

The resulting implementation should be simple, consistent, maintainable, secure, testable, and portable across standalone, embedded, and distributed deployments.

Preserve existing functionality and established OPAL conventions unless a change provides a demonstrable architectural improvement.

## 1. Architectural principles

Adhere to the following principles:

- YAML describes the application.
    
- Environment variables describe its deployment.
    
- CLI arguments describe its invocation.
    
- Pydantic defines and validates its configuration schema.
    
- Configuration management must not require an external service.
    
- Simplicity should take precedence over speculative extensibility.
    
- Maintain a single authoritative configuration implementation shared by the REST API, CLI, SPA, and embedded application.
    
- Do not introduce new abstractions unless they provide meaningful value.
    

## 2. Configuration responsibilities

Separate configuration into the following categories:

|Category|Mechanism|
|---|---|
|Application defaults|Python/Pydantic|
|Persistent application configuration|YAML|
|Bootstrap configuration|Environment variables|
|Deployment overrides|Environment variables|
|Local development overrides|Optional `.env` file|
|Invocation-specific overrides|CLI arguments|
|Secrets|Environment variables or external secret providers|
|Runtime configuration|Validated Python objects|

YAML shall be the primary persistent configuration format.

Dotenv shall be optional and shall not be required for normal application operation.

Do not maintain multiple competing persistent configuration formats.

## 3. Configuration precedence

Implement the following precedence consistently, from highest to lowest priority:

```
CLI arguments
    ↓
Operating system environment variables
    ↓
.env file
    ↓
YAML configuration
    ↓
Application defaults
```

Requirements:

- Higher-priority sources override lower-priority sources.
    
- Operating system environment variables must never be inadvertently overwritten by dotenv.
    
- Configuration precedence must be deterministic.
    
- Only explicitly supplied CLI arguments shall override other configuration sources.
    
- Unspecified CLI arguments must not override configured values.
    
- Configuration source selection and precedence must be documented.
    
- Do not introduce additional configuration layers without justification.
    

## 4. Configuration schema

Maintain a single authoritative, strongly typed configuration schema for the module.

Prefer:

- `pydantic` for schema definition and validation.
    
- `pydantic-settings` for configuration source management where appropriate.
    
- `PyYAML` for YAML serialization and deserialization.
    
- `python-dotenv` for optional dotenv support where needed.
    

Do not introduce redundant dependencies when existing libraries already provide the required functionality.

The configuration schema shall:

- Define explicit data types.
    
- Define reasonable defaults.
    
- Define required and optional settings.
    
- Validate ranges, enumerations, and constraints.
    
- Support hierarchical configuration.
    
- Support cross-field validation where necessary.
    
- Reject unknown properties unless explicitly supported by an extensibility contract.
    
- Produce clear and actionable validation errors.
    

Avoid duplicating configuration defaults or validation logic across the application.

## 5. Environment variable conventions

Use consistent, uppercase, module-qualified environment variable names.

For example:

```
OPAL_LISTEN_CONFIG=/etc/opal/listen.yaml
OPAL_LISTEN_SERVER__HOST=127.0.0.1
OPAL_LISTEN_SERVER__PORT=8101
OPAL_LISTEN_LOGGING__LEVEL=INFO
OPAL_LISTEN_EVENTS__ENABLED=false
```

Use a consistent delimiter for nested configuration properties.

The corresponding YAML would be:

```
server:
  host: 127.0.0.1
  port: 8101

logging:
  level: INFO

events:
  enabled: false
```

Requirements:

- Prevent environment variable naming collisions between OPAL modules.
    
- Preserve established environment variable conventions where practical.
    
- Identify and document any proposed naming changes.
    
- Support appropriate type conversion and validation.
    
- Do not silently ignore invalid values for recognized environment variables.
    
- Do not introduce arbitrary environment variable substitution within YAML unless an established requirement justifies it.
    

The names above are illustrative. Reconcile them with existing OPAL standards before adopting them.

## 6. Stored versus effective configuration

Explicitly distinguish between stored configuration and effective configuration.

**Stored configuration** represents persistent, user-managed configuration.

**Effective configuration** represents the validated configuration currently used by the application after applying all applicable overrides.

```
Application defaults
         ↓
Stored YAML configuration
         ↓
Dotenv overrides
         ↓
Environment overrides
         ↓
CLI overrides
         ↓
Validation
         ↓
Effective configuration
```

Requirements:

- Temporary overrides shall not be implicitly persisted.
    
- Saving configuration shall not inadvertently persist secrets.
    
- Stored configuration and effective configuration shall remain distinguishable.
    
- Where practical, retain sufficient configuration provenance to diagnose why an effective value differs from its stored value.
    
- Do not introduce a complex configuration provenance subsystem solely for this purpose.
    

## 7. Configuration management contract

Review the current module's configuration implementation against the authoritative contracts in `opal-api`, including the applicable shared kernel definitions.

Preserve the established OPAL configuration CLI structure:

```
config
├── save [--out <filename>]
├── load [--in <filename>]
├── validate [--in <filename>]
└── setting
    ├── add --name <name> --value <value>
    ├── update --name <name> --value <value>
    ├── remove --name <name>
    └── show --name <name>
```

The authoritative OpenAPI contract takes precedence over this illustrative CLI tree if differences exist. Report such differences for reconciliation.

Requirements:

- Maintain REST API, CLI, and SPA functional parity.
    
- Use the same underlying configuration management implementation for every interface.
    
- Do not introduce redundant configuration operations.
    
- Do not reintroduce backup and restore operations where save and load provide equivalent functionality.
    
- Preserve the established distinction between adding, updating, and removing settings.
    
- Validate individual setting mutations against the complete configuration schema.
    
- Do not permit mutations that leave configuration in an invalid state.
    
- Do not silently change persistence or runtime activation semantics.
    

If configuration persistence or activation behavior is ambiguous, identify the ambiguity and propose a resolution rather than making an unsupported architectural decision.

Do not independently modify authoritative OPAL contracts. Report required contract changes separately.

## 8. Configuration persistence

Implement reliable YAML persistence.

Requirements:

- Use safe YAML loading.
    
- Perform atomic configuration file writes where supported.
    
- Preserve the existing valid configuration if a write or validation operation fails.
    
- Validate candidate configurations before replacing existing configurations.
    
- Do not partially apply invalid configurations.
    
- Handle missing configuration files gracefully.
    
- Distinguish missing configuration files from malformed or unreadable files.
    
- Produce deterministic, human-readable YAML.
    
- Define and document configuration file discovery behavior.
    
- Preserve YAML comments and formatting where reasonably practical, but do not introduce unnecessary complexity solely to accomplish this.
    

## 9. Secrets management

Treat secrets separately from ordinary application configuration.

Requirements:

- Never commit secrets to source control.
    
- Never include real secrets in example configuration files.
    
- Exclude local secret-bearing dotenv files from source control.
    
- Provide a `.env.example` file when appropriate.
    
- Prevent secrets from appearing in logs, exception messages, configuration exports, or diagnostic output.
    
- Redact sensitive values when displaying effective configuration.
    
- Prefer environment variables or external secret providers for injecting secrets.
    
- Do not introduce an external secret management dependency for ordinary standalone operation.
    

Treat dotenv as a convenience mechanism, not as an inherently secure secret store.

## 10. Runtime configuration changes

Clearly distinguish:

- Settings that can be changed dynamically.
    
- Settings that require component reinitialization.
    
- Settings that require application restart.
    

Requirements:

- Do not claim a configuration change is active when it is not.
    
- Validate all changes before attempting activation.
    
- Prevent partially applied configuration changes.
    
- Preserve the previously valid runtime configuration when activation fails, where rollback is technically possible.
    
- Document settings that require restart.
    
- Avoid implementing complex hot-reloading mechanisms unless justified by an existing requirement.
    

Do not assume every configuration property must be dynamically configurable.

## 11. Standalone and embedded compatibility

Configuration management must support the module operating:

- As a standalone REST service.
    
- Through its CLI.
    
- As an embedded Python application.
    
- As part of a combined ASGI application.
    
- In a containerized deployment.
    
- As part of a distributed OPAL deployment.
    

Avoid global mutable configuration state that prevents multiple application instances from operating independently within a single Python process.

Do not perform unnecessary configuration loading, environment mutation, or application initialization during Python module import.

Configuration objects should be injectable into application factories where appropriate.

Do not require Docker, Kubernetes, a centralized configuration server, or another OPAL service for normal configuration management.

## 12. Simplicity and architectural guardrails

Avoid introducing:

- A separate configuration microservice.
    
- A proprietary configuration language.
    
- Multiple competing configuration schemas.
    
- Multiple competing persistent configuration formats.
    
- Redundant configuration abstractions.
    
- Unnecessary configuration dependencies.
    
- Separate configuration logic for REST, CLI, SPA, and embedded operation.
    
- Automatic persistence of temporary deployment overrides.
    
- Unnecessary filesystem watchers.
    
- Speculative configuration federation mechanisms.
    

Follow the established OPAL design tenet:

> If a capability performs an existing operation differently, extend parameters. If meaningfully different, extend the API.

Prefer the simplest implementation that satisfies the actual requirements.

## 13. Testing requirements

Implement or update automated tests covering, where applicable:

- Default configuration initialization.
    
- YAML loading and saving.
    
- Optional dotenv loading.
    
- Environment variable overrides.
    
- CLI argument overrides.
    
- Complete configuration precedence.
    
- Nested configuration properties.
    
- Type conversion.
    
- Invalid configuration rejection.
    
- Unknown configuration property rejection.
    
- Cross-field validation.
    
- Configuration setting addition, update, removal, and retrieval.
    
- Atomic configuration persistence.
    
- Failed configuration load preserving existing state.
    
- Secret redaction.
    
- Configuration export excluding secrets.
    
- Temporary overrides not being persisted.
    
- Missing and malformed configuration files.
    
- REST API and CLI behavioral parity.
    
- Runtime activation failures.
    
- Independent embedded application instances.
    
- Backward compatibility with existing supported configurations.
    

Use temporary directories, isolated environment variables, and appropriate fixtures to ensure tests are deterministic.

Run existing regression tests in addition to newly introduced tests.

Report actual test outcomes. Do not claim tests were executed when they were not.

## 14. Documentation requirements

Review and update relevant documentation, including where applicable:

- `README.md`
    
- `QUICKSTART.md`
    
- `AGENTS.md`
    
- Configuration reference documentation.
    
- Example YAML configuration.
    
- `.env.example`
    
- CLI usage documentation.
    
- REST API documentation.
    
- Deployment instructions.
    

Document:

- Configuration file discovery.
    
- Configuration precedence.
    
- Supported settings and environment variables.
    
- Default values.
    
- Secret management.
    
- Configuration import and export behavior.
    
- Runtime versus persistent configuration behavior.
    
- Settings requiring restart.
    
- Migration requirements for existing deployments.
    

Ensure documentation reflects the actual implementation rather than intended future functionality.

## 15. Execution plan

Execute this work incrementally.

### Step 1 — Assess the existing implementation

Inventory configuration files, schemas, dependencies, environment variables, defaults, configuration operations, and implementation paths.

Identify inconsistencies, duplication, security concerns, and deviations from the principles in this prompt.

Establish a baseline by running existing tests.

### Step 2 — Reconcile architectural and contractual differences

Compare the implementation against the authoritative OPAL OpenAPI contracts and shared kernel.

Identify required changes, compatibility risks, unresolved design decisions, and opportunities to simplify.

Do not proceed with changes dependent upon unresolved contractual decisions.

### Step 3 — Consolidate the configuration schema

Establish a single authoritative typed configuration schema and eliminate unnecessary duplication.

### Step 4 — Standardize configuration loading and precedence

Implement consistent YAML, dotenv, environment variable, CLI, and default configuration resolution.

### Step 5 — Standardize configuration management

Reconcile configuration operations, persistence, validation, stored versus effective configuration, and interface parity.

### Step 6 — Address security and deployment compatibility

Implement secret protection, safe persistence, instance isolation, and standalone and embedded compatibility.

### Step 7 — Test and validate

Execute comprehensive configuration tests and existing regression tests.

Correct defects introduced by the changes.

### Step 8 — Update documentation and perform final review

Update documentation, verify contractual compliance, and assess the resulting architecture against OPAL's design principles.

## 16. Step reporting requirements

At the completion of each step, report:

1. **Progress:** Step X of 8 total steps completed.
    
2. **Changes:** Succinctly describe what was accomplished.
    
3. **Files:** Identify files added, modified, or removed.
    
4. **Defect risk:** Estimate the percentage probability of introducing a defect and explain the reasoning. Clearly identify this as an engineering judgment rather than a measured probability.
    
5. **Testing:** Report tests executed, passed, failed, or skipped.
    
6. **Contract compliance:** Identify any discrepancies or required contract changes.
    
7. **Compatibility:** Identify potential breaking changes and migration requirements.
    
8. **Next step:** Succinctly describe the next planned step.
    

Continue through the steps unless blocked by a material architectural decision, unresolved contractual conflict, or failing test that cannot be safely resolved.

## 17. Final deliverables

Provide a concise architectural assessment containing a before-and-after scorecard:

|Category|Before|After|
|---|---|---|
|Simplicity|/10|/10|
|Configuration consistency|/10|/10|
|Schema quality|/10|/10|
|Validation|/10|/10|
|Configuration precedence|/10|/10|
|Persistence reliability|/10|/10|
|Security|/10|/10|
|OpenAPI compliance|/10|/10|
|REST/CLI/SPA parity|/10|/10|
|Standalone compatibility|/10|/10|
|Embedded compatibility|/10|/10|
|Maintainability|/10|/10|
|Test coverage|/10|/10|
|Documentation|/10|/10|
|**Overall**|**/100**|**/100**|

Normalize the overall score to 100 and explain the scoring methodology.

Additionally, report:

- Remaining architectural concerns.
    
- Outstanding contract changes.
    
- Breaking changes and migration requirements.
    
- Dependencies introduced or eliminated.
    
- Unnecessary complexity removed.
    
- Test results and measured code coverage.
    
- Recommended follow-up actions.
    

Challenge existing architectural assumptions when warranted. Do not preserve a poor design merely because it already exists, and do not replace a good design merely because an alternative is available.