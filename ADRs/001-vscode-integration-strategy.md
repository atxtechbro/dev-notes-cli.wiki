# ADR 001: VS Code Integration Strategy

## Status

- **Status:** In Discussion
- **Date:** 2025-01-11

## Context

Our Dev Notes CLI tool needs to capture rich context from VS Code, including:

- Active file/workspace information
- Git context
- Editor state
- Selected text/cursor position

We have two potential approaches:

### Approach 1: Pure VS Code Extension

- Convert entire tool to VS Code extension
- Direct access to VS Code APIs
- Loses CLI flexibility outside VS Code

### Approach 2: Bridge Pattern

- Keep CLI independent
- Create VS Code extension that bridges to CLI
- Use environment variables or IPC for communication
- Maintains both CLI and IDE use cases

## Decision Drivers

- Need to maintain CLI functionality outside VS Code
- Desire for rich editor context when available
- Cross-platform compatibility requirements
- Future extensibility to other IDEs

## Open Questions

1. How important is non-VS Code usage?
2. Should we support other IDEs in the future?
3. What's the performance impact of bridge vs native approach?

## Notes

This decision significantly impacts our architecture. We should validate actual user needs before proceeding.
