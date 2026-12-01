# wasmcart-defold

**Write games in Defold. Ship them as wasmcart cartridges.**

The [Defold](https://defold.com) engine compiled to standalone WebAssembly as a
[wasmcart](https://github.com/wasmcart/wasmcart) runtime.

[wasmcart](https://github.com/wasmcart/wasmcart) is a virtual cartridge format:
a `.wasc` file holds a WebAssembly program plus its assets, and runs unmodified
on any host that implements the ABI. No installer, no platform build, no
browser.

So the engine is built **once** into `dmengine_wasmcart.wasm`, and any Defold
game becomes a cart by packing its bob output beside it. That one `.wasc` then
runs everywhere a wasmcart host exists:

- [wasmcart](https://github.com/wasmcart/wasmcart) - the JS reference host,
  Node and browsers
- [wasmcart-native](https://github.com/wasmcart/wasmcart-native) - a standalone
  desktop player (libnode/V8, SDL2, EGL)
- [wasmcart-libretro](https://github.com/wasmcart/wasmcart-libretro) - a
  RetroArch core, so carts run anywhere RetroArch does
- [wasmcart-android](https://github.com/wasmcart/wasmcart-android) - a
  standalone Android player

This is Defold without a browser. Defold's own HTML5 export needs a DOM, a
WebGL canvas and JS glue; this is standalone WASM with none of that, which is
why it reaches hosts Defold has no export for.

Ready-made carts and worked projects are in
[wasmcart-defold-examples](https://github.com/wasmcart/wasmcart-defold-examples):
five complete games plus the fixtures that exercise the engine surface.

Upstream Defold is **vendored, not forked** (see
[How this repo is organised](#how-this-repo-is-organised)). Upstream's own
README is kept as [`docs/upstream/README_DEFOLD.md`](docs/upstream/README_DEFOLD.md).

## Quick start

**Just want to play something?** Prebuilt carts are attached to the
[latest wasmcart-defold-examples release](https://github.com/wasmcart/wasmcart-defold-examples/releases/latest):
Breakout, Planetoid, Exolon: REDUX, Mystery Mansion and seven 3D showcase
games. With Node installed, play one straight from its URL:

```bash
npx wasmcart https://github.com/wasmcart/wasmcart-defold-examples/releases/latest/download/breakout.wasc
```

To write your own, start from the examples repo. There is no engine to build:
each wasmcart-defold release attaches the prebuilt engines. You need Node,
Java 25 (Defold's `bob.jar` is built for it), git, curl, rsync and zip.

```bash
git clone https://github.com/wasmcart/wasmcart-defold-examples
cd wasmcart-defold-examples
npm install --no-save wasmcart             # the cart packer
TAG=$(sed -n 's/^wasmcart-defold = //p' engine.lock)   # the engine release it pins
mkdir -p engine && for f in dmengine_wasmcart.wasm dmengine_wasmcart_dual.wasm; do
  curl -fLo engine/$f https://github.com/wasmcart/wasmcart-defold/releases/download/$TAG/$f
done
cp -r breakout my-game                     # edit my-game/main/main.script
ENGINE_DIR=$PWD/engine ./build-cart.sh my-game   # -> my-game/my-game.wasc
npx wasmcart my-game/my-game.wasc
```

The first build downloads Defold 1.14.0's `bob.jar` (about 220 MB, cached
under `~/.cache/wasmcart-defold`). After that the loop is: edit, rerun the
last two lines. `build-cart.sh` reads the title and size from `game.project`,
builds the content with bob and packs it with the prebuilt engine into one
dual GL and WebGPU cart. A project made in the Defold editor builds the same
way, `ENGINE_DIR=$PWD/engine ./build-cart.sh /path/to/project`; use editor
1.14.0, the Defold release the engine is.

A project with C++ native extensions also needs an engine with that code
linked in; see [Native extensions: the SDK](#native-extensions-the-sdk).

## What works

| | |
| --- | --- |
| Engine boots as a cart | yes |
| Lua `init` / `update` / `on_input` | yes |
| Sprites, fonts, tilemaps, GUI, labels | yes |
| Input: keyboard, mouse, gamepad | yes |
| Sound | yes, measured against a 440 Hz source |
| Frame delta (`dt`), timers, `go.animate` | yes, exactly 1/60 per host frame |
| Physics: gravity, contacts, `collision_response` | yes |
| `sys.save` / `sys.load` / `sys.exists` | yes, persists across sessions |
| `resource.create_texture` / `set_texture` | yes |
| Particle FX, collection proxies, buffers | yes |

Verified on both wasmcart hosts (the JS reference host and `wasmcart-native`),
because each hides bugs the other exposes.

Known limits, both Defold's rather than this port's:

- A **sprite** cannot be pointed at a runtime texture. `comp_sprite.cpp`
  implements `PROP_TEXTURE` in the get path only, so `texture0` is read-only
  there; `comp_mesh.cpp` has the setter, so use a mesh component.
- `sprite.set_image` does not exist in this engine build.

## Building the runtime

Requires a Linux host with the Defold build prerequisites (see
[`docs/README_BUILD.md`](docs/README_BUILD.md), upstream's own instructions).

```bash
git remote add origin <this repo>   # see below: the build shells out to git
./scripts/build.py shell            # sets DEFOLD_HOME, DYNAMO_HOME, JAVA_HOME, PATH
./scripts/build.py --platform=wasm-web --skip-tests build_engine -- \
    --skip-build-tests --with-wasmcart
# -> tmp/dynamo_home/bin/wasm-web/dmengine_wasmcart.wasm
```

Two prerequisites that are easy to miss because upstream does not track either,
both found by building this repo from scratch:

- **The tree must be a git repo with an `origin` remote.** `build.py` runs
  `git remote get-url origin` and aborts with `No such remote 'origin'` if there
  is none. A plain archive extract will not build.
- **`dmenv.sh` is generated, not committed.** `./scripts/build.py shell` sets the
  same variables; `dmenv.sh` is only a convenience for re-entering that
  environment in a new terminal.

**`scripts/build.py` can print `Done` and exit 0 after a fatal compile error**,
leaving the previous `.wasm` in place so the next cart you build silently tests
the old engine. Check the artifact's mtime, not the exit code.

## Making a game

Build the content with bob, then pack it with the runtime:

```bash
java -jar tmp/dynamo_home/share/java/bob-light.jar --root <game> \
    --platform wasm-web --archive --use-uncompressed-lua-source build

node wasmcart-pack.js --wasm dmengine_wasmcart.wasm --assets <staged> \
    --name "My Game" --width 960 --height 540 --output mygame.wasc
```

Three bob flags are load-bearing and each fails without naming itself:

- **`--archive`** - without it bob writes no `game.arci/.arcd/.dmanifest` and
  the cart reports `Unable to load bootstrap data`.
- **`--platform wasm-web`** - without it bob emits Lua bytecode for the host
  architecture and the cart fails with `bad header in precompiled chunk`.
- **`--use-uncompressed-lua-source`** - bob's archive writer errors when
  compiling Lua to bytecode for this target.

A manifest `width`/`height` is the cart author stating the size the cart wants,
and the runtime adopts it as its resolution.

Worked examples, a `build-cart.sh` that encodes all of the above, and a
migration script for pre-1.13 projects live in
[wasmcart-defold-examples](https://github.com/wasmcart/wasmcart-defold-examples),
which carries twelve carts including five complete games.

## The same project as a native game

A cart's game is an ordinary Defold 1.14.0 project. This port replaces only
Defold's platform layer (the files listed under
[How this repo is organised](#how-this-repo-is-organised)), and a game calls
no wasmcart-specific Lua API. So upstream Defold builds the same source as a
native game with no WebAssembly in it, on upstream's own prebuilt engine:

```bash
java -jar bob-1.14.0.jar --root <game> \
    --platform x86_64-linux --architectures x86_64-linux \
    --archive --variant release --bundle-output native-out \
    resolve distclean build bundle
# -> native-out/<title>/<title>.x86_64 + game.{arci,arcd,dmanifest,projectc}
```

The editor's Project > Bundle does the same, and other targets take their
Defold names (`x86_64-win32`, `arm64-macos`, `arm64-android`, ...). Checked
on the examples' `breakout`: the Linux bundle boots as Defold 1.14.0 and runs
the game.

What changes from a cart build:

- **Defold 1.14.0**, the release this engine is, for bob or the editor.
- **No `--platform wasm-web` or `--use-uncompressed-lua-source`.** Both are
  for the cart only; a native build compiles Lua bytecode for its target.
- **C++ native extensions** build through Defold's Extender (its build
  server, or a self-hosted one), not [the SDK](#native-extensions-the-sdk).
  A cart-only stand-in for an extension is swapped back for the original.
- **Behaviour.** A cart gets exactly 1/60 s per host frame; a native build's
  `dt` follows the display. `sys.save` writes a file instead of the ABI save
  block. The window takes `game.project`'s size, not the host's preferred
  size, and renders with native OpenGL or Vulkan.

The examples repo's README has the per-game details (cart extension
stand-ins, the showcase games' migrated source).

## Dual GL and WebGPU carts

The same build also produces a dual engine, with Defold's GL adapter and its
own WebGPU adapter both linked in, when it is pointed at the emdawnwebgpu
release the host's WebGPU glue was generated from. A cart on it is a wasmcart
dual cart: it imports both APIs and declares `gpu_api = 2`, a host with
WebGPU runs it on WebGPU and any other host (wasmcart-android,
wasmcart-libretro, a machine with no WebGPU adapter) runs it on GL. The host
says which in `WC_HOST_FLAG_GPU_WGPU` before `wc_init`, and the cart shim
starts Defold with `--graphics-adapter=webgpu` or `=opengl` to match. One
file per game serves every host; the dual engine is about 75 KB larger than
the GL one.

The WebGPU half carries the emdawnwebgpu port's C++ side and
the host supplies the JavaScript half, so the two must be the same release
(currently `v20261002.154047`). A cart built with Emscripten's old
`-sUSE_WEBGPU` bindings is not compatible.

```bash
export DEFOLD_EMDAWNWEBGPU_PORT=/path/to/emdawnwebgpu_pkg/emdawnwebgpu.port.py
./scripts/build.py --platform=wasm-web --skip-tests build_engine -- \
    --skip-build-tests --with-wasmcart
# -> tmp/dynamo_home/bin/wasm-web/dmengine_wasmcart.wasm       (GL)
# -> tmp/dynamo_home/bin/wasm-web/dmengine_wasmcart_dual.wasm  (GL + WebGPU)
```

Without `DEFOLD_EMDAWNWEBGPU_PORT` only the GL engine is built. The value is
cached by CMake, so a later build without the variable keeps using it.

Content needs WGSL shaders as well as GLSL ES. Add one flag to the bob command
above; the resulting archive serves both adapters:

```bash
java -jar bob.jar --root <game> --platform wasm-web --archive \
    --use-uncompressed-lua-source --debug-output-wgsl true build
```

Pack it exactly like a GL cart, with `dmengine_wasmcart_dual.wasm` as the
`--wasm`. Content whose shaders do not compile to WGSL stays on the GL engine.

How the WebGPU adapter in a cart differs from Defold's browser WebGPU build:

- **No Asyncify, no adapter or device request.** The host owns the device and
  `emscripten_webgpu_get_device()` returns it synchronously, so the adapter
  skips `wgpuInstanceRequestAdapter`/`wgpuInstanceWaitAny`. There is no
  `WGPUAdapter`; feature queries go to the device.
- **No present.** The cart renders into the `#canvas` surface and the host
  presents after `wc_render`.
- **Validation errors are logged by the cart.** An imported device cannot take
  an uncaptured-error callback, so the adapter keeps a validation error scope
  open across each frame and pops it after the frame's submit. Errors arrive
  between frames and print as `WebGPU error (2): ...`.

The device is whatever the host created. Defold's sprite, label, GUI, particle
and physics content renders without validation errors on a
compatibility-feature-level device as well as a core one; texture arrays, cube
maps, compute and MSAA all work on the wasmcart WebGPU host (wasmcart's own
compute test cart, three.c's cube maps and array textures, cartwheel's 4x MSAA
gate), but Defold's adapter has not yet been run with content that uses them.

## Native extensions: the SDK

A game whose dependencies include C++ (an `ext.manifest` with sources, such as
extension-spine) needs an engine with that code linked in. The SDK makes one
without building Defold: the engine's static libraries, the two cart entry
objects, the headers, the recorded link lines, and `link.mjs`, which compiles a
project's extensions the way Defold's Extender does and relinks both cart
engines (GL and dual) in seconds. A project with no native code gets the stock engines back
byte for byte.

```bash
node sdk/make-sdk.mjs --tar                     # after building the engine
node tmp/wasmcart-defold-sdk/link.mjs mygame    # -> mygame/build/wasmcart-engine/
```

CI publishes `wasmcart-defold-sdk.tar.gz` beside the engines. Details, and what
a browser-only extension needs to run in a cart: [sdk/README.md](sdk/README.md).

## How this repo is organised

The full Defold tree is **vendored** at upstream commit `540123b`, not forked.
The first commit is that tree verbatim, so `git diff <base>..HEAD` is an exact
account of what the port changes: about 60 files, ~4000 lines (the SDK
tooling under `sdk/` included).

Vendored wholesale because the build needs nearly all of it. `install_ext` does
**not** download - it extracts tarballs that must already be in `packages/` -
so `packages/` (368 MB), `external/` (155 MB) and `com.dynamo.cr/` (bob) all
have to be present. Dropping the editor alone saves 79 MB of 744 MB.

The port itself is these new files plus edits threaded through existing ones,
including Defold's WebGPU adapter (`engine/graphics/src/webgpu/`):

| File | Replaces |
| --- | --- |
| `engine/platform/src/platform_window_wasmcart.cpp` | window, input, GL surface (was GLFW) |
| `engine/dlib/src/dlib/sys_wasmcart.cpp` | OS calls: paths, time, device info |
| `engine/engine/src/wasmcart/wasmcart_main.cpp` | `main()`; exports `wc_init` / `wc_render` |
| `engine/hid/src/native/hid_gamepad_driver_wasmcart.cpp` | gamepad driver |
| `engine/platform/src/platform_wasmcart_save.cpp` | `sys.save` into the ABI save block |
| `engine/sound/src/devices/device_wasmcart.cpp` | audio device |
| `engine/resource/src/mount/mount_wasmcart.cpp` | resources, mounted from the `.wasc` zip |

## ABI

wasmcart ABI v4. The cart exports `wc_get_info`, `wc_init`, `wc_render` and the
`wc_alloc`/`wc_free` pair the host writes cart memory through. A cart on the GL
engine declares GLES3 as its GPU API; a dual cart declares WebGPU
(`gpu_api = 2`), imports GL as well, and uses whichever the host selected
(`WC_HOST_FLAG_GPU_WGPU`). Pads, pointer, keyboard, audio ring, save block and the host
clock are all wired.

`wc_get_info` is idempotent: a host may call it again after `wc_init` to pick up
the resolved resolution, and some do.

## Docs

- [docs/README_BUILD.md](docs/README_BUILD.md) - building the engine
- [docs/README_SETUP.md](docs/README_SETUP.md) - toolchain and SDK setup
- [docs/README_EMSCRIPTEN.md](docs/README_EMSCRIPTEN.md) - the Emscripten
  toolchain this target is built with
- [docs/README_DEBUGGING.md](docs/README_DEBUGGING.md) - debugging the engine

`docs/upstream/` holds Defold's own project docs (contribution guide, release
process, iOS and Android notes, CI). They are kept for provenance and describe
upstream's project rather than this one, so most of them do not apply here.

## Related

The hosts a cart runs on are listed at the top. - [wasmcart-defold-examples](https://github.com/wasmcart/wasmcart-defold-examples)
  - carts built against this runtime, including five complete games

Other engines and languages that target the same format:

- [wasmcart-godot](https://github.com/wasmcart/wasmcart-godot) - Godot 4, the
  closest sibling to this repo and also a vendored engine
- [wasmcart-lua](https://github.com/wasmcart/wasmcart-lua) - Lua 5.4 with a
  LOVE-style API
- [wasmcart-pygame](https://github.com/wasmcart/wasmcart-pygame) - CPython 3.13
  and pygame
- [wasmcart-rust](https://github.com/wasmcart/wasmcart-rust),
  [wasmcart-zig](https://github.com/wasmcart/wasmcart-zig) - no_std and
  freestanding bindings
- [wasmcart-mruby](https://github.com/wasmcart/wasmcart-mruby) - Ruby
- [wasmcart-sdl2](https://github.com/wasmcart/wasmcart-sdl2) - porting toolkit
  for existing C/SDL2 games

Upstream: [defold/defold](https://github.com/defold/defold).

## Licence

Defold is under the [Defold License 1.0](https://defold.com/license/), which
permits modification ("You can modify the engine as much as you like") but whose
clause 4(a) forbids *selling* the work as a Game Engine Product, and the
definition explicitly covers the runtime. A free wasmcart-defold is fine; a paid
one, or a paid hosted service producing cart runtimes, is not.

`LICENSE.txt` and `NOTICE` are upstream's, kept verbatim, and the vendored
Defold sources remain under that licence.

The files this port adds carry the same Defold License header as the engine
code they sit beside, because they are backend implementations against Defold's
own internal interfaces and are not separable from it. There is no second
licence to reconcile.
