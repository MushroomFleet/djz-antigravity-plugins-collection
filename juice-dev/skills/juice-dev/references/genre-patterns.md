# Genre-Specific Juice Patterns

Tailored approaches for different game genres.

---

## Shooters (FPS/TPS)

### Priority Techniques

| Priority | Technique | Why |
|----------|-----------|-----|
| Critical | Weapon recoil (camera + visual) | Guns must feel powerful |
| Critical | Hit confirmation (audio + visual) | Players need instant feedback |
| High | Muzzle flash + shell ejection | Sells the "firing" moment |
| High | Enemy reactions (stagger, blood) | Confirms shots landed |
| Medium | Screenshake on fire | Adds weight, must be subtle |
| Medium | Reload animations | Downtime still needs feel |

### Weapon Feel Checklist

```
Per weapon, implement:
□ Muzzle flash (1-3 frames, 1.5-3× barrel size)
□ Camera kickback (proportional to weapon power)
□ Subtle screenshake (0.05-0.2 trauma per shot)
□ Shell/casing ejection particles
□ Smoke trail (for heavy weapons)
□ Firing sound with variation
□ Continuous rumble for automatic weapons
□ Distinct reload sound + animation
```

### Hit Feedback (Doom Style)

```pseudocode
function on_enemy_hit(enemy: Enemy, damage: float, is_headshot: bool):
    // Audio
    play_hit_marker_sound()
    if is_headshot:
        play_headshot_sound()
    
    // Visual
    spawn_blood_particles(enemy.position, damage)
    enemy.flash_white(0.05)
    
    // Enemy reaction
    enemy.play_flinch_animation()
    if damage > STAGGER_THRESHOLD:
        enemy.enter_stagger_state()
    
    // UI
    show_hit_marker(enemy.screen_position, is_headshot)
    flash_crosshair()
    
    // Camera
    if is_headshot:
        trigger_brief_slowmo(0.05)
```

### Glory Kill Pattern (Doom)

```pseudocode
function glory_kill(enemy: Enemy):
    // Enter glory kill state
    enemy.become_invulnerable()
    player.become_invulnerable()
    
    // Slow motion
    set_time_scale(0.3)
    
    // Camera
    focus_camera_on(enemy)
    
    // Animation
    play_glory_kill_animation(enemy.type)
    
    // At impact frame:
    screen_flash(0.1)
    screenshake.add_trauma(0.6)
    spawn_blood_explosion(enemy.position)
    hitstop(0.15)
    play_impact_sound()
    
    // Reward
    spawn_health_drops(enemy.position)
    
    // Exit
    restore_time_scale()
    enemy.die()
```

---

## Platformers

### Priority Techniques

| Priority | Technique | Why |
|----------|-----------|-----|
| Critical | Input buffering (coyote + jump buffer) | Responsive controls |
| Critical | Landing feedback (squash + dust) | Ground feel |
| High | Running particles | Movement feedback |
| High | Jump stretch + land squash | Character weight |
| Medium | Wall slide particles | Surface interaction |
| Medium | Death effects | Clear failure state |

### Celeste-Style Forgiveness

```pseudocode
// Constants (tuned for feel)
COYOTE_TIME = 0.083  // 5 frames
JUMP_BUFFER = 0.083  // 5 frames
CORNER_CORRECTION = 4  // pixels
APEX_GRAVITY_MULT = 0.5

function update_jump(delta: float):
    // Coyote time
    if was_on_ground and not is_on_ground:
        coyote_timer = COYOTE_TIME
    coyote_timer = max(coyote_timer - delta, 0)
    
    // Jump buffer
    if input_jump_pressed:
        jump_buffer_timer = JUMP_BUFFER
    jump_buffer_timer = max(jump_buffer_timer - delta, 0)
    
    // Can jump?
    if jump_buffer_timer > 0 and (is_on_ground or coyote_timer > 0):
        perform_jump()
        coyote_timer = 0
        jump_buffer_timer = 0

function apply_gravity(delta: float):
    // Halved gravity at apex for more control
    if abs(velocity.y) < APEX_THRESHOLD:
        velocity.y += GRAVITY * APEX_GRAVITY_MULT * delta
    else:
        velocity.y += GRAVITY * delta
```

### Corner Correction

```pseudocode
function move_and_correct(velocity: Vector2) -> bool:
    // Try normal movement
    if not move_and_collide(velocity):
        return true
    
    // Check for corner correction
    for offset in [-CORNER_CORRECTION, CORNER_CORRECTION]:
        // Try shifting horizontally
        if not would_collide(position + Vector2(offset, 0), velocity):
            position.x += offset
            return move_and_collide(velocity)
    
    return false
```

### Landing Juice

```pseudocode
function on_land(fall_velocity: float):
    impact = abs(fall_velocity) / MAX_FALL_VELOCITY
    
    // Squash
    squash_amount = lerp(0.1, 0.4, impact)
    tween_scale(Vector2(1 + squash_amount, 1 - squash_amount), 0.03)
    tween_scale(Vector2(1, 1), 0.15, EASE_OUT_ELASTIC)
    
    // Particles
    dust_count = int(lerp(2, 8, impact))
    spawn_dust_particles(feet_position, dust_count)
    
    // Sound
    play_land_sound(impact)
    
    // Screenshake (only for hard landings)
    if impact > 0.7:
        screenshake.add_trauma(impact * 0.2)
```

---

## Action RPGs / Roguelikes

### Priority Techniques

| Priority | Technique | Why |
|----------|-----------|-----|
| Critical | Hitstop on melee | Combat weight |
| Critical | Damage numbers | RPG feedback |
| High | Weapon trails | Attack readability |
| High | Status effect particles | Visual clarity |
| Medium | Level up celebration | Progression reward |
| Medium | Loot pickup effects | Collection satisfaction |

### Hades-Style Combat

```pseudocode
function melee_attack(weapon: Weapon, targets: Array[Enemy]):
    // Anticipation
    play_wind_up_sound()
    spawn_anticipation_particles()
    
    // Strike
    for target in targets:
        damage = calculate_damage(weapon, target)
        
        // Color-coded by god power
        particle_color = get_boon_color(active_boon)
        spawn_hit_particles(target.position, particle_color)
        
        // Hitstop scales with hit count
        hitstop_duration = 0.05 + (targets.length * 0.02)
        hitstop(hitstop_duration, [player, ...targets])
        
        // Damage number
        spawn_damage_number(damage, target.position, is_critical)
        
        // Knockback
        target.apply_knockback(attack_direction, weapon.knockback)
    
    // Screenshake
    screenshake.add_trauma(0.2 + (targets.length * 0.05))
```

### Damage Number System

```pseudocode
class DamageNumber:
    function spawn(value: int, position: Vector2, type: DamageType):
        number = create_label()
        number.text = str(value)
        number.position = position + random_offset(-20, 20)
        
        // Style by type
        match type:
            NORMAL:
                number.color = WHITE
                number.scale = 1.0
            CRITICAL:
                number.color = YELLOW
                number.scale = 1.5
                number.text = str(value) + "!"
            WEAK:
                number.color = GRAY
                number.scale = 0.8
            HEAL:
                number.color = GREEN
                number.text = "+" + str(value)
        
        // Animation
        tween(number.scale, number.scale * 1.2, 0.05, EASE_OUT)
        tween(number.scale, number.scale, 0.1, EASE_OUT)
        tween(number.position.y, number.position.y - 50, 0.6, EASE_OUT)
        
        await delay(0.4)
        tween(number.alpha, 0, 0.2)
        await delay(0.2)
        number.destroy()
```

### Loot Pickup

```pseudocode
function collect_item(item: Item):
    // Item flies to player
    tween(item.position, player.position, 0.2, EASE_IN)
    
    // Satisfying pop
    await delay(0.2)
    spawn_collect_particles(player.position)
    play_collect_sound(item.rarity)
    
    // UI notification
    show_item_acquired(item)
    
    // Haptic
    trigger_haptic(lerp(0.2, 0.8, item.rarity_value))
```

---

## Puzzle Games

### Priority Techniques

| Priority | Technique | Why |
|----------|-----------|-----|
| Critical | Match/clear celebration | Core reward moment |
| Critical | Piece movement easing | Satisfying manipulation |
| High | Chain reaction buildup | Escalating excitement |
| High | Completion fanfare | Goal achievement |
| Medium | Ambient reactions | Board feels alive |
| Medium | Combo counters | Skill feedback |

### Match-3 Clear (Candy Crush Style)

```pseudocode
function clear_match(tiles: Array[Tile]):
    // Stagger destruction
    for i, tile in enumerate(tiles):
        await delay(i * 0.02)  // 20ms stagger
        
        // Pop effect
        tween(tile.scale, Vector2(1.3, 1.3), 0.05)
        spawn_particles(tile.position, tile.color)
        play_pop_sound(pitch = 1.0 + i * 0.05)  // Rising pitch
        
        tile.destroy()
    
    // Board settle
    await delay(0.1)
    cascade_tiles()

function cascade_tiles():
    // Tiles fall with slight randomization
    for column in board.columns:
        for tile in column.falling_tiles:
            target_y = tile.target_position.y
            tween(tile.position.y, target_y, 0.3, EASE_OUT_BOUNCE)
            
            // Landing thud
            on_tween_complete:
                spawn_dust(tile.position)
                play_land_sound()
```

### Tetris Effect Style

```pseudocode
function on_line_clear(lines: int):
    // Beat sync
    sync_to_beat()
    
    // Clear flash
    for row in cleared_rows:
        flash_row(row)
    
    // Escalating feedback by lines
    match lines:
        1:
            screenshake.add_trauma(0.1)
            haptic(0.2, 0.1)
        2:
            screenshake.add_trauma(0.2)
            haptic(0.4, 0.15)
        3:
            screenshake.add_trauma(0.3)
            haptic(0.6, 0.2)
        4:  // Tetris!
            screen_flash(0.2)
            screenshake.add_trauma(0.5)
            haptic(1.0, 0.3)
            trigger_celebration_particles()
            play_tetris_fanfare()

function sync_to_beat():
    // Every piece action contributes to music
    beat_position = get_beat_position()
    if on_beat(beat_position, tolerance = 0.1):
        add_musical_layer()
```

### Peggle Extreme Fever

```pseudocode
function trigger_extreme_fever():
    // Slow motion for last peg
    set_time_scale(0.3)
    
    // Camera zoom to ball
    camera.zoom_to(ball.position)
    
    // Music change
    play_ode_to_joy()
    
    // Wait for hit
    await ball_hits_last_peg
    
    // MAXIMUM CELEBRATION
    screen_flash(0.3)
    screenshake.add_trauma(0.8)
    spawn_fireworks_everywhere()
    spawn_rainbow_particles()
    play_victory_fanfare()
    
    // Slowly restore
    tween(time_scale, 1.0, 1.0)
    camera.zoom_out()
```

---

## Mobile Games

### Priority Techniques

| Priority | Technique | Why |
|----------|-----------|-----|
| Critical | Touch feedback (haptic + visual) | No physical buttons |
| Critical | Performance optimization | Device constraints |
| High | Clear tap targets | Fat finger consideration |
| High | Celebratory moments | Engagement hooks |
| Medium | Battery-conscious effects | Extended play sessions |

### Touch Feedback

```pseudocode
function on_touch(position: Vector2):
    // Immediate visual feedback
    spawn_touch_ripple(position)
    
    // Haptic (if enabled)
    trigger_light_haptic()
    
    // Sound (short, not annoying)
    play_tap_sound()

function spawn_touch_ripple(position: Vector2):
    ripple = create_sprite("ripple")
    ripple.position = position
    ripple.scale = Vector2(0.5, 0.5)
    ripple.alpha = 0.8
    
    tween(ripple.scale, Vector2(2, 2), 0.3, EASE_OUT)
    tween(ripple.alpha, 0, 0.3, EASE_OUT)
    
    await delay(0.3)
    ripple.destroy()
```

### Performance Budget

```pseudocode
class MobileEffectBudget:
    // Stricter limits for mobile
    max_particles: int = 50
    max_concurrent_sounds: int = 4
    particle_quality: float = 0.5  // Half resolution
    
    // Battery awareness
    function should_reduce_effects() -> bool:
        if battery_level < 0.2:
            return true
        if thermal_state == SERIOUS:
            return true
        return false
    
    function get_effect_multiplier() -> float:
        if should_reduce_effects():
            return 0.5
        return 1.0
```

---

## Genre Crossover Tips

### Universal Principles

Regardless of genre:
1. **Immediate feedback** - Never leave an action unacknowledged
2. **Proportional response** - Big actions get big feedback
3. **Consistent language** - Same intensity scale throughout
4. **Accessibility options** - Every effect can be reduced/disabled
5. **Performance awareness** - Effects must not break gameplay

### Adapting Intensity

| Game Tone | Shake | Hitstop | Particles | Sound |
|-----------|-------|---------|-----------|-------|
| Realistic | Subtle | Minimal | Grounded | Natural |
| Stylized | Medium | Medium | Colorful | Punchy |
| Arcade | Heavy | Pronounced | Abundant | Exaggerated |
| Horror | Jarring | Uncomfortable | Sparse, violent | Unsettling |
| Cozy | Gentle | Soft | Warm, fuzzy | Pleasant |

### Questions to Ask

Before implementing juice for any genre:
1. What is the core action loop?
2. What moment needs to feel most satisfying?
3. What's the game's tonal register?
4. What are the platform constraints?
5. Who is the target audience (age, accessibility needs)?
