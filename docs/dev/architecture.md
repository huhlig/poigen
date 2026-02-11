# POIPG Architecture & Modularity

**Version:** 1.0  
**Last Updated:** February 11, 2026  
**Status:** Design Document

---

## Overview

This document outlines the modular crate architecture and plugin API design for the Point of Interest Procedural Generator (POIPG) system. The architecture emphasizes separation of concerns, extensibility, and maintainability.

---

## Crate Structure

### Workspace Organization

```
citygen/
├── Cargo.toml (workspace)
├── crates/
│   ├── poipg-core/          # Core data structures and traits
│   ├── poipg-math/          # Math utilities and geometry
│   ├── poipg-world/         # World representation (2.5D tiles)
│   ├── poipg-geometry/      # 3D geometry data structures
│   ├── poipg-generators/    # Generator trait and common utilities
│   ├── poipg-urban/         # Urban generation (roads, buildings)
│   ├── poipg-interior/      # Interior generation (floors, rooms)
│   ├── poipg-dungeon/       # Dungeon generation
│   ├── poipg-themes/        # Theme system and presets
│   ├── poipg-export/        # Export functionality (OBJ, FBX, glTF)
│   ├── poipg-visualizer/    # Bevy-based 3D visualizer
│   ├── poipg-plugin-api/    # Plugin system and API
│   └── poipg-cli/           # Command-line interface
├── plugins/                  # Example and official plugins
│   ├── example-generator/
│   ├── example-exporter/
│   └── example-theme/
└── examples/                 # Usage examples
```

---

## Core Crates

### 1. poipg-core

**Purpose:** Foundation types, traits, and utilities used across all crates.

**Exports:**
```rust
// Core traits
pub trait Generator {
    type Config;
    type Output;
    fn generate(&self, config: Self::Config) -> Result<Self::Output>;
}

pub trait Visualizable {
    fn visualize(&self) -> VisualizationData;
}

// Common types
pub struct Seed(pub u64);
pub struct Bounds { /* ... */ }
pub struct Metadata { /* ... */ }

// Error handling
pub type Result<T> = std::result::Result<T, Error>;
pub enum Error { /* ... */ }
```

**Dependencies:** None (or minimal: serde, thiserror)

---

### 2. poipg-math

**Purpose:** Math utilities, geometry operations, and spatial algorithms.

**Exports:**
```rust
// Re-export glam types
pub use glam::{Vec2, Vec3, IVec2, IVec3, Mat4, Quat};

// Geometry primitives
pub struct Polygon { /* ... */ }
pub struct Line { /* ... */ }
pub struct Rect { /* ... */ }

// Spatial indexing
pub struct Octree<T> { /* ... */ }
pub struct BVH<T> { /* ... */ }

// Noise functions
pub mod noise {
    pub fn perlin_2d(x: f32, y: f32, seed: u64) -> f32;
    pub fn simplex_2d(x: f32, y: f32, seed: u64) -> f32;
}
```

**Dependencies:** glam, noise-rs

---

### 3. poipg-world

**Purpose:** 2.5D tile-based world representation.

**Exports:**
```rust
pub struct World {
    tiles: Grid2D<Tile>,
    bounds: Bounds,
    metadata: Metadata,
}

pub struct Tile {
    pub position: IVec2,
    pub height: f32,
    pub tile_type: TileType,
    pub metadata: TileMetadata,
}

pub enum TileType {
    Empty,
    Floor,
    Wall,
    Ramp,
    Stairs,
}

impl World {
    pub fn new(width: i32, height: i32) -> Self;
    pub fn get_tile(&self, pos: IVec2) -> Option<&Tile>;
    pub fn set_tile(&mut self, pos: IVec2, tile: Tile);
    pub fn neighbors(&self, pos: IVec2) -> Vec<&Tile>;
}
```

**Dependencies:** poipg-core, poipg-math, serde

---

### 4. poipg-geometry

**Purpose:** 3D geometry data structures and operations.

**Exports:**
```rust
pub struct Mesh {
    pub vertices: Vec<Vertex>,
    pub indices: Vec<u32>,
    pub normals: Vec<Vec3>,
    pub uvs: Vec<Vec2>,
    pub material: MaterialId,
}

pub struct Vertex {
    pub position: Vec3,
    pub normal: Vec3,
    pub uv: Vec2,
}

pub struct GeometryNode {
    pub mesh: Option<Mesh>,
    pub transform: Transform,
    pub children: Vec<GeometryNode>,
    pub metadata: Metadata,
}

pub struct Scene {
    pub root: GeometryNode,
    pub materials: Vec<Material>,
}

// Conversion from World to Scene
impl From<&World> for Scene {
    fn from(world: &World) -> Self;
}
```

**Dependencies:** poipg-core, poipg-math, poipg-world

---

### 5. poipg-generators

**Purpose:** Common generator traits and utilities.

**Exports:**
```rust
pub trait SteppableGenerator: Generator {
    type Step;
    fn step(&mut self) -> Option<Self::Step>;
    fn is_complete(&self) -> bool;
}

pub trait ConfigurableGenerator: Generator {
    fn with_seed(self, seed: Seed) -> Self;
    fn with_bounds(self, bounds: Bounds) -> Self;
}

// Generator registry for plugin system
pub struct GeneratorRegistry {
    generators: HashMap<String, Box<dyn GeneratorFactory>>,
}

pub trait GeneratorFactory: Send + Sync {
    fn create(&self) -> Box<dyn Generator>;
    fn name(&self) -> &str;
    fn description(&self) -> &str;
}
```

**Dependencies:** poipg-core, poipg-world, poipg-geometry

---

### 6. poipg-urban

**Purpose:** Urban generation (roads, plots, buildings).

**Exports:**
```rust
pub struct RoadmapGenerator {
    config: RoadmapConfig,
    seed: Seed,
}

pub struct BuildingGenerator {
    config: BuildingConfig,
    seed: Seed,
}

pub struct RoadNetwork {
    pub nodes: Vec<RoadNode>,
    pub edges: Vec<RoadEdge>,
}

pub struct Building {
    pub footprint: Polygon,
    pub floors: Vec<Floor>,
    pub zoning: ZoningType,
}

impl Generator for RoadmapGenerator {
    type Config = RoadmapConfig;
    type Output = RoadNetwork;
    // ...
}

impl Generator for BuildingGenerator {
    type Config = BuildingConfig;
    type Output = Building;
    // ...
}
```

**Dependencies:** poipg-core, poipg-math, poipg-world, poipg-geometry, poipg-generators

---

### 7. poipg-interior

**Purpose:** Interior generation (floors, suites, rooms).

**Exports:**
```rust
pub struct FloorGenerator {
    config: FloorConfig,
}

pub struct SuiteGenerator {
    config: SuiteConfig,
}

pub struct RoomGenerator {
    config: RoomConfig,
}

pub struct Floor {
    pub layout: FloorLayout,
    pub suites: Vec<Suite>,
}

pub struct Suite {
    pub boundary: Polygon,
    pub rooms: Vec<Room>,
}

pub struct Room {
    pub boundary: Polygon,
    pub objects: Vec<PlacedObject>,
    pub lights: Vec<Light>,
}
```

**Dependencies:** poipg-core, poipg-math, poipg-geometry, poipg-generators, poipg-themes

---

### 8. poipg-dungeon

**Purpose:** Dungeon generation algorithms.

**Exports:**
```rust
pub struct DungeonGenerator {
    config: DungeonConfig,
    algorithm: DungeonAlgorithm,
}

pub enum DungeonAlgorithm {
    BSP,
    CellularAutomata,
    GraphBased,
}

pub struct Dungeon {
    pub layout: DungeonLayout,
    pub rooms: Vec<DungeonRoom>,
    pub corridors: Vec<Corridor>,
}

impl Generator for DungeonGenerator {
    type Config = DungeonConfig;
    type Output = Dungeon;
    // ...
}
```

**Dependencies:** poipg-core, poipg-math, poipg-world, poipg-geometry, poipg-generators

---

### 9. poipg-themes

**Purpose:** Theme system for visual styling.

**Exports:**
```rust
pub struct Theme {
    pub name: String,
    pub materials: MaterialSet,
    pub objects: ObjectSet,
    pub colors: ColorPalette,
}

pub struct ThemeRegistry {
    themes: HashMap<String, Theme>,
}

impl ThemeRegistry {
    pub fn register(&mut self, theme: Theme);
    pub fn get(&self, name: &str) -> Option<&Theme>;
    pub fn list(&self) -> Vec<&str>;
}

// Built-in themes
pub mod themes {
    pub fn modern() -> Theme;
    pub fn traditional() -> Theme;
    pub fn industrial() -> Theme;
    // ...
}
```

**Dependencies:** poipg-core, serde

---

### 10. poipg-export

**Purpose:** Export generated content to various formats.

**Exports:**
```rust
pub trait Exporter {
    fn export(&self, scene: &Scene, config: &ExportConfig) -> Result<Vec<u8>>;
    fn format_name(&self) -> &str;
    fn file_extension(&self) -> &str;
}

pub struct ObjExporter;
pub struct FbxExporter;
pub struct GltfExporter;

pub struct ExportConfig {
    pub format: ExportFormat,
    pub coordinate_system: CoordinateSystem,
    pub scale: f32,
    pub include_materials: bool,
}

pub enum ExportFormat {
    OBJ,
    FBX,
    GLTF,
    GLB,
}
```

**Dependencies:** poipg-core, poipg-geometry

---

### 11. poipg-visualizer

**Purpose:** Bevy-based 3D visualization.

**Exports:**
```rust
pub struct VisualizerPlugin;

impl Plugin for VisualizerPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(Startup, setup_visualizer)
           .add_systems(Update, (
               camera_controller,
               render_world,
               debug_overlay,
           ));
    }
}

pub struct VisualizerConfig {
    pub camera_speed: f32,
    pub render_distance: f32,
    pub debug_mode: DebugMode,
}

pub enum DebugMode {
    None,
    Wireframe,
    Normals,
    BoundingBoxes,
}

// Components
#[derive(Component)]
pub struct GeneratedWorld {
    pub scene: Scene,
}

#[derive(Component)]
pub struct DebugVisualization {
    pub mode: DebugMode,
}
```

**Dependencies:** poipg-core, poipg-geometry, bevy

---

### 12. poipg-plugin-api

**Purpose:** Plugin system and API for extensibility.

**Exports:**
```rust
pub trait Plugin: Send + Sync {
    fn name(&self) -> &str;
    fn version(&self) -> &str;
    fn initialize(&mut self, context: &PluginContext) -> Result<()>;
    fn shutdown(&mut self);
}

pub trait GeneratorPlugin: Plugin {
    fn create_generator(&self) -> Box<dyn Generator>;
}

pub trait ExporterPlugin: Plugin {
    fn create_exporter(&self) -> Box<dyn Exporter>;
}

pub trait ThemePlugin: Plugin {
    fn themes(&self) -> Vec<Theme>;
}

pub struct PluginContext {
    pub api_version: String,
    pub resource_manager: Arc<ResourceManager>,
    pub event_bus: Arc<EventBus>,
}

pub struct PluginManager {
    plugins: Vec<Box<dyn Plugin>>,
}

impl PluginManager {
    pub fn load_plugin(&mut self, path: &Path) -> Result<()>;
    pub fn unload_plugin(&mut self, name: &str) -> Result<()>;
    pub fn list_plugins(&self) -> Vec<&str>;
}

// Plugin loading
#[no_mangle]
pub extern "C" fn create_plugin() -> *mut dyn Plugin {
    // Plugin implementation
}
```

**Dependencies:** poipg-core, poipg-generators, libloading

---

### 13. poipg-cli

**Purpose:** Command-line interface.

**Exports:**
```rust
// Binary crate, no library exports
// Provides CLI commands:
// - generate: Generate content
// - visualize: Launch visualizer
// - export: Export to file
// - plugin: Manage plugins
```

**Dependencies:** All other crates, clap

---

## Plugin API Design

### Plugin Types

#### 1. Generator Plugin

```rust
// In plugin crate
use poipg_plugin_api::*;

pub struct MyGeneratorPlugin;

impl Plugin for MyGeneratorPlugin {
    fn name(&self) -> &str { "my-generator" }
    fn version(&self) -> &str { "1.0.0" }
    
    fn initialize(&mut self, context: &PluginContext) -> Result<()> {
        // Setup
        Ok(())
    }
    
    fn shutdown(&mut self) {
        // Cleanup
    }
}

impl GeneratorPlugin for MyGeneratorPlugin {
    fn create_generator(&self) -> Box<dyn Generator> {
        Box::new(MyGenerator::default())
    }
}

#[no_mangle]
pub extern "C" fn create_plugin() -> *mut dyn Plugin {
    Box::into_raw(Box::new(MyGeneratorPlugin))
}
```

#### 2. Exporter Plugin

```rust
pub struct MyExporterPlugin;

impl Plugin for MyExporterPlugin {
    fn name(&self) -> &str { "my-exporter" }
    fn version(&self) -> &str { "1.0.0" }
    
    fn initialize(&mut self, context: &PluginContext) -> Result<()> {
        Ok(())
    }
    
    fn shutdown(&mut self) {}
}

impl ExporterPlugin for MyExporterPlugin {
    fn create_exporter(&self) -> Box<dyn Exporter> {
        Box::new(MyExporter)
    }
}
```

#### 3. Theme Plugin

```rust
pub struct MyThemePlugin {
    themes: Vec<Theme>,
}

impl Plugin for MyThemePlugin {
    fn name(&self) -> &str { "my-themes" }
    fn version(&self) -> &str { "1.0.0" }
    
    fn initialize(&mut self, context: &PluginContext) -> Result<()> {
        // Load theme assets
        Ok(())
    }
    
    fn shutdown(&mut self) {}
}

impl ThemePlugin for MyThemePlugin {
    fn themes(&self) -> Vec<Theme> {
        self.themes.clone()
    }
}
```

---

## Dependency Graph

```
poipg-cli
    ├── poipg-visualizer
    │   ├── poipg-geometry
    │   └── bevy
    ├── poipg-export
    │   └── poipg-geometry
    ├── poipg-urban
    │   ├── poipg-generators
    │   └── poipg-geometry
    ├── poipg-interior
    │   ├── poipg-generators
    │   ├── poipg-geometry
    │   └── poipg-themes
    ├── poipg-dungeon
    │   ├── poipg-generators
    │   └── poipg-geometry
    └── poipg-plugin-api
        └── poipg-generators

poipg-generators
    ├── poipg-geometry
    └── poipg-world

poipg-geometry
    ├── poipg-world
    └── poipg-math

poipg-world
    ├── poipg-math
    └── poipg-core

poipg-math
    ├── poipg-core
    └── glam

poipg-core
    └── (minimal external deps)
```

---

## Benefits of This Architecture

### 1. Modularity
- Each crate has a single, well-defined responsibility
- Easy to understand and maintain
- Can be used independently

### 2. Extensibility
- Plugin system allows third-party extensions
- New generators can be added without modifying core
- Themes and exporters are pluggable

### 3. Performance
- Minimal dependencies reduce compile times
- Can optimize individual crates
- Optional features via Cargo features

### 4. Reusability
- Core crates can be used in other projects
- Math and geometry utilities are general-purpose
- Generator traits enable custom implementations

### 5. Testing
- Each crate can be tested independently
- Integration tests at workspace level
- Plugin system testable in isolation

---

## Cargo Features

### poipg-core
```toml
[features]
default = []
serde = ["dep:serde"]
```

### poipg-visualizer
```toml
[features]
default = ["bevy/default"]
debug = ["bevy_inspector_egui"]
physics = ["bevy_rapier3d"]
```

### poipg-export
```toml
[features]
default = ["obj"]
obj = []
fbx = ["fbx-sdk"]
gltf = ["gltf-json"]
all = ["obj", "fbx", "gltf"]
```

---

## Version Compatibility

### API Versioning
- Semantic versioning (SemVer)
- Major version changes for breaking API changes
- Minor version for new features
- Patch version for bug fixes

### Plugin Compatibility
```rust
pub const API_VERSION: &str = "1.0.0";

impl PluginManager {
    fn check_compatibility(&self, plugin: &dyn Plugin) -> Result<()> {
        let plugin_api = plugin.api_version();
        if !is_compatible(API_VERSION, plugin_api) {
            return Err(Error::IncompatiblePlugin);
        }
        Ok(())
    }
}
```

---

## Future Considerations

### 1. WASM Support
- Core crates should be WASM-compatible
- Visualizer can run in browser via Bevy's WASM support
- Plugin system may need WASM-specific implementation

### 2. Async Generation
- Consider async traits for long-running generation
- Stream results for large worlds
- Progress reporting

### 3. Networking
- Multiplayer world generation
- Shared seeds and synchronization
- Network-based plugin loading

---

**Document Version:** 1.0  
**Maintained By:** Development Team  
**Review Frequency:** Per phase completion