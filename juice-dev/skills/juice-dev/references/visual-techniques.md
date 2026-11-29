# Visual Juice Techniques

Detailed implementation guidance for visual feedback systems.

---

## Screenshake Implementation

### Trauma-Decay System (Recommended)

```pseudocode
// State
trauma: float = 0.0  // 0-1, current trauma level
shake_power: float = 2.0  // Quadratic falloff
decay_rate: float = 1.0  // Per second
max_offset: float = 50.0  // Pixels
max_rotation: float = 0.1  // Radians

// On impact
function add_trauma(amount: float):
    trauma = min(trauma + amount, 1.0)

// Each frame
function update(delta: float):
    if trauma > 0:
        trauma = max(trauma - decay_rate * delta, 0)
    
    shake_amount = pow(trauma, shake_power)
    
    // Perlin noise for smooth shake
    offset_x = max_offset * shake_amount * perlin_noise(time * noise_freq, seed_x)
    offset_y = max_offset * shake_amount * perlin_noise(time * noise_freq, seed_y)
    rotation = max_rotation * shake_amount * perlin_noise(time * noise_freq, seed_r)
    
    camera.offset = (offset_x, offset_y)
    camera.rotation = rotation
```

### Directional Shake

For recoil and impact direction awareness:

```pseudocode
function add_directional_trauma(amount: float, direction: Vector2):
    trauma = min(trauma + amount, 1.0)
    // Shake opposite to force direction
    shake_direction = -direction.normalized()
    
// Apply direction bias to offset calculation
offset = base_offset + shake_direction * directional_strength * shake_amount
```

### Trauma Values by Action

| Action | Trauma | Expected Feel |
|--------|--------|---------------|
| Light hit taken | 0.2-0.3 | Noticeable bump |
| Medium hit taken | 0.4-0.5 | Solid impact |
| Heavy hit taken | 0.6-0.8 | Major blow |
| Explosion nearby | 0.3-0.5 | Shockwave |
| Landing from height | 0.1-0.3 | Ground impact |
| Weapon fire (light) | 0.05-0.1 | Recoil hint |
| Weapon fire (heavy) | 0.2-0.4 | Powerful recoil |

---

## Particle Systems

### Impact Particles

```pseudocode
function spawn_impact_particles(position: Vector2, impact_force: float):
    count = lerp(MIN_PARTICLES, MAX_PARTICLES, impact_force)
    
    for i in range(count):
        particle = pool.get()
        particle.position = position + random_offset(-5, 5)
        
        // Burst outward
        angle = random(0, 2 * PI)
        speed = random(MIN_SPEED, MAX_SPEED) * impact_force
        particle.velocity = Vector2(cos(angle), sin(angle)) * speed
        
        particle.lifetime = random(0.1, 0.3)
        particle.scale = random(0.5, 1.5) * impact_force
        particle.gravity = GRAVITY_STRENGTH
        
        // Additive blend for energy, normal for debris
        particle.blend_mode = ADDITIVE if energy_effect else NORMAL
```

### Trail Effects

```pseudocode
// Method 1: Position history
trail_positions: Array[Vector2] = []
max_trail_length: int = 15

function update_trail():
    trail_positions.insert(0, current_position)
    if trail_positions.length > max_trail_length:
        trail_positions.pop()

function draw_trail():
    for i, pos in enumerate(trail_positions):
        alpha = 1.0 - (i / max_trail_length)
        draw_sprite(trail_sprite, pos, alpha)

// Method 2: Ghost sprites
ghost_spawn_interval: float = 0.05  // seconds

function spawn_ghost():
    ghost = pool.get()
    ghost.position = current_position
    ghost.sprite = current_sprite
    ghost.alpha = 0.7
    ghost.fade_duration = 0.2
```

### Muzzle Flash

```pseudocode
function fire_weapon():
    // Flash sprite
    flash = create_flash()
    flash.position = barrel_position
    flash.scale = weapon.barrel_size * random(1.5, 2.5)
    flash.rotation = weapon.rotation + random(-0.1, 0.1)
    flash.lifetime = random(0.03, 0.05)  // 1-3 frames
    
    // Point light (optional)
    light = create_point_light()
    light.position = barrel_position
    light.intensity = 2.0
    light.radius = 100
    light.fade_duration = 0.1
```

---

## Squash and Stretch

### Volume Conservation Rule

When squashing (reducing height), increase width proportionally:
- Scale Y to 0.7 → Scale X to ~1.43 (1/0.7)
- Scale Y to 0.8 → Scale X to 1.25
- Scale Y to 0.6 → Scale X to ~1.67

### Jump Sequence

```pseudocode
// Phase 1: Anticipation (2-4 frames)
tween(scale, Vector2(1.2, 0.8), 0.05, EASE_IN)

// Phase 2: Launch (2-3 frames)
tween(scale, Vector2(0.8, 1.3), 0.04, EASE_OUT)

// Phase 3: Airborne
tween(scale, Vector2(1.0, 1.0), 0.1, EASE_OUT)

// Phase 4: Land (1-2 frames)
tween(scale, Vector2(1.4, 0.6), 0.03, EASE_IN)

// Phase 5: Settle (4-8 frames)
tween(scale, Vector2(1.0, 1.0), 0.12, EASE_OUT_ELASTIC)
```

### Impact Deformation

```pseudocode
function on_hit(damage: float):
    deform_amount = lerp(0.1, 0.4, damage / max_damage)
    
    // Squash in direction of hit
    hit_scale = Vector2(1.0 + deform_amount, 1.0 - deform_amount)
    
    tween(scale, hit_scale, 0.02, EASE_OUT)
    tween(scale, Vector2(1.0, 1.0), 0.15, EASE_OUT_ELASTIC)
```

---

## Color Effects

### Hit Flash Shader

```glsl
// Fragment shader
uniform float flash_amount;  // 0-1
uniform vec3 flash_color;    // Usually white (1,1,1)

void fragment() {
    vec4 tex_color = texture(TEXTURE, UV);
    vec3 final_color = mix(tex_color.rgb, flash_color, flash_amount);
    COLOR = vec4(final_color, tex_color.a);
}
```

### Flash Controller

```pseudocode
function trigger_flash(intensity: float = 1.0, duration: float = 0.1):
    flash_amount = intensity
    
    // Option 1: Simple lerp
    tween(flash_amount, 0.0, duration, EASE_OUT)
    
    // Option 2: Multiple flashes
    for i in range(flash_count):
        flash_amount = intensity
        await delay(0.03)
        flash_amount = 0.0
        await delay(0.02)
```

### Chromatic Aberration

```pseudocode
function trigger_chromatic_aberration(intensity: float, duration: float = 0.15):
    // Separate RGB channels
    aberration_offset = intensity * 10  // pixels
    
    red_offset = Vector2(aberration_offset, 0)
    blue_offset = Vector2(-aberration_offset, 0)
    
    tween(aberration_offset, 0.0, duration, EASE_OUT)
```

### Damage Type Color Coding

| Damage Type | Flash Color | Particle Color |
|-------------|-------------|----------------|
| Normal | White | White/Gray |
| Critical | Yellow/Gold | Orange/Yellow |
| Fire | Orange | Red/Orange |
| Ice | Cyan | Light Blue |
| Electric | Yellow | Yellow/White |
| Poison | Green | Purple/Green |
| Heal | Green | Green/White |

---

## Camera Techniques

### Smooth Follow with Look-Ahead

```pseudocode
target_position: Vector2
follow_speed: float = 10.0
look_ahead_factor: float = 0.2

function update(delta: float):
    // Base target is player position
    target = player.position
    
    // Add look-ahead based on velocity
    target += player.velocity * look_ahead_factor
    
    // Smooth interpolation
    camera.position = lerp(camera.position, target, follow_speed * delta)
```

### Zoom Pulse

```pseudocode
base_zoom: float = 1.0
current_zoom: float = 1.0

function trigger_zoom_pulse(intensity: float = 0.1, duration: float = 0.2):
    // Zoom in (reduce size/increase zoom)
    target_zoom = base_zoom + intensity
    
    tween(current_zoom, target_zoom, duration * 0.3, EASE_OUT)
    await delay(duration * 0.3)
    tween(current_zoom, base_zoom, duration * 0.7, EASE_OUT)
```

### Focus Shift for Events

```pseudocode
function focus_on_target(target: Node, duration: float = 0.5):
    // Store original target
    original_target = follow_target
    
    // Smoothly shift focus
    tween(camera.position, target.position, duration, EASE_IN_OUT)
    
    // Hold
    await delay(hold_duration)
    
    // Return to player
    tween_to_follow(original_target, duration)
```

---

## UI Juice Patterns

### Button Press Feedback

```pseudocode
function on_button_press():
    tween(scale, Vector2(0.92, 0.92), 0.05, EASE_OUT)
    play_sound("button_press")

function on_button_release():
    tween(scale, Vector2(1.05, 1.05), 0.08, EASE_OUT)
    tween(scale, Vector2(1.0, 1.0), 0.12, EASE_OUT_BACK)
    play_sound("button_release")
```

### Damage Numbers

```pseudocode
function spawn_damage_number(value: int, position: Vector2, is_critical: bool):
    number = create_label(str(value))
    number.position = position + random_offset(-15, 15)
    
    // Scale based on value/critical
    base_scale = 1.0 if not is_critical else 1.5
    
    // Pop in
    number.scale = Vector2(0, 0)
    tween(number.scale, Vector2(base_scale * 1.2, base_scale * 1.2), 0.08, EASE_OUT)
    tween(number.scale, Vector2(base_scale, base_scale), 0.1, EASE_OUT)
    
    // Float up and fade
    tween(number.position.y, number.position.y - 60, 0.8, EASE_OUT)
    await delay(0.5)
    tween(number.alpha, 0.0, 0.3, EASE_IN)
    
    await delay(0.3)
    number.destroy()
```

### Health Bar with Damage Ghost

```pseudocode
// Two bars: actual health and ghost (shows recent damage)
health_bar: ProgressBar
ghost_bar: ProgressBar
ghost_delay: float = 0.4
ghost_lerp_speed: float = 2.0

function set_health(new_health: float):
    old_health = health_bar.value
    health_bar.value = new_health  // Immediate update
    
    if new_health < old_health:
        // Ghost bar catches up after delay
        await delay(ghost_delay)
        tween(ghost_bar.value, new_health, 
              abs(old_health - new_health) / ghost_lerp_speed, 
              EASE_IN_OUT)
```

### Menu Transitions

```pseudocode
function show_menu_item(item: Node, index: int):
    // Stagger entry
    delay_time = index * 0.05
    
    // Start state
    item.alpha = 0
    item.position.x += 30
    
    await delay(delay_time)
    
    // Animate in
    tween(item.alpha, 1.0, 0.2, EASE_OUT)
    tween(item.position.x, target_x, 0.25, EASE_OUT_BACK)
```

---

## Common Easing Functions

| Easing | When to Use | Feel |
|--------|-------------|------|
| ease-out | UI appear, impacts | Snappy, responsive |
| ease-in | Anticipation, charging | Building tension |
| ease-in-out | Camera moves, transitions | Smooth, cinematic |
| ease-out-back | Bouncy appear | Playful overshoot |
| ease-out-elastic | Settle after impact | Springy, energetic |
| linear | Rarely | Mechanical, robotic |

### Typical Durations

| Context | Duration |
|---------|----------|
| Button feedback | 0.08-0.15s |
| Hit flash | 0.05-0.15s |
| UI transition | 0.15-0.3s |
| Menu animation | 0.2-0.4s |
| Camera pan | 0.3-0.8s |
| Screen transition | 0.3-0.5s |
