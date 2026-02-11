# Phase 3: Detailed Generation

**Duration:** 3 months (Months 7-9)  
**Status:** Not Started  
**Progress:** 0%  
**Dependencies:** Phase 2 (Core Generators) must be complete

---

## Overview

Phase 3 adds detailed interior generation to buildings, creating explorable spaces with realistic layouts, room divisions, and object placement. This phase transforms empty building shells into fully furnished, functional spaces.

---

## Objectives

1. Implement floor layout generation with hallways and suites
2. Develop suite generator with room divisions
3. Create room generator with object placement
4. Add comprehensive lighting system
5. Implement theme-based decoration and styling

---

## Success Criteria

- [ ] Generate complete building interior in < 2 seconds per floor
- [ ] All rooms accessible via hallways/circulation
- [ ] Object placement feels natural and functional
- [ ] Lighting creates appropriate atmosphere
- [ ] Themes consistently applied throughout buildings
- [ ] No overlapping objects or invalid placements

---

## Deliverables

### 1. Building Floor Generator

**Description:** Generate individual floor layouts within buildings with hallways and suite divisions.

#### Step 1: Floor Purpose Assignment

**Technical Requirements:**
- Assign purpose based on building type and floor number
- Support special floors (lobby, penthouse, mechanical)
- Ensure logical floor progression

**Implementation Tasks:**
- [ ] Define `FloorPurpose` enum
- [ ] Implement floor purpose assignment algorithm
- [ ] Add special floor handling (ground, top)
- [ ] Create purpose-based layout rules
- [ ] Write tests for various building types

**Floor Purposes:**
- Ground Floor: Lobby, Retail, Entrance
- Middle Floors: Offices, Apartments, Primary function
- Top Floor: Penthouse, Mechanical, Special purpose

**Parameters:**
- `building_type`: Office/Residential/Mixed
- `floor_number`: 0-based index
- `total_floors`: building height
- `special_floor_probability`: 0.0-1.0

**Acceptance Criteria:**
- Ground floors have appropriate entrances
- Top floors have special purposes when appropriate
- Purpose matches building type
- Logical progression through floors

---

#### Step 2: Floor Layout Generation

**Technical Requirements:**
- Place main hallway connecting to building core
- Add side hallways as needed
- Divide remaining space into suites
- Ensure all suites have hallway access

**Implementation Tasks:**
- [ ] Implement hallway generation from core
- [ ] Create suite division algorithm
- [ ] Add hallway branching logic
- [ ] Ensure suite accessibility
- [ ] Implement dead-end prevention
- [ ] Add emergency exit placement
- [ ] Write tests for layout validity

**Parameters:**
- `hallway_width`: 1.5-2.0 tiles
- `min_suite_size`: minimum area in tiles²
- `max_suite_size`: maximum area in tiles²
- `hallway_layout`: Linear/T-Shape/Cross/Custom
- `suite_count_target`: desired number of suites

**Acceptance Criteria:**
- All suites accessible from hallways
- Hallways connect to building core
- No wasted space (>90% utilization)
- Hallway widths meet code requirements
- Emergency exits properly placed

---

### 2. Building Suite Generator

**Description:** Generate detailed layouts for individual suites within floors.

#### Step 1: Suite Purpose Assignment

**Technical Requirements:**
- Assign purpose based on floor type and suite size
- Balance suite type distribution
- Support various suite types per floor purpose

**Implementation Tasks:**
- [ ] Define suite types for each floor purpose
- [ ] Implement size-based suite assignment
- [ ] Create distribution balancing algorithm
- [ ] Add suite type validation
- [ ] Write tests for distribution accuracy

**Suite Types by Floor:**

**Office Floor:**
- Individual Office (100-200 sq ft)
- Open Office (500-2000 sq ft)
- Conference Room (200-500 sq ft)
- Break Room (150-300 sq ft)
- Server Room (100-200 sq ft)

**Residential Floor:**
- Studio (400-600 sq ft)
- 1 Bedroom (600-900 sq ft)
- 2 Bedroom (900-1200 sq ft)
- 3 Bedroom (1200-1800 sq ft)

**Retail Floor:**
- Small Store (500-1000 sq ft)
- Large Store (1000-3000 sq ft)
- Restaurant (1000-2500 sq ft)
- Service Business (300-800 sq ft)

**Parameters:**
- `floor_purpose`: determines available suite types
- `suite_area`: available space
- `distribution_targets`: percentage for each type
- `allow_mixed_types`: boolean

**Acceptance Criteria:**
- Suite types appropriate for floor purpose
- Distribution matches targets (±10%)
- Suite sizes within valid ranges
- Balanced variety across floor

---

#### Step 2: Room Layout Generation

**Technical Requirements:**
- Place entrance from hallway
- Generate room divisions based on suite purpose
- Ensure proper circulation within suite
- Add bathrooms, closets as needed

**Implementation Tasks:**
- [ ] Implement entrance placement
- [ ] Create room division algorithm
- [ ] Add bathroom placement logic
- [ ] Implement closet/storage placement
- [ ] Create circulation path validation
- [ ] Add door placement
- [ ] Write tests for various suite types

**Room Requirements by Suite Type:**

**Office Suite:**
- Entrance/Reception
- Private offices or open workspace
- Conference room (if large enough)
- Bathroom
- Storage/Server room

**Residential Suite:**
- Entrance/Foyer
- Living room
- Kitchen
- Bedrooms (per type)
- Bathrooms (1-2)
- Closets

**Retail Suite:**
- Entrance/Display area
- Sales floor
- Storage/Back room
- Bathroom
- Office (if large enough)

**Parameters:**
- `suite_purpose`: determines room requirements
- `min_room_size`: minimum room area
- `bathroom_count`: based on suite size
- `closet_ratio`: percentage of space for storage
- `circulation_efficiency`: 0.7-0.9

**Acceptance Criteria:**
- All required rooms present
- Rooms accessible via circulation
- Bathrooms properly located
- Room sizes meet minimums
- Efficient space utilization

---

### 3. Building Room Generator

**Description:** Populate individual rooms with appropriate details and objects.

#### Step 1: Room Lighting

**Technical Requirements:**
- Place windows on exterior walls
- Add ceiling lights based on room size
- Add task lighting for specific purposes
- Calculate light intensity and coverage

**Implementation Tasks:**
- [ ] Implement window placement algorithm
- [ ] Create ceiling light distribution
- [ ] Add task lighting placement
- [ ] Calculate lighting coverage
- [ ] Implement light type selection
- [ ] Add natural light simulation
- [ ] Write tests for lighting adequacy

**Light Types:**
- Natural: Windows, skylights
- Ambient: Ceiling fixtures, recessed lights
- Task: Desk lamps, under-cabinet lights
- Accent: Wall sconces, spotlights

**Parameters:**
- `natural_light_preference`: 0.0-1.0
- `light_density`: lights per square meter
- `light_intensity`: lumens per fixture
- `task_light_rooms`: list of room types
- `ambient_light_color`: warm/neutral/cool

**Acceptance Criteria:**
- Exterior rooms have windows
- All rooms adequately lit
- Task lighting in appropriate rooms
- Light distribution even
- No dark corners in main spaces

---

#### Step 2: Room Theme

**Technical Requirements:**
- Select theme based on building type and location
- Apply consistent theme within building
- Support multiple theme styles
- Theme affects materials and colors

**Implementation Tasks:**
- [ ] Define theme system
- [ ] Implement theme selection algorithm
- [ ] Create theme consistency rules
- [ ] Add theme-material mapping
- [ ] Implement theme variation
- [ ] Write tests for theme application

**Themes:**
- Modern: Clean lines, minimal decoration
- Traditional: Classic furniture, warm colors
- Industrial: Exposed elements, metal/wood
- Minimalist: Sparse, functional
- Luxury: High-end materials, ornate details

**Parameters:**
- `building_type`: influences theme selection
- `location_prestige`: 0.0-1.0 (affects luxury level)
- `theme_consistency`: 0.0-1.0 (variation allowed)
- `color_palette`: predefined or custom
- `material_quality`: Low/Medium/High

**Acceptance Criteria:**
- Theme appropriate for building type
- Consistent throughout building
- Materials match theme
- Color palette cohesive
- Quality matches location prestige

---

#### Step 3: Object Population

**Technical Requirements:**
- Place required objects for room purpose
- Add optional objects based on room size
- Ensure proper spacing and accessibility
- Apply theme-appropriate object styles

**Implementation Tasks:**
- [ ] Define object database with categories
- [ ] Implement required object placement
- [ ] Create optional object selection
- [ ] Add collision detection for objects
- [ ] Implement accessibility validation
- [ ] Create object rotation/positioning
- [ ] Add theme-based object filtering
- [ ] Write tests for placement validity

**Object Categories:**

**Furniture:**
- Seating: Chairs, sofas, benches
- Tables: Desks, dining tables, coffee tables
- Storage: Cabinets, shelves, dressers
- Beds: Single, double, queen, king

**Fixtures:**
- Kitchen: Sink, stove, refrigerator, cabinets
- Bathroom: Toilet, sink, shower/tub
- Built-in: Closets, shelving units

**Decorations:**
- Wall: Art, mirrors, shelves
- Floor: Rugs, plants
- Tabletop: Lamps, accessories

**Equipment:**
- Office: Computers, printers, phones
- Kitchen: Appliances, utensils
- Entertainment: TV, audio systems

**Parameters:**
- `room_purpose`: determines required objects
- `room_size`: affects object count
- `theme`: filters object styles
- `density`: 0.0-1.0 (sparse to cluttered)
- `accessibility_clearance`: minimum space around objects

**Acceptance Criteria:**
- All required objects present
- Objects don't overlap
- Proper clearance for movement
- Objects accessible and functional
- Theme-appropriate styles
- Realistic placement and rotation

---

### 4. Lighting System

**Description:** Comprehensive lighting system for realistic illumination.

**Implementation Tasks:**
- [ ] Implement light source types (point, spot, directional)
- [ ] Create light intensity calculations
- [ ] Add shadow casting (optional)
- [ ] Implement light color temperature
- [ ] Create day/night lighting variations
- [ ] Add light baking for performance
- [ ] Write lighting tests

**Features:**
- Multiple light types
- Realistic falloff
- Color temperature
- Shadow support
- Performance optimization

**Parameters:**
- `global_illumination`: boolean
- `shadow_quality`: None/Low/Medium/High
- `light_bounce`: number of bounces
- `ambient_occlusion`: boolean

---

## Technical Specifications

### Data Structures

```rust
struct Floor {
    level: u32,
    purpose: FloorPurpose,
    layout: FloorLayout,
    suites: Vec<Suite>,
}

struct FloorLayout {
    hallways: Vec<Hallway>,
    core_connection: Vec2,
    emergency_exits: Vec<Vec2>,
}

struct Suite {
    boundary: Polygon,
    purpose: SuitePurpose,
    entrance: Vec2,
    rooms: Vec<Room>,
}

struct Room {
    boundary: Polygon,
    purpose: RoomPurpose,
    doors: Vec<Door>,
    windows: Vec<Window>,
    lights: Vec<Light>,
    objects: Vec<PlacedObject>,
    theme: Theme,
}

struct PlacedObject {
    object_type: ObjectType,
    position: Vec3,
    rotation: f32,
    scale: Vec3,
    theme_variant: String,
}

struct Light {
    light_type: LightType,
    position: Vec3,
    intensity: f32,
    color: Color,
    range: f32,
}

enum FloorPurpose {
    Lobby,
    Office,
    Residential,
    Retail,
    Mechanical,
    Penthouse,
}

enum RoomPurpose {
    // Office
    PrivateOffice,
    OpenOffice,
    ConferenceRoom,
    BreakRoom,
    
    // Residential
    LivingRoom,
    Bedroom,
    Kitchen,
    Bathroom,
    
    // Retail
    SalesFloor,
    Storage,
    BackOffice,
}
```

### Generation Pipeline

```
For each building:
  For each floor:
    1. Assign floor purpose
    2. Generate floor layout
       ├─ Place hallways
       └─ Divide into suites
    3. For each suite:
       ├─ Assign suite purpose
       ├─ Generate room layout
       └─ For each room:
          ├─ Place lighting
          ├─ Apply theme
          └─ Populate objects
    4. Validate accessibility
    5. Visualize floor
```

---

## Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Floor Generation | < 2 seconds | Complete floor with all rooms |
| Suite Generation | < 200ms | Per suite with rooms |
| Room Population | < 50ms | Per room with objects |
| Object Placement | < 5ms | Per object with collision check |
| Lighting Calculation | < 100ms | Per floor |

---

## Dependencies

### Phase 2 Requirements
- Building structures (footprints, heights)
- Zoning information
- Building core locations

### External Libraries
- **Collision:** For object placement validation
- **Pathfinding:** For accessibility validation

---

## Milestones

### Milestone 3.1: Floor Generator (Week 1-4)
- [ ] Floor purpose assignment complete
- [ ] Floor layout generation working
- [ ] Hallway and suite division functional

### Milestone 3.2: Suite Generator (Week 5-7)
- [ ] Suite purpose assignment complete
- [ ] Room layout generation working
- [ ] All suite types supported

### Milestone 3.3: Room Generator (Week 8-10)
- [ ] Lighting system complete
- [ ] Theme system implemented
- [ ] Object population working

### Milestone 3.4: Polish & Testing (Week 11-12)
- [ ] Performance targets met
- [ ] All tests passing
- [ ] Documentation complete
- [ ] Visual quality verified

---

## Testing Strategy

### Unit Tests
- Floor layout validity
- Suite accessibility
- Room size validation
- Object collision detection

### Integration Tests
- Complete building interior generation
- Theme consistency
- Lighting adequacy

### Performance Tests
- Generation speed benchmarks
- Memory usage per floor
- Object placement performance

### Visual Tests
- Manual inspection of interiors
- Lighting quality verification
- Object placement realism

---

## Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Object placement too slow | High | Medium | Spatial partitioning, caching |
| Unrealistic room layouts | Medium | Medium | Reference real floor plans |
| Lighting performance issues | High | Medium | Light baking, LOD system |
| Theme inconsistency | Low | Low | Strict theme validation |
| Accessibility violations | Medium | Medium | Automated validation checks |

---

## Documentation Requirements

- [ ] API documentation for generators
- [ ] Object database documentation
- [ ] Theme system guide
- [ ] Lighting configuration guide
- [ ] Troubleshooting guide

---

## Review & Approval

### Technical Review
- [ ] Algorithm design approved
- [ ] Performance targets validated
- [ ] Object database reviewed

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

Upon completion of Phase 3, proceed to [Phase 4: Dungeon System](./phase-4-dungeon-system.md), which will implement dungeon generation algorithms for underground and cave environments.

---

**Phase Owner:** TBD  
**Last Updated:** February 11, 2026  
**Version:** 1.0