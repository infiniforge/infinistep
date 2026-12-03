# InfiniStep development guidance

Read README.md, docs/architecture.md and docs/framework.md before changes.
This is a documentation-only repository for a gesture-invoked accessory interface
with launchers and dock apps in a Window Maker / NeXTSTEP style. Do not implement
features or introduce a build until requested. Do not claim a gesture, overlay,
plugin protocol, dock or installable application exists.

When source is authorized, keep the app independent and use explicit pinned
library APIs. Never depend on a sibling application’s source, private data or
build output. File workflows use libinfiniselect; debug actions use libinfinibug.
InfiniLaunch retains its Home role. Shared artwork stays with its canonical owner.
Preserve licenses and keep the documentation index current. docs/ECOSYSTEM.md is
generated centrally; update the organization manifest instead of editing it here.
