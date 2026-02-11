# Phase 2: Core Generators

**Duration:** 3 months (Months 4-6)  
**Status:** Not Started  
**Progress:** 0%  
**Dependencies:** Phase 1 (Foundation) must be complete

---

## Overview

Phase 2 implements the core procedural generation algorithms for creating urban environments. This phase focuses on roadmap generation, building placement, and basic facade generation - the essential components for creating explorable city environments.

---

## Objectives

1. Implement complete roadmap generation system (main roads, side roads, plots, zoning)
2. Develop building footprint and height generation algorithms
3. Create basic facade generation for visual appeal
4. Add step-by-step visualization for all generation processes
5. Ensure deterministic generation with seed-based randomization

---

## Success Criteria

- [ ] Generate complete city block (10x10 plots) in < 5 seconds
- [ ] All generation steps are visualizable and debuggable
- [ ] Same seed produces identical results across runs
- [ ] Generated cities feel realistic and explorable
- [ ] Zoning distribution matches target percentages (±5%)
- [ ] All buildings have valid geometry and proper setbacks

---

## Deliverables

### 1. Roadmap Generator

**Description:** Generate realistic road networks that form the foundation of urban environments.

#### Step 1: Main Roads Generation

**Technical Requirements:**
- Radial roads from city center
- Ring roads at configurable intervals
- Organic variation using noise functions
- Proper road width handling

**Implementation Tasks:**
- [ ] Define `RoadNetwork` data structure
- [ ] Implement city center point selection
- [ ] Create radial road generation algorithm
- [ ] Add ring road generation
- [ ] Apply Perlin/Simplex noise for organic feel
- [ ] Implement road intersection handling
- [ ] Add road width variation support
- [ ] Write unit tests for road generation

**Parameters:**
- `city_center`: (x, y) coordinates
- `num_main_roads`: 4-8 (default: 6)
- `main_road_width`: 2-4 tiles (default: 3)
- `city_radius`: tiles from center
- `ring_road_spacing`: tiles between rings
- `noise_strength`: 0.0-1.0 for organic variation

**Acceptance Criteria:**
- Main roads connect city center to boundaries
- Ring roads properly intersect radial roads
- No overlapping road segments
- Road widths consistent throughout

---

#### Step 2: Side Roads Generation

**Technical Requirements:**
- Fill areas between main roads
- Support grid and organic layouts
- Ensure connectivity to main roads
- Configurable density

**Implementation Tasks:**
- [ ] Implement grid-based side road generation
- [ ] Add L-system based organic layout option
- [ ] Create tensor field approach for natural roads
- [ ] Ensure all side roads connect to main roads
- [ ] Add side road density controls
- [ ] Implement road smoothing algorithms
- [ ] Write tests for various layout styles

**Parameters:**
- `side_road_density`: Low/Medium/High
- `side_road_width`: 1-2 tiles (default: 1)
- `layout_style`: Grid/Organic/Mixed
- `grid_spacing`: tiles between parallel roads
- `organic_branching_angle`: degrees

**Acceptance Criteria:**
- Side roads fill spaces between main roads
- All side roads accessible from main roads
- Density parameter affects road count appropriately
- No dead-end roads (unless intentional)

---

#### Step 3: Plot Division

**Technical Requirements:**
- Identify enclosed areas between roads
- Subdivide large areas recursively
- Ensure all plots have road access
- Respect minimum/maximum plot sizes

**Implementation Tasks:**
- [ ] Implement polygon detection from road network
- [ ] Create recursive subdivision algorithm
- [ ] Add plot size validation
- [ ] Ensure road frontage for all plots
- [ ] Handle irregular plot shapes
- [ ] Implement plot merging for large buildings
- [ ] Write tests for various plot configurations

**Parameters:**
- `min_plot_size`: minimum area in tiles²
- `max_plot_size`: maximum area in tiles²
- `preferred_aspect_ratio`: width/height ratio
- `subdivision_method`: Binary/Quad/Adaptive

**Acceptance Criteria:**
- All plots within size constraints
- Every plot has road access
- No overlapping plots
- Efficient space utilization (>85% of available area)

---

#### Step 4: Zoning Assignment

**Technical Requirements:**
- Assign zoning based on location and size
- Balance distribution to meet targets
- Apply zoning rules (e.g., industrial away from residential)
- Support mixed-use zoning

**Implementation Tasks:**
- [ ] Define `ZoningType` enum with all types
- [ ] Implement distance-based zoning algorithm
- [ ] Create zoning distribution balancer
- [ ] Add zoning rule engine
- [ ] Implement mixed-use zoning logic
- [ ] Add zoning visualization colors
- [ ] Write tests for distribution accuracy

**Zoning Types:**
- Residential: 40-50%
- Commercial: 20-30%
- Industrial: 10-15%
- Park: 5-10%
- Parking: 5-10%
- Mixed: 5-10%

**Parameters:**
- `zoning_distribution`: percentage targets
- `commercial_center_bias`: 0.0-1.0
- `industrial_edge_bias`: 0.0-1.0
- `park_spacing`: minimum tiles between parks
- `mixed_use_probability`: 0.0-1.0

**Acceptance Criteria:**
- Zoning distribution within ±5% of targets
- Commercial concentrated near city center
- Industrial on city edges
- Parks distributed throughout
- No zoning conflicts (e.g., industrial next to residential)

---

### 2. Office/Residential Building Generator

**Description:** Generate realistic buildings appropriate for their plot zoning and size.

#### Step 1: Building Footprint

**Technical Requirements:**
- Calculate buildable area within plot
- Apply setback requirements
- Generate rectangular or L-shaped footprints
- Maximize space utilization

**Implementation Tasks:**
- [ ] Implement setback calculation
- [ ] Create rectangular footprint generator
- [ ] Add L-shaped footprint option
- [ ] Implement footprint optimization
- [ ] Add corner lot handling
- [ ] Create footprint validation
- [ ] Write tests for various plot shapes

**Parameters:**
- `setback_distance`: 1-3 tiles from plot edges
- `footprint_coverage`: 60-90% of buildable area
- `allow_l_shape`: boolean
- `corner_lot_special`: boolean

**Acceptance Criteria:**
- Footprints respect setbacks
- Coverage within specified range
- No footprint extends beyond plot
- L-shapes only on appropriate plots

---

#### Step 2: Building Height

**Technical Requirements:**
- Determine floor count based on zoning
- Apply height variation for visual interest
- Consider proximity to city center
- Respect zoning height limits

**Implementation Tasks:**
- [ ] Implement zoning-based height calculation
- [ ] Add distance-to-center height modifier
- [ ] Create height variation algorithm
- [ ] Implement floor height configuration
- [ ] Add height limit enforcement
- [ ] Write tests for height distribution

**Height Limits by Zoning:**
- Residential: 2-8 floors
- Commercial: 3-20 floors
- Industrial: 1-3 floors
- Mixed: 3-12 floors

**Parameters:**
- `floor_height`: 3-4 units (default: 3.5)
- `height_variation`: 0.0-1.0
- `center_height_multiplier`: 1.0-2.0
- `min_floors`: by zoning
- `max_floors`: by zoning

**Acceptance Criteria:**
- Heights within zoning limits
- Taller buildings near city center
- Realistic height variation
- Floor heights consistent

---

#### Step 3: Building Layout

**Technical Requirements:**
- Place building core (stairs, elevators)
- Define circulation paths
- Allocate space for suites
- Ensure code compliance

**Implementation Tasks:**
- [ ] Implement core placement algorithm
- [ ] Create circulation path generation
- [ ] Add suite space allocation
- [ ] Implement accessibility requirements
- [ ] Add emergency exit placement
- [ ] Write tests for layout validity

**Parameters:**
- `core_placement`: Center/Side/Corner
- `core_size_ratio`: 0.05-0.15 of floor area
- `circulation_width`: 1.5-2.0 tiles
- `suite_access_type`: Corridor/Direct

**Acceptance Criteria:**
- Core accessible from all floors
- All suites have circulation access
- Circulation paths efficient
- Layout meets building codes

---

#### Step 4: Building Facade

**Technical Requirements:**
- Generate window placement grid
- Add entrance features
- Apply architectural style
- Support different materials

**Implementation Tasks:**
- [ ] Implement window grid generation
- [ ] Create entrance feature placement
- [ ] Add architectural style system
- [ ] Implement material assignment
- [ ] Create facade detail generation
- [ ] Add balcony/awning options
- [ ] Write tests for facade validity

**Parameters:**
- `window_spacing`: tiles between windows
- `window_size`: width x height
- `architectural_style`: Modern/Traditional/Industrial
- `material_type`: Glass/Brick/Concrete/Mixed
- `entrance_style`: Simple/Grand/Modern

**Acceptance Criteria:**
- Windows aligned in grid
- Entrance clearly visible
- Style consistent throughout building
- Materials appropriate for zoning

---

### 3. Visualization System

**Description:** Step-by-step visualization of all generation processes.

**Implementation Tasks:**
- [ ] Create generation step recording system
- [ ] Implement playback controls (play/pause/step)
- [ ] Add color-coding for different elements
- [ ] Create animation system for growth
- [ ] Implement camera auto-follow
- [ ] Add generation statistics overlay
- [ ] Write visualization tests

**Features:**
- Color-coded roads (main vs. side)
- Plot boundary visualization
- Zoning color display
- Building construction animation
- Step-by-step progression
- Generation statistics

---

## Technical Specifications

### Data Structures

```rust
struct RoadNetwork {
    nodes: Vec<RoadNode>,
    edges: Vec<RoadEdge>,
    intersections: Vec<Intersection>,
}

struct RoadNode {
    position: Vec2,
    node_type: NodeType,
}

struct RoadEdge {
    start: NodeId,
    end: NodeId,
    width: f32,
    road_type: RoadType,
}

struct Plot {
    boundary: Polygon,
    zoning: ZoningType,
    road_access: Vec<EdgeId>,
    area: f32,
}

struct Building {
    footprint: Polygon,
    floors: u32,
    floor_height: f32,
    zoning: ZoningType,
    core_location: Vec2,
    facade: FacadeData,
}

enum ZoningType {
    Residential,
    Commercial,
    Industrial,
    Park,
    Parking,
    Mixed,
}
```

### Generation Pipeline

```
1. Initialize with seed
2. Generate main roads
   ├─ Visualize step
   └─ Validate connectivity
3. Generate side roads
   ├─ Visualize step
   └─ Validate connectivity
4. Divide into plots
   ├─ Visualize step
   └─ Validate sizes
5. Assign zoning
   ├─ Visualize step
   └─ Validate distribution
6. Generate buildings
   ├─ For each plot:
   │  ├─ Generate footprint
   │  ├─ Calculate height
   │  ├─ Create layout
   │  └─ Generate facade
   └─ Visualize each building
7. Complete generation
```

---

## Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| City Block Generation | < 5 seconds | 10x10 plots with buildings |
| Road Network Generation | < 1 second | 100 road segments |
| Plot Division | < 500ms | 100 plots |
| Building Generation | < 50ms | Per building |
| Visualization Frame Rate | 60 FPS | During generation playback |

---

## Dependencies

### Phase 1 Requirements
- World structure (for tile placement)
- Geometry system (for building meshes)
- Conversion algorithm (for rendering)
- Visualizer (for step display)

### External Libraries
- **Noise:** `noise-rs` for Perlin/Simplex noise
- **Geometry:** `geo` for polygon operations
- **Random:** `rand` with seedable RNG

---

## Milestones

### Milestone 2.1: Roadmap Generator (Week 1-4)
- [ ] Main roads generation complete
- [ ] Side roads generation complete
- [ ] Plot division working
- [ ] Zoning assignment functional

### Milestone 2.2: Building Generator (Week 5-8)
- [ ] Footprint generation complete
- [ ] Height calculation working
- [ ] Layout generation functional
- [ ] Facade generation complete

### Milestone 2.3: Visualization (Week 9-11)
- [ ] Step-by-step playback working
- [ ] All generation steps visualized
- [ ] Animation smooth and clear

### Milestone 2.4: Polish & Testing (Week 12)
- [ ] Performance targets met
- [ ] All tests passing
- [ ] Documentation complete
- [ ] Code reviewed and approved

---

## Testing Strategy

### Unit Tests
- Road network connectivity
- Plot size validation
- Zoning distribution accuracy
- Building geometry validity

### Integration Tests
- Complete city generation pipeline
- Deterministic generation verification
- Visualization playback

### Performance Tests
- Generation speed benchmarks
- Memory usage profiling
- Visualization frame rate

### Visual Tests
- Manual inspection of generated cities
- Comparison with reference images
- Zoning color verification

---

## Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Road generation too slow | High | Medium | Optimize algorithms, use spatial indexing |
| Unrealistic city layouts | Medium | Medium | Iterate on parameters, add more variation |
| Zoning distribution imbalance | Medium | High | Implement balancing algorithm |
| Building overlaps | High | Low | Strict validation, collision detection |
| Visualization performance | Medium | Medium | LOD system, culling |

---

## Documentation Requirements

- [ ] API documentation for all generators
- [ ] Parameter tuning guide
- [ ] Generation algorithm explanations
- [ ] Visualization controls guide
- [ ] Troubleshooting common issues

---

## Review & Approval

### Technical Review
- [ ] Algorithm design approved
- [ ] Performance targets validated
- [ ] API design reviewed

### Code Review
- [ ] All code peer-reviewed
- [ ] Test coverage >80%
- [ ] Documentation complete

### Sign-off
| Role | Name | Date | Approved |
|------|------|------|----------|
| Technical Lead | | | ☐ |
| Senior Developer | | | ☐ |
| QA Lead | | | ☐ |

---

## Next Phase

Upon completion of Phase 2, proceed to [Phase 3: Detailed Generation](./phase-3-detailed-generation.md), which will add interior layouts, room generation, and object placement.

---

**Phase Owner:** TBD  
**Last Updated:** February 11, 2026  
**Version:** 1.0