# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.4]

Initial release of the Visa Acceptance Developer MCP.

### Added
- AI-powered code generation for Visa Acceptance API integrations using official SDKs
- Code generation support for Java, Python, Node.js, PHP, Ruby, .NET (unified C#), and .NET Standard (deprecated legacy — use `dotnet` for new integrations)
- Support for the unified C# (.NET) SDK v1.0.0 and above, with smart auto-detection
- Real-time SDK documentation access including API class details, method signatures, parameters, and return types
- Request and response model documentation with property definitions and data types
- API discovery to browse all available Visa Acceptance APIs with endpoint mappings and descriptions
- MLE (Message Level Encryption) configuration support — identify which APIs require or support request/response MLE, with per-API MLE capability details
- SDK setup and authentication guides (JWT Shared Secret, JWT P12, HTTP Signature)
- Code structure templates for common Visa Acceptance integration patterns

### MCP Tools
- `get_api_class_details` — Retrieve API class documentation
- `get_model_class_details` — Retrieve model class documentation
- `list_available_apis` — List all available API classes
- `get_sdk_overview` — Get SDK setup and configuration guide
- `get_code_template` — Get code structure templates

### Infrastructure
- Automatic latest SDK version resolution with version-specific documentation
- Intelligent local caching for SDK downloads — first request fetches, subsequent requests are instant
- Multiple installation methods: pipx (recommended), uvx, and pip
- Configurable data directory for SDK storage (`--data-dir`)
- Optional logging for troubleshooting (`--enable-logging`)
- Optional GitHub token support for faster SDK downloads and higher API rate limits
- Cross-platform support including Windows long path handling
- Corporate network/proxy support via custom CA bundle configuration
- Compatible with Cline (VS Code), Claude Desktop, and other MCP-compatible AI assistants
- Privacy-first design — all data stored locally, no code or conversations sent externally

### Security
- Path traversal protection for SDK paths via path validation
- Credential redaction in error logs

[0.0.4]: https://github.com/VisaAcceptance/visa-acceptance-developer-mcp/releases/tag/v0.0.4
