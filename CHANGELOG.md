# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.7] - 2026-11-23

### Changed

- glimmer-gtk is pinned to v0.2.2.

## [0.1.6] - 2026-11-23

### Changed

- glimmer-gtk is pinned to v0.2.1, which pins glimmer v0.2.1.

## [0.1.5] - 2026-11-23

### Changed

- glimmer-gtk is pinned to v0.2.0, which pins glimmer v0.2.0.

## [0.1.4] - 2026-11-12

### Changed

- glimmer-gtk is pinned to v0.1.3, which brings glimmer v0.1.8 and its placement fixes.

## [0.1.3] - 2026-11-09

### Changed

- `sources` throws on an unknown unqualified shader spec key, with a hint for `:vs` and `:fs`, and on a body that isn't a vector of statements. Before, a spec using `:vs` or `:fs` compiled to an empty `void main()` without a word.

### Fixed

- The README shader example uses the real `:vs-main` and `:fs-main` statement vectors, and the test command is `jolt`.

## [0.1.2] - 2026-10-15

### Changed

- glimmer-gtk is pinned to v0.1.2, which picks up glimmer v0.1.4, where `swap!` on a ratom is atomic. (#5)

## [0.1.1] - 2026-09-23

### Changed

- glimmer-gtk is pinned to v0.1.1, which pins glimmer v0.1.3. That makes `make-reaction` public, which `scene-test` and `glimmer-gl.scene` need on jolt 0.8.11.
- The ffi/write call sites use jolt 0.8.0's argument order (value before offset), and `deps.edn` declares `:jolt/min-version "0.8.0"`.
- The project is relicensed under MIT. The parts derived from thi.ng/geom (matrix arithmetic, mesh model, tessellation, shader spec) stay under Apache 2.0, as described in `NOTICE`.

### Fixed

- The test runner exited 0 on any failure, and a namespace that failed to load counted as a clean run. It now exits non-zero and counts load failures.

## [0.1.0] - 2026-08-13

### Changed

- glimmer-gl depends on glimmer-gtk, following glimmer's split into a portable core and a GTK4 backend. `glimmer-gl.gtk` binds against `glimmer-gtk.ffi` and `glimmer-gtk.widget`, and requiring it installs the GTK backend. glimmer is now fetched as a git dependency instead of a sibling checkout in CI.

## [0.0.5] - 2026-07-30

### Added

- `glDeleteTextures` and `glDeleteFramebuffers` bindings, and `delete-one`, so render-to-texture code can free scratch targets instead of leaking VRAM on every reload.

## [0.0.4] - 2026-07-30

### Added

- A windowless GL context, from `gdk_display_create_gl_context`, so GL code can run under the test runner. `ensure-current!` keeps one context per process and caches the failure when there is no display, so headless CI skips instead of erroring. There is no default framebuffer, so draws must target an FBO.

### Fixed

- The `deps.edn` task wrappers run `jolt` instead of `joltc`, a binary no release ships since the CLI was renamed.

## [0.0.3] - 2026-07-22

### Added

- Transform feedback, geometry shaders, texture buffers and queries. `make-tf-program` links a vertex shader (and optional geometry shader) with `glTransformFeedbackVaryings` before linking. Also `glUniform1fv`, `glUniform1iv`, and `write-ints` and `read-floats` helpers.
- `glBlendFunc` and `glScissor` bindings.

## [0.0.2] - 2026-07-15

### Added

- `glReadPixels` and `glUniform3fv` bindings.
- `glTexImage3D` with texture-array and wrap enums, and `gdk_cursor_new_from_name` and `gtk_widget_set_cursor` with `hide-cursor!` and `show-cursor!`, for hiding the system cursor during pointer capture.
- Shaders retarget to GLSL ES 3.00 when the GL driver is ES-only, with the precision qualifiers an ES fragment shader needs. The desktop path is unchanged.
- A shader spec's `:precision` key, separate from `:prelude`. `merge-specs` carries it through, and the last spec wins.

### Fixed

- Uniforms are emitted before `:prelude`, so helper functions that reference them compile on strict GLSL compilers such as Apple's.

### Changed

- The dependency on glimmer is a git tag in `deps.edn`.

## [0.0.1] - 2026-06-27

### Added

- Vec3 and column-major 4x4 matrix math with unboxed double fields, and native OpenGL bindings for shaders, programs, buffers, VAOs and uniforms, ported from thi.ng/geom.
- `glimmer-gl.mesh` and `glimmer-gl.primitives`: meshes as data with transforms, face and smooth normals, subdivide, merge, tessellation, and cuboid, sphere, tetrahedron and plane.
- `glimmer-gl.shader`: a spec map (uniforms, attribs, varying, vs, fs) generates its declarations and renders to GLSL. Programs compile and set uniforms by name, and `merge-specs` composes shader modules.
- 2D and 3D geometry: vec2, rect, circle, line, plane, aabb, sphere, quaternion rotation, triangle, platonic solids, bezier, polygon ear-clip triangulation, and ray and shape intersection tests.
- `glimmer-gl.scene` flattens a hiccup scene tree (group, mesh, light, camera) into a render plan, with `look-at`, `perspective` and `ortho` matrices.
- A GL render pipeline with a two-pass shadow draw and default depth and lit shader specs (shadow map, Blinn-Phong, distance fog), and a reactive GL area mount point that owns the realize and render loop.
- `glimmer-gl.gtk` registers `:gl-area` and `:scale` in glimmer's widget registry, with a frame tick callback and a `:on-motion` controller.
- Keyboard events are routed through the root window, because a GtkGLArea can't hold focus. `keyval->kw` maps keys to movement keywords such as `:up`, `:wasd`, `:escape` and `:space`, and `:on-key` is forwarded.

### Fixed

- The perspective matrix put the wrong value in m22 and pushed NDC z off-screen, which clipped all geometry.
