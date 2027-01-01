# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## 4.1.0 - 2027-01-01

### Added

- Add package references SSH.NET v2026.0.1 and Microsoft.Bcl.Cryptography v10.0.16 to fix vulnerable transient Microsoft.Bcl.Cryptography v10.0.10.
- Add package references System.Threading.Tasks.Extensions v4.6.3 for target .NET Framework 4.6.2 to resolve version conflict.

### Changed

- Upgrade Atata package reference to v4.1.0.
- Upgrade Testcontainers package reference to v4.17.0.

## 4.0.0 - 2026-09-07

Initial version release.

### Added

- Add Atata package reference v4.0.0
- Add Testcontainers package reference v4.15.0
- Add `ContainerSession` class.
- Add `ContainerSession<TContainer>` class.
- Add `ContainerSessionBuilder` class.
- Add `ContainerSessionBuilder<TContainer>` class.
- Add `ContainerSessionBuilder<TContainer, TSession, TBuilder>` class.
- Add `ContainerSessionAtataSessionCollectionExtensions` class.
- Add `ContainerSessionAtataSessionsBuilderExtensions` class.
- Add `ContainerLogsSaveConfiguration` class.

[Unreleased]: https://github.com/atata-framework/atata-testcontainers/compare/v4.1.0...HEAD
[4.1.0]: https://github.com/atata-framework/atata-testcontainers/compare/v4.0.0...v4.1.0
