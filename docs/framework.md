# InfiniForge framework

The suite is a family of independent Android applications and reusable libraries.
Each application owns its entry point, lifecycle, permissions, data and standalone
build. Libraries are linked dependencies with public APIs, not applications.

For InfiniStep, prefer existing public theme, icon and launch contracts when they
fit. Keep InfiniLaunch and InfiniFolder optional integrations rather than source
or build dependencies. File selection, source access, grants and saving must go
through libinfiniselect; only that library owns its SAF fallback. Use libinfinibug
for future debug screenshots, logs and export actions instead of a custom reporter.

Before adding implementation, choose and document SDK/JDK/toolchain versions,
application ID, explicit library pins, standalone build and validation commands.
Declare dependencies inside this repository and avoid sibling checkout paths,
other app outputs or cross-app private file access. Extend third-party libraries
through our own adapters and supported APIs, preserving upstream source pins,
licenses and attribution.

The [generated ecosystem map](ECOSYSTEM.md) records suite ownership. Dependency
pins belong in the consuming repository, not in this documentation scaffold.
No implementation, runtime permissions or device behavior has been validated yet.
