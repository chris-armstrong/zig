# Zig libc Tooling Reference

This document explains how Zig handles C library headers and linking across different platforms (glibc, MinGW, macOS). It covers the `process_headers` tool, library generation strategies, and potential generalizations to other ecosystems.

## Table of Contents

1. [Process Headers Tool](#process-headers-tool)
2. [Building Linking Libraries](#building-linking-libraries)
3. [Generalization Opportunities](#generalization-opportunities)
4. [Platform Comparison](#platform-comparison)

---

## Process Headers Tool

**Location:** `tools/process_headers.zig`

### Purpose

Deduplicates C library headers across multiple architectures and platforms, reducing storage from ~45MB to ~12MB (60-70% reduction).

### How It Works

#### 1. Architecture Mapping

Different architectures are mapped to unified output directories:

```zig
const glibc_targets = [_]LibCTarget{
    // ARM variants share destination
    .{ .arch = .arm, .abi = .gnueabi, .dest = "arm-linux-gnu" },
    .{ .arch = .arm, .abi = .gnueabihf, .dest = "arm-linux-gnu" },  // Same dest
    .{ .arch = .armeb, .abi = .gnueabi, .dest = "arm-linux-gnu" },

    // x86 variants
    .{ .arch = .x86, .abi = .gnu, .dest = "x86-linux-gnu" },
    .{ .arch = .x86_64, .abi = .gnu, .dest = "x86-linux-gnu" },
    .{ .arch = .x86_64, .abi = .gnux32, .dest = "x86-linux-gnu" },
};
```

**Supported Targets:**
- **glibc**: 30+ targets (ARM, x86, x86_64, MIPS, PowerPC, RISC-V, s390x, SPARC, etc.)
- **musl**: 16+ targets
- **FreeBSD**: 7 targets
- **NetBSD**: 12 targets

#### 2. Content-Addressable Deduplication

Uses Blake3 hashing with path + content:

```zig
// Hash includes both path and content
hasher = Blake3.init(.{});
hasher.update(rel_path);           // "bits/types.h"
hasher.update(trimmed_content);    // File content (whitespace trimmed)
hasher.final(hash);

// Track duplicates
if (hash_table.contains(hash)) {
    hit_count += 1;  // Found duplicate
    bytes_saved += file_size;
}
```

**Key Data Structures:**
- `PathTable`: Maps header paths → target → content hash
- `HashToContents`: Maps content hash → file bytes, hit count, generic flag
- `TargetToHash`: Maps architecture → header hashes

#### 3. Promotion Algorithm

Headers appearing in 2+ architectures are promoted to `generic/`:

```zig
for (each_header_path) {
    // Find most common version across architectures
    sort_by_hit_count(all_versions);
    const best = versions[0];

    if (best.hit_count > 1) {
        // Promote to generic-glibc/
        write_file("generic-glibc/" ++ path, best.bytes);
        best.is_generic = true;
    }

    // Write arch-specific variants
    for (other_versions) {
        write_file(arch ++ "/" ++ path, version.bytes);
    }
}
```

#### 4. Directory Structure Output

```
lib/libc/include/
├── generic-glibc/           # Headers in 2+ architectures (95%+)
│   ├── stdio.h
│   ├── stdlib.h
│   └── bits/
├── arm-linux-gnu/           # ARM-specific (soft+hard float merged)
│   └── bits/endian.h
├── x86-linux-gnu/           # x86 + x86_64 + x32
│   └── bits/wordsize.h
├── aarch64-linux-gnu/
├── mips-linux-gnu/
└── powerpc-linux-gnu/
```

#### 5. Vendor-Specific Naming

Different C libraries use different directory naming conventions:

```zig
const libc_dir = switch (vendor) {
    .glibc => try std.zig.target.glibcRuntimeTriple(arch, .linux, abi),
    // "aarch64-linux-gnu", "x86_64-linux-gnu"

    .musl => std.zig.target.muslArchName(arch, abi),
    // "aarch64", "x86_64"

    .freebsd => switch (arch) {
        .arm => "armv7",
        .x86 => "i386",
        .x86_64 => "amd64",
        else => @tagName(arch),
    },

    .netbsd => switch (arch) {
        .arm => if (abi == .eabihf) "evbarmv7hf" else "evbarmv7",
        .aarch64 => "evbarm64",
        .m68k => "mac68k",
        else => ...,
    },
};
```

### Key Features

**Space Optimization**
- Reports total bytes vs. deduplicated bytes
- Warns about missed optimization opportunities
- Typical savings: 60-70%

**Overwrite Handling**
- When `.dest` causes collisions, allows overwrites with warnings
- Example: `powerpc64le` and `powerpc64` both map to `powerpc-linux-gnu`
- Conflicting files like `bits/long-double.h` are manually patched post-processing

**File Discovery**
- Recursively walks directory trees
- Handles symlinks
- Normalizes whitespace before hashing
- Maximum file size: 2GB

---

## Building Linking Libraries

Zig uses three completely different strategies for glibc, MinGW, and macOS.

### glibc (Linux) - Stub Generation

**Strategy:** Binary abilists → On-demand stub generation

#### The abilists File

**Location:** `lib/libc/glibc/abilists` (248KB binary blob)

**Format:**
```
[Header]
  num_libraries: u8                    → 8 (m, c, ld, resolv, pthread, dl, rt, util)
  library_names: [N]cstr               → "m\0c\0ld\0..."

[Versions]
  num_versions: u8                     → ~33 versions
  versions: [N]{u8,u8,u8}              → (2.17, 2.18, ..., 2.39)

[Targets]
  num_targets: u8                      → ~32 architectures
  target_triples: [N]cstr              → "x86_64-linux-gnu\0arm-linux-gnueabi\0..."

[Symbol Inclusions]
  For each version × target × library:
    symbol_data: variable length       → Names, types, sizes, versions
```

**Parsing:** `src/libs/glibc.zig:60-157`

```zig
pub fn loadMetaData(gpa: Allocator, contents: []const u8) !*ABI {
    var index: usize = 0;

    // Parse library names and verify
    const libs_len = contents[index]; index += 1;

    // Parse versions (major.minor.patch triples)
    const versions_len = contents[index]; index += 1;
    for (0..versions_len) |i| {
        versions[i] = .{
            .major = contents[index + 0],
            .minor = contents[index + 1],
            .patch = contents[index + 2],
        };
        index += 3;
    }

    // Parse target architectures
    const targets_len = contents[index]; index += 1;
    for (0..targets_len) |i| {
        const target_name = mem.sliceTo(contents[index..], 0);
        targets[i] = parseArchOsAbi(target_name);
        index += target_name.len + 1;
    }

    // Rest is symbol data used at link time
    return .{
        .all_versions = versions,
        .all_targets = targets,
        .inclusions = contents[index..],
    };
}
```

#### CRT File Generation

**Built from source at compile time** (not pre-compiled):

**Scrt1.o** (`src/libs/glibc.zig:187-238`)
```zig
const target_ver = target.os.versionRange().gnuLibCVersion().?;
const start_old_init_fini = target_ver.order(.{ .major = 2, .minor = 33 }) != .gt;

// Version-aware source selection
const src_path = if (start_old_init_fini) "start-2.33.S" else "start.S";

// Compile three object files
const files = [_]CSourceFile{
    // 1. Architecture-specific entry point
    .{ .src_path = start_asm_path(comp, arena, src_path) },

    // 2. ELF ABI note
    .{ .src_path = "csu/abi-note.S" },

    // 3. Initialization code
    .{ .src_path = "csu/init.c" },
};

return comp.build_crt_file("Scrt1", .Obj, &files, .{});
```

**Architecture mapping** (`glibc.zig:358-409`):
```zig
fn start_asm_path(arch: Cpu.Arch) []const u8 {
    return switch (arch) {
        .x86_64 => "sysdeps/x86_64/start.S",
        .aarch64 => "sysdeps/aarch64/start.S",
        .arm => "sysdeps/arm/start.S",
        .riscv32, .riscv64 => "sysdeps/riscv/start.S",
        .powerpc64 => "sysdeps/powerpc/powerpc64/start.S",
        // ... etc
    };
}
```

**libc_nonshared.a** (`glibc.zig:240-354`)

Contains symbols that cannot be in shared libraries:

```zig
const deps = [_]Dep{
    .{ .path = "stdlib/atexit.c" },
    .{ .path = "stdlib/at_quick_exit.c" },
    .{ .path = "sysdeps/pthread/pthread_atfork.c" },
    .{ .path = "debug/stack_chk_fail_local.c" },

    // Version-conditional (glibc ≤ 2.32 only)
    .{ .path = "io/stat-2.32.c", .include = (version <= 2.32) },
    .{ .path = "io/fstat-2.32.c", .include = (version <= 2.32) },

    // Version-conditional (glibc ≤ 2.33 only)
    .{ .path = "csu/elf-init-2.33.c", .include = (version <= 2.33) },
};
```

#### Stub Shared Libraries

Generated **at link time** (not shipped):

```zig
// Conceptual - actual implementation in linker
fn generateGlibcStub(lib_name: []const u8, version: Version) !void {
    const abi = loadMetaData(abilists_contents);

    // Create ELF shared object with:
    // - SONAME: "libc.so.6"
    // - Symbol table: ~3000 symbols with versions
    // - Version definitions: GLIBC_2.2.5, GLIBC_2.17, etc.
    // - NO actual code (st_value = 0, st_shndx = SHN_UNDEF)

    for (symbols_from_abilists) |sym| {
        addDynSym(.{
            .name = sym.name,
            .version = sym.version,
            .st_info = STT_FUNC,
            .st_value = 0,        // No implementation
            .st_shndx = SHN_UNDEF,
        });
    }
}
```

**Key Point:** These are empty shells for compile-time linking. Runtime uses system `/lib/x86_64-linux-gnu/libc.so.6`.

#### Update Process

External tool: https://github.com/ziglang/glibc-abi-tool

```bash
# 1. Build all glibc versions/architectures
glibc-abi-tool build 2.17 2.18 ... 2.39

# 2. Extract symbol tables
glibc-abi-tool extract > abilists

# 3. Update headers
zig run tools/process_headers.zig -- \
    --abi glibc \
    --out lib/libc/include \
    --search-path /glibc-builds

# 4. Update CRT source files
zig run tools/update_glibc.zig -- \
    /glibc-2.39-source \
    lib/libc/glibc
```

---

### MinGW (Windows) - Import Library Generation

**Strategy:** .def files → Preprocess → Generate .lib archives

#### Input: Module Definition Files

**Shipped with Zig:** 2,651 .def files (8.5MB)

```
lib/libc/mingw/
├── lib-common/        # ~2000 files (platform-independent)
│   ├── kernel32.def.in
│   ├── user32.def
│   ├── advapi32.def.in
│   └── ...
├── lib32/             # x86-specific
├── lib64/             # x86_64-specific
├── libarm32/          # ARM32-specific
└── crt/               # CRT source files
```

**Example: kernel32.def.in**
```c
#include "func.def.in"      // Preprocessor support

LIBRARY "KERNEL32.dll"
EXPORTS
AcquireSRWLockExclusive
CreateFileA
CreateFileW
ReadFile
WriteFile
CloseHandle
GetLastError
// ... 1000+ symbols
```

#### Build Pipeline

**Location:** `src/libs/mingw.zig:234-400`

**1. Preprocessing** (lines 302-331)

Uses Aro (Zig's C preprocessor) to handle `#ifdef`, `#include`:

```zig
var aro_comp = aro.Compilation.init(gpa, arena, io, &diagnostics, cwd);
aro_comp.target = target.*;

// Add include path for shared definitions
const include_dir = "lib/libc/mingw/def-include";
try aro_comp.include_dirs.append(gpa, include_dir);

// Preprocess .def.in → .def
var pp = aro.Preprocessor.init(&aro_comp, .{ .provided = 0 });
try pp.preprocessSources(&.{ def_file_source, builtin_macros });

const preprocessed = try pp.prettyPrintTokens();
```

**2. Parsing** (lines 354-367)

```zig
const machine_type = target.toCoffMachine();  // I386, AMD64, ARM64

var module_def = def.parse(
    gpa,
    preprocessed_content,
    machine_type,
    .mingw,
    &def_diagnostics
) catch |err| {
    try def_diagnostics.writeMsg(stderr, preprocessed_content);
    return error.WritingImportLibFailed;
};
```

Creates:
```zig
ModuleDefinition {
    .name = "KERNEL32.dll",
    .exports = [
        .{ .name = "CreateFileW", .type = .CODE },
        .{ .name = "ReadFile", .type = .CODE },
        .{ .name = "GlobalAlloc", .type = .CODE },
        // ... ~1000 more
    ],
}
```

**3. Symbol Fixup** (line 369)

Handles calling convention decorations:

```zig
module_def.fixupForImportLibraryGeneration(machine_type);

// For I386 (32-bit):
// - Remove @N suffix from stdcall functions
// - _CreateFileW@28 → CreateFileW (for IMPORT_NAME_UNDECORATE)
// - Add leading underscore for cdecl

// For AMD64/ARM64:
// - No changes needed (no decoration)
```

**4. Generate COFF Archive Members** (line 371)

```zig
const members = try implib.getMembers(gpa, module_def, machine_type);

// Creates ~1003 archive members for kernel32.lib:
// - 1 Import Descriptor (kernel32.dll metadata)
// - 1 Null Import Descriptor
// - 1 Null Thunk
// - ~1000 Short Import members (one per symbol)
```

**5. Write .lib File** (lines 378-385)

```zig
const lib_file = try o_dir.createFile("kernel32.lib", .{});
var file_writer = lib_file.writer(&buffer);
try implib.writeCoffArchive(gpa, &file_writer.interface, members);

// Output format (COFF Archive):
// !<arch>\n
// [First Linker Member]     - Big-endian symbol table
// [Second Linker Member]    - Little-endian symbol table
// [Import Descriptor]
// [Null Import Descriptor]
// [Null Thunk]
// [Short Import: CreateFileW]
// [Short Import: ReadFile]
// ... (1000+ more)
```

**Size:** ~150KB for kernel32.lib with 1000+ symbols

#### Architecture Selection

**Location:** `mingw.zig:418-447`

```zig
fn findDef(target: *const std.Target, lib_name: []const u8) ![]u8 {
    const lib_path = switch (target.cpu.arch) {
        .thumb => "libarm32",
        .aarch64 => "libarm64",
        .x86 => "lib32",
        .x86_64 => "lib64",
        else => unreachable,
    };

    // Search order:
    // 1. lib/libc/mingw/<arch>/kernel32.def
    // 2. lib/libc/mingw/lib-common/kernel32.def
    // 3. lib/libc/mingw/lib-common/kernel32.def.in
}
```

#### CRT Files

Also built from source:

```zig
.crt2_o => {
    // Compiled from lib/libc/mingw/crt/crtexe.c
    // Entry point for executables
},

.dllcrt2_o => {
    // Compiled from lib/libc/mingw/crt/crtdll.c
    // Entry point for DLLs
},

.libmingw32_lib => {
    // Combines ~100 source files:
    // - Generic: Complex math, POSIX compatibility
    // - Architecture-specific: x86 assembly, ARM intrinsics
},
```

#### Update Process

**Tool:** `tools/update_mingw.zig`

```bash
# Sync .def files from MinGW-w64 source
zig run tools/update_mingw.zig -- \
    lib/libc/mingw \
    /path/to/mingw-w64-source

# Automatically:
# - Copies new/updated .def and .def.in files
# - Excludes blacklisted versions (old MSVC runtimes)
# - Excludes platform variants (_windowsapp.def, _onecore.def)
# - Preserves architecture-specific organization
```

---

### macOS - TBD (Text-Based Dylib Stubs)

**Strategy:** Single YAML file → Direct parsing (no build step!)

#### The libSystem.tbd File

**Location:** `lib/libc/darwin/libSystem.tbd` (335KB, 3,828 lines)

**Contains 40 YAML documents** - one per system library:

```yaml
--- !tapi-tbd
tbd-version:     4
targets:         [ x86_64-macos, arm64-macos, arm64e-macos,
                   x86_64-maccatalyst, arm64-maccatalyst ]
install-name:    '/usr/lib/libSystem.B.dylib'
current-version: 1356

reexported-libraries:
  - targets:     [ x86_64-macos, arm64-macos, arm64e-macos ]
    libraries:
      - '/usr/lib/system/libsystem_c.dylib'
      - '/usr/lib/system/libsystem_malloc.dylib'
      - '/usr/lib/system/libsystem_pthread.dylib'
      # ... 35+ system libraries

exports:
  # x86_64-specific
  - targets:     [ x86_64-macos ]
    symbols:     [ 'R8289209$_close', 'R8289209$_fork' ]

  # ARM64-specific
  - targets:     [ arm64-macos ]
    symbols:     [ '_arm64_atomic_load' ]

  # Universal (all architectures)
  - targets:     [ x86_64-macos, arm64-macos, arm64e-macos ]
    symbols:     [ '_printf', '_malloc', '_free', '_pthread_create' ]
    weak_symbols: [ '_weak_func' ]

--- !tapi-tbd
tbd-version:     4
targets:         [ x86_64-macos, arm64-macos, arm64e-macos ]
install-name:    '/usr/lib/system/libsystem_c.dylib'
parent-umbrella:
  - targets:     [ x86_64-macos, arm64-macos, arm64e-macos ]
    umbrella:    System
exports:
  - targets:     [ x86_64-macos, arm64-macos, arm64e-macos ]
    symbols:     [ '_strlen', '_strcpy', '_memcpy', '_strcmp' ]
```

#### Parsing at Link Time

**Location:** `src/link/MachO/Dylib.zig:240-340`

**No intermediate files are generated!**

```zig
fn parseTbd(self: *Dylib, macho_file: *MachO) !void {
    // 1. Load and parse YAML
    var lib_stub = LibStub.loadFromFile(gpa, file) catch {
        return error.MalformedTbd;
    };
    defer lib_stub.deinit();

    // lib_stub.inner contains all 40 YAML documents
    const umbrella_lib = lib_stub.inner[0];  // libSystem.B.dylib

    // 2. Extract version info
    var id = try Id.default(gpa, umbrella_lib.installName());
    if (umbrella_lib.currentVersion()) |version| {
        try id.parseCurrentVersion(version);  // "1356"
    }

    // 3. Match current compilation target
    const cpu_arch = macho_file.getTarget().cpu.arch;
    const platform = macho_file.platform.toApplePlatform();
    var matcher = try TargetMatcher.init(gpa, cpu_arch, platform);

    // 4. Extract symbols for matching targets only
    for (lib_stub.inner) |elem| {
        if (!(try matcher.matchesTargetTbd(elem))) continue;

        switch (elem) {
            .v4 => |stub| {
                if (stub.exports) |exports| {
                    for (exports) |exp| {
                        // Check if export matches our target
                        if (!matcher.matchesTarget(exp.targets)) continue;

                        // Add regular symbols
                        if (exp.symbols) |symbols| {
                            for (symbols) |sym_name| {
                                try self.addExport(gpa, sym_name, .{});
                            }
                        }

                        // Add weak symbols
                        if (exp.weak_symbols) |symbols| {
                            for (symbols) |sym_name| {
                                try self.addExport(gpa, sym_name, .{ .weak = true });
                            }
                        }

                        // Add Objective-C classes
                        if (exp.objc_classes) |classes| {
                            for (classes) |class_name| {
                                try self.addObjCClass(gpa, class_name);
                            }
                        }
                    }
                }
            },
            .v3 => |stub| {
                // Similar handling for TBD v3 format
            },
        }
    }
}
```

#### Target Matching

```zig
const TargetMatcher = struct {
    fn matchesTargetTbd(self: TargetMatcher, tbd: Tbd) !bool {
        const targets = try tbd.targets(gpa);
        // targets = ["x86_64-macos", "arm64-macos", "arm64e-macos"]

        for (targets) |target_triple| {
            var it = mem.split(u8, target_triple, '-');
            const arch = it.next();      // "arm64"
            const os = it.next();        // "macos"

            if (matchesArch(self.arch, arch) and
                matchesOS(self.platform, os)) {
                return true;
            }
        }
        return false;
    }
};
```

**Example:**
```
Compiling for: arm64-macos
TBD targets: [ x86_64-macos, arm64-macos, arm64e-macos ]

Match: arm64-macos ✓

Symbols extracted:
  ✓ Universal: _printf, _malloc, _free
  ✓ ARM64-only: _arm64_atomic_load
  ✗ x86_64-only symbols: SKIPPED
```

#### Re-exports and Umbrella Libraries

macOS uses "umbrella" libraries that re-export other dylibs:

```zig
// Parse re-exports
if (exp.re_exports) |re_exports| {
    for (re_exports) |lib_path| {
        // lib_path = "/usr/lib/system/libsystem_malloc.dylib"
        const dep_id = try Id.default(gpa, lib_path);
        try self.dependents.append(gpa, dep_id);
    }
}
```

**Result:** Linking against `-lSystem` automatically provides symbols from 35+ system libraries.

#### No CRT Files

macOS doesn't require explicit CRT objects:
- No crt1.o / Scrt1.o equivalent
- No libc_nonshared.a equivalent
- Dynamic linker (`/usr/lib/dyld`) handles all initialization

#### Headers

**Location:** `lib/libc/include/any-macos-any/`

Standard SDK headers shipped with Zig:
- stdio.h, stdlib.h, etc.
- sys/ directory with POSIX headers
- Darwin-specific headers (mach/, os/, etc.)

**No deduplication needed** - single macOS platform.

#### Update Process

Simply copy new SDK's `.tbd` file:

```bash
# Extract from macOS SDK
cp /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/lib/libSystem.tbd \
   lib/libc/darwin/libSystem.tbd

# No build step required!
```

---

## Generalization Opportunities

The process_headers deduplication concept can be applied to other ecosystems.

### Core Algorithm (Universal)

```zig
// Generic deduplicator
const Deduplicator = struct {
    hash_strategy: HashStrategy,
    promotion_threshold: PromotionStrategy,

    pub fn addFiles(
        self: *Deduplicator,
        source_dir: []const u8,
        target_name: []const u8,
    ) !void;

    pub fn writeOutput(
        self: *Deduplicator,
        output_dir: []const u8,
        generic_dir_name: []const u8,
    ) !Stats;
};

const HashStrategy = enum {
    content_only,           // Pure content addressing
    path_and_content,       // Current behavior (good for headers)
    path_prefix_and_content,
};

const PromotionStrategy = union(enum) {
    min_count: usize,       // Promote if hit_count >= N
    min_percentage: f64,    // Promote if hit_count >= N% of targets
    always,                 // Promote everything (hit_count >= 1)
};
```

### Language-Specific Applications

#### Python Wheels

**Problem:** Native extension packages ship identical pure-Python code across all platform wheels.

**Solution:**
```
dist/
├── generic/
│   ├── mypackage/
│   │   ├── __init__.py       # Pure Python (identical)
│   │   ├── utils.py
│   │   └── py.typed
│   ├── README.md
│   └── LICENSE
├── manylinux_2_17_x86_64/
│   └── mypackage/_native.cpython-311-x86_64-linux-gnu.so
└── musllinux_1_1_aarch64/
    └── mypackage/_native.cpython-311-aarch64-linux-musl.so
```

**Savings:** 70-90% for packages with small native components.

#### Node.js Native Addons

**Problem:** Packages like `sharp`, `sqlite3` ship identical JavaScript across platforms.

**Solution:**
```
node_modules/sharp/
├── generic/
│   └── lib/              # JS code (identical)
├── linux-x64-node108/
│   └── sharp.node
├── darwin-arm64-node108/
│   └── sharp.node
└── win32-x64-node108/
    └── sharp.node
```

**Impact:** 80%+ storage savings on npm registry.

#### Rust Documentation

**Problem:** `cargo doc` generates near-identical HTML across platforms.

**Use Case:** Deduplicate docs.rs builds across targets.

```
target/doc/
├── generic/
│   ├── tokio/            # 95% identical
│   └── serde/
└── x86_64-pc-windows-msvc/
    └── tokio/            # Platform-specific APIs only
```

#### Multi-arch Docker Images

**Problem:** Docker image layers contain redundant files across architectures.

**Solution:** Deduplicate common layers before architecture-specific layers.

### Design Considerations

**1. File Type Flexibility**

```zig
const FileHandling = enum {
    text_normalize_whitespace,    // Current (good for headers)
    text_preserve_whitespace,
    binary_exact,
    binary_ignore_metadata,       // Ignore timestamps in archives
};
```

**2. Hash Strategy**

```zig
// Include path in hash?
// YES for headers: stdio.h vs string.h can be identical
// NO for assets: image1.png and image2.png should dedupe
```

**3. Promotion Threshold**

```zig
// Headers: Promote if shared by 2+ architectures
// Assets: Promote only if shared by 50%+ targets
// Documentation: Always promote (hit_count >= 1)
```

**4. Collision Handling**

```zig
const CollisionStrategy = enum {
    error_on_collision,     // Fail if same path has different content
    warn_and_use_first,
    warn_and_use_last,      // Current behavior
    version_both,           // Create name.v1, name.v2
};
```

**5. Incremental Updates**

```zig
// For large libraries, track state:
const StateFile = struct {
    version: u32,
    last_run: i64,
    file_hashes: HashMap(path, struct {
        content_hash: [32]u8,
        mtime: i64,
    }),
};

// Skip unchanged files
if (state.file_hashes.get(path)) |cached| {
    const stat = try file.stat();
    if (cached.mtime == stat.mtime) continue;
}
```

### Recommended Architecture

**Generic core** + **Language-specific adapters**:

```zig
// lib/deduplicator.zig - Universal
pub const ContentDeduplicator = struct { ... };

// tools/dedup_python_wheels.zig
const python = @import("dedup/python.zig");

pub fn main() !void {
    var dedup = ContentDeduplicator.init(allocator, .{
        .hash_strategy = .content_only,
        .promotion_threshold = .{ .min_count = 2 },
    });

    const adapter = python.getAdapter();

    for (config.wheels) |wheel| {
        // Adapter extracts wheel, provides file classification
        try dedup.processTarget(wheel.platform, wheel.path, .{
            .adapter = adapter,
        });
    }

    const stats = try dedup.writeOutput(config.output_dir, "generic");

    if (adapter.postProcess) |rebuild| {
        // Rebuild wheels with deduplicated structure
        try rebuild(config.output_dir);
    }
}
```

**Language adapters provide:**
- File type classification (binary vs. text)
- Custom hashing (e.g., strip comments)
- Post-processing (repackage archives)

---

## Platform Comparison

### Summary Table

| Aspect | glibc (Linux) | MinGW (Windows) | macOS |
|--------|---------------|-----------------|-------|
| **Input Format** | Binary abilists (248KB) | 2,651 .def files (8.5MB) | 1 .tbd YAML (335KB) |
| **Build Time** | Generate stub .so | Generate .lib archives | **No build step** |
| **Preprocessing** | None | C preprocessor (Aro) | None |
| **Symbol Count** | ~3,000 per library | ~1,000 per DLL | ~10,000 total |
| **Architectures** | 32 (separate abilists entries) | 4 (lib32/lib64/libarm32/libarm64) | 6 (in single .tbd) |
| **Versioning** | Symbol versions (GLIBC_2.17) | None (DLL versioning) | install-name + versions |
| **CRT Files** | Built from source | Built from source | **Not needed** |
| **Cache Output** | Stub .so files | .lib archives (~50MB) | **0 bytes** |
| **Link Speed** | Fast | Medium | **Fastest** |
| **Headers** | Deduplicated (process_headers) | Not deduplicated | Not needed (single platform) |

### Size on Disk

```bash
lib/libc/glibc/:   2.0 MB  (248KB abilists + source)
lib/libc/mingw/:   8.5 MB  (.def + source files)
lib/libc/darwin/:  335 KB  (just libSystem.tbd)
```

### Philosophy

**glibc: Version Flexibility**
- Support 17 years of versions (2.17-2.39)
- Symbol versioning critical for ABI stability
- Binary format for efficiency
- On-demand stub generation

**MinGW: Windows Compatibility**
- Comprehensive coverage (2,651 DLLs)
- Exact symbol name matching
- Calling convention handling
- Preprocessor for platform variants

**macOS: Apple Integration**
- Single unified system library
- No intermediate files
- YAML for human readability
- Dyld handles complexity

### Real-World Example

Compiling "Hello World" with `-lc`:

```bash
# Linux (glibc)
zig build-exe -target x86_64-linux-gnu.2.31 hello.zig -lc
→ Load abilists (248KB parse)
→ Generate libc.so.6 stub (~500KB in cache)
→ Link against stub
→ Runtime: /lib/x86_64-linux-gnu/libc.so.6

# Windows (MinGW)
zig build-exe -target x86_64-windows-gnu hello.zig -lc
→ Find lib64/kernel32.def
→ Preprocess with Aro
→ Generate kernel32.lib (~150KB, cached)
→ Link against .lib
→ Runtime: C:\Windows\System32\kernel32.dll

# macOS
zig build-exe -target arm64-macos hello.zig -lc
→ Parse libSystem.tbd (335KB YAML)
→ NO intermediate files
→ Link directly
→ Runtime: /usr/lib/libSystem.B.dylib
```

---

## File Locations Quick Reference

### Tools
- `tools/process_headers.zig` - Header deduplication
- `tools/update_glibc.zig` - Update glibc CRT sources
- `tools/update_mingw.zig` - Update MinGW .def files

### Source Code
- `src/libs/glibc.zig` - glibc stub/CRT generation
- `src/libs/mingw.zig` - MinGW import lib generation
- `src/libs/mingw/def.zig` - .def file parser
- `src/libs/mingw/implib.zig` - COFF archive writer
- `src/link/tapi.zig` - TBD YAML parser
- `src/link/MachO/Dylib.zig` - macOS dylib handling

### Data Files
- `lib/libc/glibc/abilists` - Binary symbol database (248KB)
- `lib/libc/mingw/lib-common/*.def` - Windows DLL definitions (2,651 files)
- `lib/libc/darwin/libSystem.tbd` - macOS system library (335KB)

### Headers
- `lib/libc/include/generic-glibc/` - Deduplicated glibc headers
- `lib/libc/include/x86-linux-gnu/` - x86-specific glibc headers
- `lib/libc/include/any-windows-any/` - MinGW headers
- `lib/libc/include/any-macos-any/` - macOS SDK headers

### Source Files (Built on Demand)
- `lib/libc/glibc/csu/` - glibc CRT startup
- `lib/libc/glibc/sysdeps/` - Architecture-specific code
- `lib/libc/mingw/crt/` - MinGW CRT startup

---

## Further Reading

- **glibc-abi-tool**: https://github.com/ziglang/glibc-abi-tool
- **universal-headers**: https://github.com/ziglang/universal-headers
- **MinGW-w64**: https://www.mingw-w64.org/
- **Apple TBD format**: Part of Apple's SDK distribution
- **COFF Archive Format**: Microsoft PE/COFF Specification
- **ELF Symbol Versioning**: GNU extension to ELF format

---

*Last updated: 2025-11-09*
