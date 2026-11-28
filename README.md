# kdenlive-native

A Linux x86_64 build of [Kdenlive](https://kdenlive.org) from the [D-Ogi/kdenlive](https://github.com/D-Ogi/kdenlive)
fork, which adds D-Bus scripting methods to Kdenlive's main window, with three small fixes (in `patches/`). Wazza OS's
Kdenlive app installs this build when the person installs Kdenlive, checks its size and SHA-256, and edits the open
project through those scripting methods.

## Release files

| File | Bytes | SHA-256 |
|---|---|---|
| `wazza-kdenlive-native-8312f5ef03a5-linux-x86_64.tar.gz` | 234473327 | `006e70fa2c2ff03ded61584c67b5105750e48c9a30662d2ba2883cf38134787e` |
| `wazza-kdenlive-native-8312f5ef03a5-source.tar.gz` | 26055700 | `0349f3f08f643af48b8382e9223b34639e6af47f2642d336e363d031e72bb9db` |

The runtime archive is an extracted AppDir in a tar.gz, not a FUSE AppImage: unpack it and start `AppRun`. It reports
Kdenlive 26.03.70 (a development build).

## Source

- **Kdenlive**: D-Ogi/kdenlive at commit `8312f5ef03a5bd1fbb177d0e1696948bcb1b9b3a`, with the three patches of
  `patches/` applied in this order:
  1. `native-render-query-forwarding.patch`: the two empty MainWindow scripting queries answer from the existing
     `RenderPresetRepository::getAllPresets()` and `RenderWidget::getJobsList()`; with no render widget the job list is
     empty and no widget is created or opened.
  2. `native-scripting-definition-dedup.patch`: removes repeated declarations and definitions of scripting methods that
     stopped the application from compiling, keeping the first implementations, signatures and default arguments.
  3. `native-quickjs-cxx20-initializer.patch`: the expression registration table's outer `.u` designator, which C++20
     rejects, is removed (field order and values unchanged).

  The source archive above is that tree with the three patches applied (1817 files): the source the runtime's
  `kdenlive` and `kdenlive_render` were built from.
- `AppRun`: the AppDir's launcher (it sets the AppDir's own data, plugin and library paths and starts `usr/bin/kdenlive`).
- `BUNDLED-PACKAGES.md`: the KDE Craft packages the AppDir carries (libraries, plugins, frameworks), with their
  versions.

## Bundled libraries

The libraries and plugins the AppDir carries beside Kdenlive (`BUNDLED-PACKAGES.md`, with their names and versions) are
built by [KDE Craft](https://invent.kde.org/packaging/craft) from their upstream releases. Their sources are available
from the upstream projects and the [KDE Craft blueprints](https://invent.kde.org/packaging/craft-blueprints-kde), and
most also as distribution source packages (for example `apt-get source`).

## License

Kdenlive is free software under the GNU General Public License (its files name `GPL-3.0-only OR
LicenseRef-KDE-Accepted-GPL` and related identifiers; see `LICENSES/` in the source archive). `LICENSE` is the GPL text
Kdenlive's own repository carries. The patches are under Kdenlive's license. Each bundled package keeps its own
license; their notices are inside the AppDir.
