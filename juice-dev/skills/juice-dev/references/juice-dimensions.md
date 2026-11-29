# Juice Dimensions: Assessment Framework

Twelve dimensions across four feedback channels. Score each 1-5 based on implementation quality.

---

## Scoring Rubric

| Score | Meaning |
|-------|---------|
| 5 | Exemplary: Professional-quality implementation with all advanced techniques |
| 4 | Strong: Solid implementation with most techniques present |
| 3 | Adequate: Basic implementation covers fundamentals |
| 2 | Weak: Partial implementation with significant gaps |
| 1 | Missing: Absent or broken implementation |

---

## Tier 1: Foundation (Critical)

### 1. Screenshake

**What to assess:**
- Trauma-decay system vs random offset
- Perlin noise vs pure random
- Directional shake (opposite to force)
- Decay curve (quadratic falloff recommended)
- Maximum intensity caps
- Accessibility toggle

**Scoring:**
- 5: Trauma-decay + Perlin noise + directional + accessibility option
- 4: Trauma-decay + Perlin noise, missing direction or toggle
- 3: Basic random offset with decay
- 2: Random offset without decay (jarring)
- 1: No screenshake or constant shake

**Key parameters:**
```
trauma: 0.0-1.0 (add on impact, decay over time)
shake_power: 2-3 (quadratic/cubic falloff)
decay_rate: 0.8-1.3 per second
max_offset: 10-100 pixels (resolution-dependent)
max_rotation: 0.05-0.1 radians
noise_frequency: 15-30 (aggressive) or 5-10 (subtle)
```

### 2. Hitstop (Freeze Frames)

**What to assess:**
- Presence on impacts
- Duration scaling by damage/significance
- Selective freezing (attacker+target vs world)
- Visual activity during freeze (vibration, particles continue)
- Per-actor vs global time scale

**Scoring:**
- 5: Scaled duration + selective freezing + visual activity + per-actor control
- 4: Scaled duration + selective freezing
- 3: Fixed duration hitstop on all impacts
- 2: Inconsistent hitstop (some actions only)
- 1: No hitstop

**Key parameters:**
```
light_attack: 30-50ms (2-3 frames)
medium_attack: 50-100ms (3-6 frames)
heavy_attack: 100-150ms (6-9 frames)
critical_hit: 150-200ms (9-12 frames)
vibration_amplitude: 1-2 pixels during freeze
```

**Reference formulas:**
- Street Fighter: 10-14 frames fixed
- Smash Bros: floor(damage/3 + 5) frames

### 3. Impact Audio

**What to assess:**
- Layered sound design (attack-body-tail)
- Pitch variation (±10-15%)
- Volume variation (±2-3 dB)
- Sound pooling (3-5 variations minimum)
- Audio-visual sync (within 20-50ms)
- Anticipation sounds (whooshes before impact)

**Scoring:**
- 5: Layered + varied + pooled + synced + anticipation sounds
- 4: Layered + varied + pooled
- 3: Single sounds with variation
- 2: Single sounds without variation (repetitive)
- 1: Missing sounds or delayed sync

**Key parameters:**
```
pitch_variation: 0.85-1.15 (Unity) or ±2 semitones
volume_variation: ±2-3 dB
pool_size: 3-5 variations minimum
sync_tolerance: 20-50ms (tighter = better)
attack_layer: 2-4kHz transient
body_layer: 200Hz-2kHz
tail_layer: sub-bass rumble + debris
```

---

## Tier 2: Core Feel

### 4. Particles/VFX

**What to assess:**
- Impact particles at contact points
- Trail effects on fast movement
- Anticipation effects before attacks
- Environmental reactions (dust, debris)
- Particle lifetime and fade
- Spawn count proportional to impact

**Scoring:**
- 5: Impact + trails + anticipation + environmental + proportional scaling
- 4: Impact + trails + environmental
- 3: Basic impact particles
- 2: Minimal or inconsistent particles
- 1: No particle feedback

**Key parameters:**
```
spawn_count: 3-15 per impact (scale with damage)
lifetime: 0.1-0.5s
velocity: 100-500 px/s outward
random_offset: ±5-10px from contact point
trail_positions: 5-15 stored
muzzle_flash: 1-3 frames, 1.5-3x barrel size
```

### 5. Squash-Stretch

**What to assess:**
- Volume conservation (squash width = stretch height inverse)
- Application to movement (jump, land, turn)
- Application to impacts
- Subtle vs exaggerated (match game tone)
- Smooth interpolation

**Scoring:**
- 5: Volume-conserving + movement + impacts + tone-appropriate
- 4: Applied to movement and impacts
- 3: Basic squash-stretch on key actions
- 2: Inconsistent application
- 1: No squash-stretch

**Key parameters:**
```
light_deform: ±10-15% scale
medium_deform: ±20-30% scale
heavy_deform: ±40-50% scale
jump_anticipation: 0.7h × 1.43w (2-4 frames)
jump_launch: 1.3h × 0.77w (2-3 frames)
land_squash: 0.6h × 1.67w (1-2 frames)
settle_duration: 4-8 frames
```

### 6. Color Effects

**What to assess:**
- Hit flash on damage (white/red tint)
- Flash duration and count
- Chromatic aberration on heavy impacts
- Bloom pulses
- Color coding (damage types, critical hits)

**Scoring:**
- 5: Hit flash + chromatic aberration + bloom + color coding
- 4: Hit flash + one post-process effect
- 3: Basic hit flash
- 2: Inconsistent color feedback
- 1: No color effects

**Key parameters:**
```
flash_duration: 0.05-0.15s
flash_count: 1 (light) to 2-4 (heavy)
flash_interval: 1-2 frames between flashes
chromatic_separation: 2-10 pixels
chromatic_duration: 0.05-0.2s
bloom_threshold_drop: 1.0 to 0.5 (temporary)
```

---

## Tier 3: Polish

### 7. Camera Systems

**What to assess:**
- Smooth follow (lerp-based)
- Look-ahead (velocity-based offset)
- Zoom pulses on impact
- Focus shifts for important events
- Framing (rule of thirds, action space)

**Scoring:**
- 5: Smooth follow + look-ahead + zoom pulses + focus shifts + framing
- 4: Smooth follow + look-ahead + zoom pulses
- 3: Smooth follow with basic zoom
- 2: Stiff camera or inconsistent behavior
- 1: No camera juice or fixed camera

**Key parameters:**
```
follow_speed: 8-15 (tight) or 2-5 (cinematic)
look_ahead_factor: 0.1-0.3 × velocity
zoom_pulse: 5-15% FOV/size reduction
zoom_ease_duration: 0.2-0.3s
```

### 8. UI Juice

**What to assess:**
- Eased transitions (not linear)
- Button feedback (press scale, release bounce)
- Damage numbers (spawn, float, fade)
- Health bar animation (chunked damage ghost)
- Menu transitions

**Scoring:**
- 5: Eased + button feedback + damage numbers + health chunks + menus
- 4: Eased transitions + damage numbers + health animation
- 3: Basic eased transitions
- 2: Linear transitions or inconsistent
- 1: No UI animation

**Key parameters:**
```
button_press_scale: 0.9-0.95
button_release_duration: 0.1-0.2s
damage_number_float: 50-100px upward
damage_number_duration: 0.5-1.5s
health_ghost_delay: 0.3-0.5s
health_ghost_lerp: 0.5-1.0s
easing: ease-out for responsiveness, ease-in-out for menus
```

### 9. Animation Timing

**What to assess:**
- Anticipation frames (wind-up)
- Action frames (fast, smeared)
- Recovery frames (commitment)
- Player vs enemy timing (player faster anticipation)
- Cancellability windows

**Scoring:**
- 5: Full anticipation-action-recovery + enemy telegraphs + cancel windows
- 4: Clear action phases + enemy telegraphs
- 3: Basic animation timing
- 2: Inconsistent timing or missing phases
- 1: No timing consideration

**Key parameters:**
```
player_anticipation: 1-5 frames (responsive)
enemy_anticipation: 15-30 frames (readable)
action_phase: 1-3 frames (fast)
recovery_phase: 10-30 frames (commitment)
cancel_window: last 20-30% of recovery
```

---

## Tier 4: Completeness

### 10. Input Buffering

**What to assess:**
- Jump buffer (input before landing)
- Coyote time (jump after leaving ground)
- Action queuing during recovery
- Buffer window duration

**Scoring:**
- 5: Jump buffer + coyote time + action queue + tuned windows
- 4: Jump buffer + coyote time
- 3: Basic input buffering
- 2: Inconsistent buffering
- 1: No input buffering

**Key parameters:**
```
buffer_window: 100-200ms (5-10 frames at 60fps)
coyote_time: 80-150ms (5-9 frames)
jump_buffer: 80-150ms (5-9 frames)
```

### 11. Sound Variation

**What to assess:**
- Pitch randomization per play
- Volume randomization
- Round-robin or random-no-repeat selection
- Combo pitch escalation
- Contextual sound selection

**Scoring:**
- 5: Pitch + volume variation + no-repeat + combo escalation + contextual
- 4: Pitch + volume variation + no-repeat
- 3: Basic pitch variation
- 2: Minimal variation
- 1: No variation (repetitive)

**Key parameters:**
```
pitch_range: 0.9-1.1 (subtle) or 0.85-1.15 (noticeable)
volume_range: ±2-3 dB
combo_pitch_step: +1 semitone per hit
pool_minimum: 3 variations
```

### 12. Haptic Feedback

**What to assess:**
- Rumble on impacts
- Intensity scaling by damage
- Duration matching visual/audio
- Pattern variety (not just on/off)
- Accessibility toggle

**Scoring:**
- 5: Scaled intensity + duration matching + patterns + toggle
- 4: Scaled intensity + duration matching
- 3: Basic rumble on impacts
- 2: Inconsistent haptics
- 1: No haptics or always-on

**Key parameters:**
```
light_intensity: 0.2-0.4
medium_intensity: 0.4-0.7
heavy_intensity: 0.7-1.0
duration: match visual effect duration
```

---

## Accessibility Checklist

Every juice implementation must include:

- [ ] Screenshake intensity slider (0-100%) or Off/Low/Medium/High
- [ ] Flash effects toggle (Off/Reduced/Full)
- [ ] Motion reduction option
- [ ] Haptic feedback toggle
- [ ] Particle density option
- [ ] No more than 3 flashes/second covering >20% screen
- [ ] Critical gameplay info not dependent on juice alone
