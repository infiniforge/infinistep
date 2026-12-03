# Planned architecture

InfiniStep is an accessory interface brought up by a gesture over an existing
application. It will present launchers and dock apps with a Window Maker /
NeXTSTEP inspired visual direction. It is not yet implemented.

The app owns gesture invocation, visibility, window lifecycle, its launcher/dock
configuration and user interaction. The exact gesture and Android mechanism for
showing the interface remain undecided. Permission requirements, accessibility,
focus/input behavior, display cutouts and dismissal must be evaluated before
implementation; this scaffold does not request any permissions.

InfiniLaunch owns the suite’s Home application and workspace. InfiniStep should
not duplicate or access its private implementation. Any future shared launch or
dock capability needs a documented public contract or reusable library API.
Dock app hosting and capabilities remain design work, not an implemented plugin
protocol. Running applications retain their lifecycle, UI and private data.

No source modules, services, overlays, SDK choices or dependency pins exist yet.
Do not infer a working interface from the repository’s presence.
