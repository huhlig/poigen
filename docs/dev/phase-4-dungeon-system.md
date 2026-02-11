# Phase 4: Dungeon System

**Duration:** 3 months (Months 10-12)  
**Status:** Not Started  
**Progress:** 0%  
**Dependencies:** Phase 1 (Foundation) must be complete; Can run parallel with Phase 3

---

## Overview

Phase 4 implements procedural dungeon generation for creating explorable underground environments, caves, crypts, 
and other dungeon-style locations. This system provides an alternative to urban generation for games requiring 
dungeon crawling experiences.

---

## Objectives

1. Implement multiple dungeon layout generation algorithms
2. Develop dungeon room generator with varied room types
3. Create a corridor generation system
4. Add dungeon-specific object and encounter placement
5. Implement theme-based dungeon styling 

---

## Success Criteria

- [ ] Generate a complete dungeon (20–30 rooms) in < 3 seconds
- [ ] All rooms are connected and accessible
- [ ] Dungeon feels explorable and interesting
- [ ] Room types are distributed appropriately
- [ ] Themes are consistently applied
- [ ] No invalid geometry or unreachable areas

---

## Deliverables

### 1. Dungeon Generator

**Description:** Generate overall dungeon layout with room positions and connections.

#### Algorithm Options

**BSP (Binary Space Partitioning):**
- Best for: Structured dungeons, fortresses
- Characteristics: Rectangular rooms, organized layout
- Complexity: Medium

**Cellular Automata:**
- Best for: Organic caves, natural formations
- Characteristics: Irregular shapes, natural feel
- Complexity: Low-Medium

**Graph-Based:**
- Best for: Connected room networks, complex layouts
- Characteristics: Flexible connections, controlled flow
- Complexity: High

**Implementation Tasks:**
- [ ] Implement BSP dungeon generation
- [ ] Create cellular automata cave generation
- [ ] Develop a graph-based room network
- [ ] Add hybrid algorithm support
- [ ] Implement dungeon validation
- [ ] Create entrance/exit placement
- [ ] Write tests for each algorithm

**Parameters:**
- `dungeon_size`: Small/Medium/Large (affects room count)
- `complexity`: Linear/Branching/Maze-like
- `algorithm`: BSP/Cellular/Graph/Hybrid
- `theme`: Cave/Crypt/Fortress/Sewer/Temple
- `room_count_target`: 10-50 rooms
- `connectivity`: 1.0-2.0 (avg connections per room)

**Acceptance Criteria:**
- All rooms are reachable from the entrance
- Room count within target range
- Complexity matches parameter
- No overlapping rooms
- Valid entrance and exit points

---

#### Step 1: Dungeon Layout Generation

**Technical Requirements:**
- Generate room positions based on an algorithm
- Create a connection graph between rooms
- Ensure single connected component
- Support for multiple dungeon themes

**Implementation Tasks:**
- [ ] Implement room position generation
- [ ] Create a connection graph builder
- [ ] Add connectivity validation
- [ ] Implement critical path identification
- [ ] Add optional loop creation
- [ ] Write layout validation tests

**BSP Algorithm Steps:**
1. Start with the full dungeon area
2. Recursively split into smaller areas
3. Place room in each leaf area
4. Connect adjacent rooms with corridors

**Cellular Automata Steps:**
1. Initialize grid with random walls/floors
2. Apply cellular automata rules (4-5-rule)
3. Identify connected floor regions
4. Connect regions with corridors
5. Smooth edges

**Graph-Based Steps:**
1. Place entrance room
2. Generate rooms along the critical path
3. Add branch rooms
4. Create connections based on proximity
5. Add loops for complexity

**Acceptance Criteria:**
- Layout matches the selected algorithm
- All rooms connected
- A critical path exists from entrance to exit
- Optional loops present if requested
- Layout feels appropriate for the theme

---

#### Step 2: Room Generation

**Technical Requirements:**
- Generate room geometry at each position
- Vary room sizes for visual interest
- Ensure corridor connection points
- Support different room shapes

**Implementation Tasks:**
- [ ] Implement rectangular room generation
- [ ] Add circular room support
- [ ] Create irregular room shapes
- [ ] Add room size variation
- [ ] Implement connection point placement
- [ ] Create room shape validation
- [ ] Write tests for room geometry

**Room Shapes:**
- Rectangular: Standard rooms
- Circular: Round chambers
- L-shaped: Corner rooms
- Irregular: Natural caves, organic shapes
- Cross-shaped: Intersection rooms

**Parameters:**
- `room_size_min`: minimum dimensions
- `room_size_max`: maximum dimensions
- `room_shape_distribution`: percentages for each shape
- `size_variation`: 0.0-1.0
- `irregular_complexity`: for organic shapes

**Acceptance Criteria:**
- Room sizes within specified range
- Shapes appropriate for theme
- Connection points properly placed
- No self-intersecting geometry
- Visual variety across dungeon

---

#### Step 3: Corridor Generation

**Technical Requirements:**
- Connect rooms with corridors
- Support straight and winding paths
- Avoid room overlaps
- Handle elevation changes

**Implementation Tasks:**
- [ ] Implement straight corridor generation
- [ ] Add winding corridor support
- [ ] Create corridor intersection handling
- [ ] Add elevation change support (stairs/ramps)
- [ ] Implement corridor width variation
- [ ] Create corridor validation
- [ ] Write tests for corridor connectivity

**Corridor Styles:**
- Straight: Direct paths
- L-shaped: Single turn
- Winding: Multiple turns, organic
- Stairs: Elevation changes
- Wide: 2-3 tiles
- Narrow: 1 tile

**Parameters:**
- `corridor_width`: 1-3 tiles
- `corridor_style`: Straight/Winding/Mixed
- `winding_factor`: 0.0-1.0
- `allow_intersections`: boolean
- `elevation_change_probability`: 0.0-1.0

**Acceptance Criteria:**
- All connections functional
- Corridors don't overlap rooms
- Width consistent or intentionally varied
- Elevation changes smooth
- Style matches dungeon theme

---

### 2. Dungeon Room Generator

**Description:** Create detailed, purpose-driven dungeon rooms with appropriate content.

#### Step 1: Room Type Assignment

**Technical Requirements:**
- Assign types based on dungeon progression
- Ensure balanced distribution
- Place special rooms appropriately
- Support theme-specific room types

**Implementation Tasks:**
- [ ] Define room type system
- [ ] Implement progression-based assignment
- [ ] Create distribution balancing
- [ ] Add special room placement logic
- [ ] Implement theme-specific types
- [ ] Write tests for distribution

**Room Types:**

**Core Types:**
- **Entrance:** Starting area (1 per dungeon)
- **Combat:** Enemy encounters (40-50%)
- **Treasure:** Loot and rewards (10-15%)
- **Puzzle:** Challenges and obstacles (5-10%)
- **Boss:** Major encounters (1-3 per dungeon)
- **Rest:** Safe areas (5-10%)
- **Trap:** Hazardous areas (10-15%)
- **Empty:** Atmospheric filler (10-20%)

**Theme-Specific:**
- Cave: Crystal chamber, underground lake
- Crypt: Tomb, ossuary, altar room
- Fortress: Armory, barracks, throne room
- Sewer: Pump room, overflow chamber
- Temple: Sanctuary, library, ritual chamber

**Parameters:**
- `room_type_distribution`: percentages
- `boss_room_count`: 1-3
- `safe_room_spacing`: minimum rooms between rest areas
- `treasure_room_placement`: Random/Critical path/Dead ends
- `trap_density`: 0.0-1.0

**Acceptance Criteria:**
- Distribution matches targets (±10%)
- Boss rooms at appropriate locations
- Safe rooms distributed throughout
- Entrance and exit properly placed
- Theme-specific rooms present

---

#### Step 2: Room Layout

**Technical Requirements:**
- Place structural elements (pillars, walls)
- Create interesting geometry
- Ensure navigability
- Support cover and tactical positioning

**Implementation Tasks:**
- [ ] Implement pillar placement
- [ ] Add internal wall generation
- [ ] Create platform/elevation variation
- [ ] Add cover object placement
- [ ] Implement navigability validation
- [ ] Write tests for layout validity

**Layout Elements:**
- Pillars: Support columns, cover
- Internal walls: Partial dividers
- Platforms: Elevated areas
- Pits: Lower areas, hazards
- Alcoves: Small recesses
- Choke points: Narrow passages

**Parameters:**
- `pillar_density`: 0.0-1.0
- `cover_percentage`: 10-40%
- `elevation_variation`: boolean
- `open_space_percentage`: 40-80%
- `tactical_complexity`: Low/Medium/High

**Acceptance Criteria:**
- Room navigable from all entrances
- Cover provides tactical options
- Elevation changes accessible
- Open space for combat
- Visual interest without clutter

---

#### Step 3: Room Theme Application

**Technical Requirements:**
- Apply theme-consistent materials
- Add decorative elements
- Create appropriate atmosphere
- Support multiple theme variations

**Implementation Tasks:**
- [ ] Define theme material sets
- [ ] Implement material application
- [ ] Create decorative element placement
- [ ] Add theme variation system
- [ ] Implement atmospheric effects
- [ ] Write tests for theme consistency

**Themes:**

**Cave:**
- Materials: Stone, crystal, water
- Elements: Stalactites, stalagmites, pools
- Atmosphere: Dark, damp, natural

**Crypt:**
- Materials: Stone, bone, metal
- Elements: Coffins, urns, statues
- Atmosphere: Dark, eerie, ancient

**Fortress:**
- Materials: Stone, wood, metal
- Elements: Banners, weapons, furniture
- Atmosphere: Military, organized

**Sewer:**
- Materials: Brick, metal, water
- Elements: Pipes, grates, waste
- Atmosphere: Dark, wet, industrial

**Temple:**
- Materials: Stone, gold, fabric
- Elements: Altars, statues, braziers
- Atmosphere: Sacred, ornate

**Parameters:**
- `theme`: Cave/Crypt/Fortress/Sewer/Temple
- `theme_intensity`: 0.0-1.0 (subtle to heavy)
- `decorative_density`: 0.0-1.0
- `material_variation`: 0.0-1.0
- `atmospheric_effects`: boolean

**Acceptance Criteria:**
- Materials match theme
- Decorative elements appropriate
- Atmosphere consistent
- Visual variety within theme
- No theme conflicts

---

#### Step 4: Room Lighting

**Technical Requirements:**
- Place light sources based on room type
- Create mood-appropriate lighting
- Highlight important areas
- Support dynamic lighting

**Implementation Tasks:**
- [ ] Implement light source placement
- [ ] Create lighting intensity calculation
- [ ] Add colored lighting support
- [ ] Implement shadow areas
- [ ] Add flickering/dynamic lights
- [ ] Write tests for lighting coverage

**Light Types:**
- Torches: Warm, flickering
- Braziers: Large, steady
- Magical lights: Colored, ethereal
- Ambient darkness: Low-light areas
- Spotlights: Dramatic highlights

**Parameters:**
- `lighting_level`: Dark/Dim/Normal/Bright
- `light_source_density`: lights per area
- `colored_lighting`: boolean
- `dynamic_lights`: boolean
- `shadow_intensity`: 0.0-1.0

**Acceptance Criteria:**
- Lighting matches room type
- Important areas highlighted
- Mood appropriate for theme
- No completely dark areas (unless intentional)
- Performance acceptable

---

#### Step 5: Object Population

**Technical Requirements:**
- Place type-appropriate objects
- Ensure gameplay functionality
- Add atmospheric details
- Support interactive elements

**Implementation Tasks:**
- [ ] Define dungeon object database
- [ ] Implement object placement by room type
- [ ] Create interactive object system
- [ ] Add loot container placement
- [ ] Implement enemy spawn points
- [ ] Create trap placement
- [ ] Write tests for object validity

**Objects by Room Type:**

**Combat Rooms:**
- Cover objects (crates, pillars)
- Enemy spawn points
- Destructible objects
- Tactical elements

**Treasure Rooms:**
- Chests (locked/unlocked)
- Pedestals
- Display cases
- Loot piles

**Puzzle Rooms:**
- Levers and switches
- Pressure plates
- Movable objects
- Puzzle mechanisms

**Boss Rooms:**
- Boss spawn point
- Arena features
- Phase transition triggers
- Special objects

**Trap Rooms:**
- Trap mechanisms
- Trigger plates
- Warning signs
- Disarm points

**Rest Rooms:**
- Benches/chairs
- Healing fountains
- Save points
- Campfire

**Parameters:**
- `object_density`: 0.0-1.0
- `interactive_object_ratio`: 0.0-1.0
- `loot_quality`: Common/Uncommon/Rare
- `enemy_difficulty`: Easy/Medium/Hard
- `trap_lethality`: 0.0-1.0

**Acceptance Criteria:**
- Objects appropriate for room type
- Gameplay elements functional
- Loot balanced for progression
- Traps detectable but challenging
- Atmospheric objects enhance mood

---

## Technical Specifications

### Data Structures

```rust
struct Dungeon {
    layout: DungeonLayout,
    rooms: Vec<DungeonRoom>,
    corridors: Vec<Corridor>,
    theme: DungeonTheme,
    entrance: RoomId,
    exits: Vec<RoomId>,
}

struct DungeonLayout {
    algorithm: LayoutAlgorithm,
    room_graph: Graph<RoomId>,
    critical_path: Vec<RoomId>,
    bounds: Rect,
}

struct DungeonRoom {
    id: RoomId,
    position: Vec2,
    shape: RoomShape,
    room_type: DungeonRoomType,
    connections: Vec<RoomId>,
    layout: RoomLayout,
    objects: Vec<DungeonObject>,
    lights: Vec<Light>,
}

struct Corridor {
    start: RoomId,
    end: RoomId,
    path: Vec<Vec2>,
    width: f32,
    style: CorridorStyle,
}

enum DungeonRoomType {
    Entrance,
    Combat,
    Treasure,
    Puzzle,
    Boss,
    Rest,
    Trap,
    Empty,
    Special(String), // Theme-specific
}

enum DungeonTheme {
    Cave,
    Crypt,
    Fortress,
    Sewer,
    Temple,
}

enum LayoutAlgorithm {
    BSP,
    CellularAutomata,
    GraphBased,
    Hybrid,
}
```

### Generation Pipeline

```
1. Initialize dungeon parameters
2. Generate layout
   ├─ Create room positions
   ├─ Build connection graph
   └─ Validate connectivity
3. Generate rooms
   ├─ For each room:
   │  ├─ Assign room type
   │  ├─ Generate geometry
   │  ├─ Create layout
   │  ├─ Apply theme
   │  ├─ Add lighting
   │  └─ Populate objects
   └─ Visualize each room
4. Generate corridors
   ├─ Connect all rooms
   └─ Add elevation changes
5. Validate dungeon
   ├─ Check accessibility
   ├─ Verify progression
   └─ Balance difficulty
6. Complete generation
```

---

## Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Dungeon Generation | < 3 seconds | 20-30 room dungeon |
| Layout Generation | < 500ms | Room positions and connections |
| Room Generation | < 100ms | Per room with objects |
| Corridor Generation | < 50ms | Per corridor |
| Object Placement | < 5ms | Per object |

---

## Dependencies

### Phase 1 Requirements
- World structure
- Geometry system
- Visualizer

### External Libraries
- **Pathfinding:** A* for corridor generation
- **Graph:** For room connectivity

---

## Milestones

### Milestone 4.1: Layout Generators (Week 1-4)
- [ ] BSP algorithm complete
- [ ] Cellular automata complete
- [ ] Graph-based algorithm complete
- [ ] Layout validation working

### Milestone 4.2: Room Generator (Week 5-8)
- [ ] Room type system complete
- [ ] Room layout generation working
- [ ] Theme application functional
- [ ] Lighting system integrated

### Milestone 4.3: Object Population (Week 9-11)
- [ ] Object database complete
- [ ] Placement algorithms working
- [ ] Interactive objects functional
- [ ] All room types supported

### Milestone 4.4: Polish & Testing (Week 12)
- [ ] Performance targets met
- [ ] All tests passing
- [ ] Documentation complete
- [ ] Visual quality verified

---

## Testing Strategy

### Unit Tests
- Layout connectivity
- Room type distribution
- Corridor pathfinding
- Object placement validity

### Integration Tests
- Complete dungeon generation
- Theme consistency
- Progression balance

### Performance Tests
- Generation speed benchmarks
- Memory usage profiling
- Rendering performance

### Gameplay Tests
- Dungeon explorable
- Difficulty appropriate
- Loot balanced
- Puzzles solvable

---

## Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Unreachable rooms | High | Medium | Strict connectivity validation |
| Unbalanced difficulty | Medium | High | Progression testing, balancing |
| Performance issues | Medium | Low | Optimize algorithms, profiling |
| Repetitive dungeons | Medium | Medium | Increase variation, multiple algorithms |
| Theme inconsistency | Low | Low | Strict theme validation |

---

## Documentation Requirements

- [ ] API documentation for generators
- [ ] Algorithm explanations
- [ ] Theme guide
- [ ] Object database documentation
- [ ] Balancing guide

---

## Review & Approval

### Technical Review
- [ ] Algorithm design approved
- [ ] Performance targets validated
- [ ] Gameplay balance reviewed

### Code Review
- [ ] All code peer-reviewed
- [ ] Test coverage >80%
- [ ] Documentation complete

### Sign-off
| Role | Name | Date | Approved |
|------|------|------|----------|
| Technical Lead | | | ☐ |
| Senior Developer | | | ☐ |
| Game Designer | | | ☐ |

---

## Next Phase

Upon completion of Phase 4, you can proceed to either:
- [Phase 4.5: Space Structures](./phase-4.5-space-structures.md) for spaceship and space station generation (can run parallel with Phase 5)
- [Phase 5: Polish & Integration](./phase-5-polish-integration.md) for optimization, documentation, and export functionality

---

**Phase Owner:** TBD  
**Last Updated:** February 11, 2026  
**Version:** 1.0