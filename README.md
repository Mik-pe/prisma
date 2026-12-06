# Prisma

**A pure-Dunder cross-target GPU shader compiler.**

Write shaders once in **Prisma Shading Language (`.prisma`)** and compile natively to both **SPIR-V 1.3** (Vulkan) and **Apple Metal Shading Language (MSL)** — with **zero C/C++ shims**, **zero `libshaderc`**, **zero `glslang`**, and **zero `SPIRV-Cross`** dependencies.

---

## Highlights

- **Single modern shader language** — clean Rust/WGSL-inspired syntax with strict typing, `struct` std430 layouts, swizzles, push constants, storage buffers, sampled textures, and storage images.
- **Dual native backends** — emits spec-compliant **SPIR-V 1.3** binary words (`[]u32`) for Vulkan and clean, human-readable **MSL** source for Apple Silicon / macOS / iOS.
- **Zero external toolchain** — lexer, parser, semantic checker, typed IR, SPIR-V emitter, SPIR-V disassembler, and Metal emitter are all written 100% in pure Dunder 2.0.
- **Automatic Metal plumbing** — transitive resource-binding analysis automatically forwards push constants, buffers, textures, and samplers through helper function chains, bundles loose `@location(N)` vertex/fragment inputs into `[[stage_in]]` structs, and applies `[[flat]]` to integer varyings.

---

## Quick Example

### 1. Write a `.prisma` shader

```rust
// examples/triangle.prisma
struct VsOut {
    @builtin(position) pos: vec4,
    @location(0) color: vec3,
}

@vertex
fn vs_main(@builtin(vertex_index) vid: u32) -> VsOut {
    var p: vec2 = vec2(0.0, 0.0);
    var c: vec3 = vec3(1.0, 1.0, 1.0);

    if vid == 0u {
        p = vec2(0.0, 0.6);
        c = vec3(1.0, 0.25, 0.35);
    } else if vid == 1u {
        p = vec2(-0.6, -0.5);
        c = vec3(0.2, 0.9, 0.45);
    } else {
        p = vec2(0.6, -0.5);
        c = vec3(0.25, 0.55, 1.0);
    }

    return VsOut(vec4(p, 0.0, 1.0), c);
}

@fragment
fn fs_main(in: VsOut) -> @location(0) vec4 {
    return vec4(in.color, 1.0);
}
```

### 2. Compile from Dunder

```dunder
import prisma

fn build_shader(src: string) -> Result<(), string> {
    // Compile an entry point to SPIR-V 1.3 (Vulkan)
    spv_words := prisma.compile_spirv(src, "vs_main")?

    // Or compile every entry point + Metal MSL in one pass
    compiled := prisma.compile_all(src)?

    // Inspect human-readable SPIR-V disassembly
    asm := prisma.disassemble_spirv(&spv_words)?

    // Compile to Apple Metal Shading Language (MSL)
    msl := prisma.compile_msl(src)?

    print(f"SPIR-V: {spv_words.len * 4} bytes ({compiled.entries.len} entry points)")
    print(msl)
    .Ok(())
}
```

### 3. Compile from the CLI

```bash
# List entry points in a shader
cd cli && dunder run -- --entries ../examples/sdf_ui.prisma

# Emit Apple Metal (.metal)
cd cli && dunder run -- --target msl ../examples/triangle.prisma -o /tmp/triangle.metal

# Emit SPIR-V 1.3 binary (.spv)
cd cli && dunder run -- --target spv --entry fs_main ../examples/sdf_ui.prisma -o /tmp/sdf_ui_fs.spv

# Emit human-readable SPIR-V disassembly
cd cli && dunder run -- --target spv-asm --entry cs_blur ../examples/glass_blur.prisma
```

---

## Architecture

```text
                       .prisma source
                             │
                             ▼
                  ┌─────────────────────┐
                  │   Lexer (lexer.ddr) │  Tokens + source spans
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ Parser (parser.ddr) │  Arena AST (ast.ddr)
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ Checker (checker.ddr)│ Typechecking, std430 layout,
                  └──────────┬──────────┘  const eval, desugaring
                             │
                             ▼
                  ┌─────────────────────┐
                  │  Typed IR (ir.ddr)  │  Shared backend representation
                  └────┬───────────┬────┘
                       │           │
         ┌─────────────┘           └─────────────┐
         ▼                                       ▼
┌─────────────────────┐                 ┌─────────────────────┐
│   SPIR-V Emitter    │                 │     MSL Emitter     │
│  (spirv_emit.ddr)   │                 │   (msl_emit.ddr)    │
└──────────┬──────────┘                 └──────────┬──────────┘
           │                                       │
           ├──► SPIR-V 1.3 binary (.spv)           └──► Apple Metal (.metal)
           │
           ▼
┌─────────────────────┐
│ SPIR-V Disassembler │
│  (spirv_dis.ddr)    │  ──► Human-readable SPIR-V assembly
└─────────────────────┘
```

---

## Language Reference

### Types

| Prisma Type | Description | SPIR-V | Metal (MSL) |
| --- | --- | --- | --- |
| `void` | Empty return type | `OpTypeVoid` | `void` |
| `bool` | Boolean | `OpTypeBool` | `bool` |
| `i32` / `u32` / `f32` | 32-bit signed int, unsigned int, float | `OpTypeInt` / `OpTypeFloat 32` | `int` / `uint` / `float` |
| `vec2` / `vec3` / `vec4` | Float vectors | `OpTypeVector float 2..4` | `float2` / `float3` / `float4` |
| `ivec2` / `ivec3` / `ivec4` | Signed integer vectors | `OpTypeVector int 2..4` | `int2` / `int3` / `int4` |
| `uvec2` / `uvec3` / `uvec4` | Unsigned integer vectors | `OpTypeVector uint 2..4` | `uint2` / `uint3` / `uint4` |
| `mat2` / `mat3` / `mat4` | Column-major square float matrices | `OpTypeMatrix` | `float2x2` / `float3x3` / `float4x4` |
| `[T; N]` | Fixed-size array | `OpTypeArray` | `T name[N]` |
| `[]T` | Runtime-sized storage buffer array | `OpTypeRuntimeArray` | `device T*` / `const device T*` |
| `texture2d` | Sampled 2D float texture | `OpTypeImage 2D Sampled=1` | `texture2d<float>` |
| `sampler` | Texture sampler | `OpTypeSampler` | `sampler` |
| `storage_tex2d` | Storage 2D image (`rgba8`) | `OpTypeImage 2D Sampled=2` | `texture2d<float, access::...>` |

### Resource Bindings

| Prisma Declaration | SPIR-V Storage Class | Metal (MSL) Parameter |
| --- | --- | --- |
| `@push var pc: T;` | `PushConstant` | `constant T& pc [[buffer(30)]]` |
| `@binding(s, b) var<uniform> u: T;` | `Uniform` (`DescriptorSet s`, `Binding b`) | `constant T& u [[buffer(b)]]` |
| `@binding(s, b) var<storage, read> buf: []T;` | `StorageBuffer` (`NonWritable`) | `const device T* buf [[buffer(b)]]` |
| `@binding(s, b) var<storage, read_write> buf: []T;` | `StorageBuffer` | `device T* buf [[buffer(b)]]` |
| `@binding(s, b) var tex: texture2d;` | `UniformConstant` | `texture2d<float> tex [[texture(b)]]` |
| `@binding(s, b) var samp: sampler;` | `UniformConstant` | `sampler samp [[sampler(b)]]` |
| `@binding(s, b) var<read> img: storage_tex2d;` | `UniformConstant` (`NonWritable`) | `texture2d<float, access::read> img [[texture(b)]]` |
| `@binding(s, b) var<write> img: storage_tex2d;` | `UniformConstant` (`NonReadable`) | `texture2d<float, access::write> img [[texture(b)]]` |
| `@binding(s, b) var<read_write> img: storage_tex2d;` | `UniformConstant` | `texture2d<float, access::read_write> img [[texture(b)]]` |

### Entry Points & Stage I/O

| Attribute | Meaning | Metal (MSL) |
| --- | --- | --- |
| `@vertex` | Vertex shader entry point | `vertex <Ret> <name>(...)` |
| `@fragment` | Fragment shader entry point | `fragment <Ret> <name>(...)` |
| `@compute(x, y, z)` | Compute shader with workgroup size `(x, y, z)` | `kernel void <name>(...)` |
| `@location(N)` | Vertex attribute / inter-stage varying / color output | `[[attribute(N)]]` / `[[user(locN)]]` / `[[color(N)]]` |
| `@flat` | Flat (non-interpolated) varying (automatic for integer types) | `[[flat]]` |
| `@builtin(position)` | Clip-space vertex output position (`vec4`) | `[[position]]` |
| `@builtin(vertex_index)` | Vertex index (`u32`) | `[[vertex_id]]` |
| `@builtin(instance_index)` | Instance index (`u32`) | `[[instance_id]]` |
| `@builtin(frag_coord)` | Fragment window coordinates (`vec4`) | `[[position]]` |
| `@builtin(front_facing)` | Front-facing triangle flag (`bool`) | `[[front_facing]]` |
| `@builtin(global_invocation_id)` | Global compute thread ID (`uvec3`) | `[[thread_position_in_grid]]` |
| `@builtin(local_invocation_id)` | Threadgroup-local ID (`uvec3`) | `[[thread_position_in_threadgroup]]` |
| `@builtin(workgroup_id)` | Workgroup grid ID (`uvec3`) | `[[threadgroup_position_in_grid]]` |
| `@builtin(num_workgroups)` | Dispatch workgroup count (`uvec3`) | `[[threadgroups_per_grid]]` |

### Built-in Functions

| Category | Functions |
| --- | --- |
| **Math** | `abs`, `sign`, `floor`, `ceil`, `round`, `trunc`, `fract`, `min`, `max`, `clamp`, `mix`, `step`, `smoothstep`, `sqrt`, `inversesqrt`, `pow`, `exp`, `exp2`, `log`, `log2`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `fma`, `degrees`, `radians` |
| **Vector & Geometry** | `length`, `distance`, `dot`, `cross`, `normalize`, `reflect`, `refract`, `select` |
| **Derivatives (Fragment)** | `dpdx`, `dpdy`, `fwidth` |
| **Textures & Storage Images** | `sample(tex, samp, uv)`, `sample_lod(tex, samp, uv, lod)`, `tex_load(tex, coord)`, `tex_store(tex, coord, color)`, `tex_size(tex)` |
| **Buffers** | `array_len(buf)` |
| **Scalar Casts** | `f32(x)`, `i32(x)`, `u32(x)`, `bool(x)` |

---

## Example Shaders

| File | Stage(s) | What It Demonstrates |
| --- | --- | --- |
| [`examples/triangle.prisma`](examples/triangle.prisma) | Vertex + Fragment | Procedural RGB triangle via `@builtin(vertex_index)` |
| [`examples/sdf_ui.prisma`](examples/sdf_ui.prisma) | Vertex + Fragment | Instanced SDF rounded-rectangle UI renderer with anti-aliased fill, border, drop shadow, push constants, and storage buffer |
| [`examples/glass_blur.prisma`](examples/glass_blur.prisma) | Compute (`8x8x1`) | Separable Gaussian blur compute kernel with `storage_tex2d`, `tex_size`, `tex_load`, `tex_store`, and `for` loop |
| [`examples/mesh_pbr.prisma`](examples/mesh_pbr.prisma) | Vertex + Fragment | 3D lit mesh with uniform `mat4` transforms, vertex attributes, sampled albedo texture, and Fresnel/Blinn-Phong lighting |

---

## Running Tests

```bash
dunder test
```
