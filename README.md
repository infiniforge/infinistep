# InfiniStep

Planned InfiniForge Android accessory interface, invoked by a gesture while other
applications are running. Its direction is a Window Maker / NeXTSTEP style
interface with launchers and dock apps.

**Status: documentation only.** This repository has no application source,
build configuration, installable APK, implemented gesture, overlay or dock app.
The gesture, permission model and interaction details have not been selected.

InfiniStep will own its accessory interface and lifecycle. It is distinct from
InfiniLaunch’s Android Home role and remains an independent application. Other
apps continue running and keep ownership of their UI and private data. Integration
must use public Android contracts and pinned shared-library APIs.

## InfiniForge suite

InfiniForge comprises independently buildable Android applications, reusable
libraries and canonical artwork repositories. Libraries supply public APIs;
an application must not import another app’s source or build output. InfiniFolder
is the optional storage companion. File selection, source resolution, grants and
saving belong to libinfiniselect, including its fallback when Folder is absent.

Future debug actions should use libinfinibug’s supplied button and directory
export workflow. Shared themes and artwork should use their existing suite
owners instead of maintaining separate copies. No dependencies are pinned yet.

## Development

Git and a text editor are sufficient for this scaffold. There is no build command.
When implementation begins, document the application ID, Android permissions,
SDK/JDK requirements, pinned dependencies and standalone build command. The
Window Maker / NeXTSTEP reference describes an interface direction; this
repository contains no third-party source, artwork or branding from those projects.

- [Architecture and scope](docs/architecture.md)
- [Suite framework guidance](docs/framework.md)
- [Documentation index](docs/README.md)
- [Ecosystem map](docs/ECOSYSTEM.md)
- [Agent guidance](AGENTS.md)
- [MIT license](LICENSE.md)
