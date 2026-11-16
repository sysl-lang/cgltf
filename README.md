# cgltf

glTF 2.0 loading and writing for sysl, bound to [cgltf](https://github.com/jkuhlmann/cgltf) 1.15 — module
`sh.sysl.cgltf`.

*An independent sysl package for cgltf. It is not affiliated with or endorsed by cgltf's authors or trademark holders.*

```hocon
dependencies {
  cgltf { git = "github.com/sysl-lang/cgltf", version = "0.1.0" }
}
```

```sysl
import sh.sysl.cgltf.{load, AttributeType}

main()
    val g = load("models/Box/glTF/Box.gltf").unwrap()

    for m in g.meshes()
        for p in m.primitives()
            val positions = p.attribute(AttributeType.Position).unwrap().floats()   // count * 3 f32s
            val indices = p.indices().unwrap().indices()               // u32s
            print(m.name(), positions.len, indices.len)
```

glTF is a JSON document naming scenes, nodes, meshes, materials, textures, skins and animations, whose
numbers live in binary buffers beside it or inside a `.glb`. cgltf parses the JSON and leaves pixels to the
caller; this package puts a view over every object in the tree.

- **`load(path)`** reads a `.gltf` or `.glb`, loads its buffers (files, `data:` URIs, the `.glb` chunk) and
  validates it. **`parse(bytes)`** takes bytes already in memory and copies them; `load_buffers` and
  `validate` are separate calls.
- **`Gltf`** is a `&Gltf` with a destructor; every view (`Scene`, `Node`, `Mesh`, `Primitive`, `Accessor`,
  `BufferView`, `Buffer`, `Image`, `Texture`, `Sampler`, `Material`, `Skin`, `Camera`, `Light`,
  `Animation`, `Channel`...) holds the `&Gltf` it came from, so none outlives the document. Strings and
  arrays are copies; a `BufferView`'s `bytes()` are the document's own.
- **Enumerations are sysl enums** (`ComponentType`, `ElementType`, `AttributeType`, `PrimitiveMode`,
  `AlphaMode`, `AnimationPath`, `Interpolation`, `Filter`, `Wrap`...), and anything optional is an `Option`.
- **`Accessor`** answers `floats()` (all components as `f32`, normalised and sparse accessors resolved),
  `indices()`, `element(i)`, `element_uint(i)`, with `min()` / `max()` as declared in the document.
- **`Node.local_matrix()` / `world_matrix()`** compose matrix or TRS and every ancestor.
- **`Gltf.write()` / `write_file(path, glb)`** write the document back as JSON or `.glb`.
- **`raw`** on every view is the `*c.X` underneath, for what is not wrapped.

## What is bound, and what is not

The C layer (`sh.sysl.cgltf.c`) is every declaration in `cgltf.h` and `cgltf_write.h`, written by
`sysl import-c`: 37 + 2 functions, 50 records and unions (every one checked against the header's `sizeof`
and `offsetof` by an `@assert` at build time, on the target being built), and every enumerator as a
`c const`. Nothing in the headers is left out of it.

The pleasant layer wraps all of the core specification, `KHR_materials_pbrMetallicRoughness`, `KHR_lights_punctual`,
`KHR_materials_unlit`, `KHR_materials_variants` (names), extras and extension names. **Deliberately not wrapped**,
and reachable through `.raw`:

- the other material extensions (`clearcoat`, `sheen`, `volume`, `transmission`, `iridescence`,
  `anisotropy`, `specular`, `ior`, `emissive_strength`, `dispersion`, `diffuse_transmission`,
  `pbr_specular_glossiness`), the `KHR_texture_transform` block of a texture view, `EXT_mesh_gpu_instancing`,
  the Draco and meshopt compression descriptors and the per-material variant mappings. They are plain
  structs with the fields cgltf names; there is no accessor method per field to keep in step with them.
- cgltf's allocator and file-reading hooks (`cgltf_options.memory` and `.file`). The document is allocated
  with `malloc` and read with stdio; a program that needs its own allocator uses the C layer.
- the generic `extensions` arrays (`name` and raw JSON per extension) of each object.

## Three things cgltf does not do, which this package does

- **It does not bounds-check element reads.** `cgltf_accessor_read_float`, `read_uint` and `read_index` add
  `stride * index` to the buffer pointer and read, so an index past `count` reads past the buffer.
  `element`, `element_uint` and `index_at` check `i < count`.
- **`read_uint` of a float accessor succeeds and answers zeros.** `element_uint` answers `None`.
- **It does not validate on parse**, and every read trusts the document's ranges. `load` calls `validate`;
  with `parse`, call `validate` yourself for files you do not control.

A mesh's `extras.data` is never filled in by cgltf 1.15 (only the byte offsets are), so `extras()` falls
back to the offsets, which `copy_extras_json` reads out of the JSON.

## The tests

68 tests, `sysl test .`, run from the package directory. The oracle is the Khronos
[glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) (commit `8f49239`), vendored in
`models/`: **Box** (a matrix node and a coloured material, in all three containers: external files, embedded
`data:` URIs, `.glb`), **BoxTextured** (texture, image, sampler), **SimpleSkin** (skin, joints, weights,
inverse bind matrices, an animation) and **BoxAnimated** (two meshes, two channels). Every expected number in
the tests was read off the model's own JSON. The binary data has a second oracle: an accessor's `min` and
`max` are written in the JSON by the exporter, so unpacking the floats and taking the extremes ourselves must
reproduce them for every accessor in every model.

Documents written by hand cover what the models do not: cameras, lights, every material field, sampler mode,
animation path and interpolation, morph targets, sparse and normalised accessors, extras, variants,
`data:` URIs and base64. Errors: a missing file, empty and truncated input, bad JSON, glTF 1.0, a lying `.glb`
header, a dangling reference, a view past its buffer, a missing buffer file. Writing is checked by round trip
(`parse(write(g))`) and by `write_file` to a `.glb` that loads back with equal floats.

Run under AddressSanitizer (`SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .`: `instrumented: address
(1 binary)`, 68 passed). A mutation pass (nine deliberate faults in the wrapper: world matrix taken as local,
position and normal swapped, two wrap modes swapped, `min` read from `max`, `load` not validating, base64
padding ignored, an inverted optional, the bounds guard removed, the NUL left on `write`) turned seventeen
tests red, every fault caught.

## Vendored

The two headers are carried in `sh/sysl/cgltf/c/`, unedited, so that the library builds for a board. Upstream
v1.15, tarball `cgltf-1.15.tar.gz` (`https://github.com/jkuhlmann/cgltf/archive/refs/tags/v1.15.tar.gz`),
SHA-256 `84e352092e5cd6aab7f66de62ddb66beb5e6f18d412ca9d12950d7a55bfef25a`. Both implementations compile with
`arm-none-eabi-gcc -c -mcpu=cortex-m33 -O2` (newlib); `clang --target=thumbv7m-none-eabi` has no libc headers
(`assert.h`), so a bare target needs one. cgltf's licence is MIT (`LICENSE`).

`models/` carries the sample models and their own `LICENSE.md` files: Box, BoxAnimated and BoxTextured are
CC-BY 4.0 (BoxTextured's logo is a Cesium trademark), SimpleSkin is CC0.
