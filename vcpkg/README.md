# vcpkg submission

The port recipe is staged in `ports/qt-tooltip-kit`. Before submitting it to
the curated vcpkg registry:

1. Commit and push the package changes in the upstream repository.
2. Publish a GitHub release tagged `v0.1.0` (or update both staged port files
   to the version you release). vcpkg needs an immutable source release.
3. Download the release source archive and compute its SHA-512 with
   `vcpkg hash <archive-file>`. Replace
   `REPLACE_WITH_RELEASE_ARCHIVE_SHA512` in `portfile.cmake` with that result.
4. Copy `ports/qt-tooltip-kit` into the root of a current clone or fork of
   `microsoft/vcpkg`. Test it as an overlay on Windows (`x64-windows`), Linux
   (`x64-linux`), and macOS (`arm64-osx`, plus `x64-osx` where available), for
   example: `vcpkg install qt-tooltip-kit --overlay-ports=<path-to-ports> --triplet x64-windows`.
   Then run `vcpkg x-add-version qt-tooltip-kit`.
5. Submit a pull request to `microsoft/vcpkg` with the port directory and
   generated `versions/` files. Follow the current contributor guide and
   respond to CI and review feedback.

The staged recipe is not installable until step 3 is complete. Do not submit
the placeholder hash. The current upstream repository has one visible commit;
curated-registry maintainers expect a mature, actively maintained project
(typically at least six months of public development or equivalent maturity).
Establish that history before submitting, or use this port as an
overlay/custom-registry port in the meantime. Qt's current vcpkg `qtbase`
port excludes UWP, so this package declares the same limitation; it has no
other platform restriction beyond Qt 6 Widgets and its available platform
plugins.

Consumers use the exported CMake package:

```cmake
find_package(QtTooltipKit CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE QtTooltipKit::Tooltips)
```
