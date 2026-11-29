# Temporal and Audio Juice Techniques

Implementation guidance for timing manipulation and sound design.

---

## Hitstop (Freeze Frames)

### Basic Implementation

```pseudocode
// Global time scale approach (simple but affects everything)
function trigger_hitstop(duration: float):
    Engine.time_scale = 0.0
    await real_time_delay(duration)
    Engine.time_scale = 1.0
```

### Per-Actor Implementation (Recommended)

```pseudocode
class Actor:
    custom_time_scale: float = 1.0
    hitstop_remaining: float = 0.0
    
    function update(delta: float):
        // Apply custom time scale
        effective_delta = delta * custom_time_scale
        
        if hitstop_remaining > 0:
            hitstop_remaining -= delta  // Real time
            custom_time_scale = 0.0
            
            // Optional: vibrate during freeze
            sprite.offset.x = sin(time * 60) * 2
        else:
            custom_time_scale = 1.0
            sprite.offset.x = 0
        
        // Normal update with effective_delta
        update_physics(effective_delta)
        update_animation(effective_delta)
    
    function apply_hitstop(duration: float):
        hitstop_remaining = duration
```

### Selective Freezing

```pseudocode
function on_hit(attacker: Actor, target: Actor, damage: float):
    hitstop_duration = calculate_hitstop(damage)
    
    // Freeze both attacker and target
    attacker.apply_hitstop(hitstop_duration)
    target.apply_hitstop(hitstop_duration)
    
    // Don't freeze:
    // - Particle systems
    // - Background elements
    // - UI
    // - Camera shake (continues during freeze)
```

### Duration Formulas

```pseudocode
// Linear scaling
function calculate_hitstop_linear(damage: float) -> float:
    base_duration = 0.03  // 30ms minimum
    damage_factor = 0.005  // 5ms per damage point
    max_duration = 0.2    // 200ms cap
    
    return min(base_duration + damage * damage_factor, max_duration)

// Smash Bros style
function calculate_hitstop_smash(damage: float) -> float:
    frames = floor(damage / 3.0 + 5.0)
    return frames / 60.0  // Convert to seconds

// Tiered approach
function calculate_hitstop_tiered(attack_weight: string) -> float:
    match attack_weight:
        "light": return 0.033   // 2 frames
        "medium": return 0.067  // 4 frames
        "heavy": return 0.117   // 7 frames
        "super": return 0.167   // 10 frames
```

### Visual Activity During Freeze

```pseudocode
function update_during_hitstop():
    // Continue these effects
    update_particles()
    update_camera_shake()
    update_post_processing()
    
    // Vibrate frozen actors
    for actor in frozen_actors:
        if actor.is_grounded:
            actor.sprite.offset.x = sin(time * 80) * 2  // Horizontal
        else:
            actor.sprite.offset.y = sin(time * 80) * 2  // Vertical
    
    // Flash can pulse during freeze
    if should_flash:
        flash_intensity = abs(sin(time * 30))
```

---

## Slow Motion

### Impact Slow Motion

```pseudocode
function trigger_slow_motion(duration: float, time_scale: float = 0.2):
    original_scale = Engine.time_scale
    
    // Ease into slow motion
    tween(Engine.time_scale, time_scale, 0.05, EASE_OUT)
    
    // Hold
    await real_time_delay(duration * time_scale)
    
    // Ease back to normal
    tween(Engine.time_scale, original_scale, 0.1, EASE_IN)
```

### Bullet Time with Input Override

```pseudocode
// Slow world but keep player responsive
class SlowMotionManager:
    world_time_scale: float = 1.0
    player_time_scale: float = 1.0
    
    function enter_bullet_time(duration: float):
        world_time_scale = 0.3
        player_time_scale = 0.7  // Player faster relative to world
        
        // Visual effects
        enable_motion_blur()
        desaturate_colors(0.3)
        
        await delay(duration)
        exit_bullet_time()
    
    function exit_bullet_time():
        tween(world_time_scale, 1.0, 0.2, EASE_IN)
        tween(player_time_scale, 1.0, 0.2, EASE_IN)
        disable_motion_blur()
        restore_colors()
```

---

## Animation Timing

### Anticipation-Action-Recovery Structure

```
[Anticipation] → [Action] → [Recovery]
   Wind-up        Strike      Follow-through
   
Player attacks:  1-5 frames → 1-3 frames → 10-30 frames
Enemy attacks:  15-30 frames → 1-3 frames → 15-40 frames
```

### Frame Data Example

```pseudocode
// Player light attack
attack_light = {
    anticipation: 3,    // frames
    active: 2,          // frames (hitbox active)
    recovery: 12,       // frames
    cancel_window: 8,   // last N frames of recovery are cancellable
    damage: 10
}

// Enemy heavy attack (telegraphed)
enemy_heavy = {
    anticipation: 24,   // readable wind-up
    active: 4,
    recovery: 30,       // punish window
    damage: 40
}
```

### Cancel Windows

```pseudocode
class Attack:
    current_frame: int = 0
    total_frames: int
    cancel_window_start: int
    
    function can_cancel() -> bool:
        return current_frame >= cancel_window_start
    
    function update():
        current_frame += 1
        
        if input_attack and can_cancel():
            start_next_attack()
        
        if current_frame >= total_frames:
            return_to_idle()
```

---

## Input Buffering

### Jump Buffer

```pseudocode
jump_buffer_time: float = 0.0
JUMP_BUFFER_DURATION: float = 0.15  // 150ms

function update(delta: float):
    // Track jump input
    if input_jump_pressed:
        jump_buffer_time = JUMP_BUFFER_DURATION
    else:
        jump_buffer_time = max(jump_buffer_time - delta, 0)
    
    // On landing, check buffer
    if just_landed and jump_buffer_time > 0:
        perform_jump()
        jump_buffer_time = 0
```

### Coyote Time

```pseudocode
coyote_time: float = 0.0
COYOTE_DURATION: float = 0.1  // 100ms

function update(delta: float):
    if is_on_ground:
        coyote_time = COYOTE_DURATION
    else:
        coyote_time = max(coyote_time - delta, 0)
    
    // Can jump if on ground OR within coyote window
    if input_jump_pressed and (is_on_ground or coyote_time > 0):
        perform_jump()
        coyote_time = 0  // Consume coyote time

function on_leave_ground():
    // Don't reset coyote if jumping
    if not is_jumping:
        coyote_time = COYOTE_DURATION
```

### Action Queue

```pseudocode
action_queue: Array[Action] = []
BUFFER_WINDOW: float = 0.15

function queue_action(action: Action):
    action.queued_time = current_time
    action_queue.push(action)

function update():
    // Remove expired actions
    action_queue = action_queue.filter(
        a => current_time - a.queued_time < BUFFER_WINDOW
    )
    
    // Execute queued action when possible
    if can_act and action_queue.length > 0:
        execute(action_queue.shift())
```

---

## Audio Design

### Layered Impact Sound

```
Impact Sound = Attack Layer + Body Layer + Tail Layer

Attack Layer (2-4kHz):
- Sharp transient
- 10-30ms duration
- Provides initial "crack"

Body Layer (200Hz-2kHz):
- Main substance
- 50-150ms duration
- Conveys weight/material

Tail Layer (sub-bass):
- Low rumble
- 100-300ms duration
- Environmental context
```

### Sound Variation System

```pseudocode
class VariedSound:
    clips: Array[AudioClip]
    pitch_variation: float = 0.15
    volume_variation: float = 3.0  // dB
    last_played_index: int = -1
    
    function play():
        // Random selection avoiding repeat
        index = random_except(0, clips.length - 1, last_played_index)
        last_played_index = index
        
        clip = clips[index]
        
        // Apply variation
        pitch = 1.0 + random(-pitch_variation, pitch_variation)
        volume = base_volume + random(-volume_variation, volume_variation)
        
        audio_player.play(clip, pitch, volume)
```

### Combo Pitch Escalation

```pseudocode
combo_count: int = 0
BASE_PITCH: float = 1.0
PITCH_STEP: float = 0.059  // ~1 semitone

function on_hit():
    combo_count += 1
    
    // Escalate pitch with combo
    pitch = BASE_PITCH + (combo_count - 1) * PITCH_STEP
    pitch = min(pitch, 1.5)  // Cap at +6 semitones
    
    play_hit_sound(pitch)

function on_combo_drop():
    combo_count = 0
```

### Audio-Visual Synchronization

```pseudocode
// Sound must trigger within sync window of visual
SYNC_TOLERANCE: float = 0.03  // 30ms

function play_synced_sound(visual_event_time: float, sound: AudioClip):
    current_time = get_audio_time()
    delta = visual_event_time - current_time
    
    if abs(delta) <= SYNC_TOLERANCE:
        play_immediately(sound)
    elif delta > 0:
        // Visual is ahead, schedule sound
        schedule_sound(sound, delta)
    else:
        // Sound is late, play immediately anyway
        play_immediately(sound)
```

### Anticipation Sounds

```pseudocode
function start_heavy_attack():
    // Whoosh sound slightly before visual
    play_sound("whoosh", delay=-0.05)  // 50ms before
    
    // Start animation
    play_animation("heavy_attack")

// Or with explicit timing
function start_charged_attack():
    play_sound("charge_start")
    
    await delay(charge_duration - 0.1)
    play_sound("charge_ready")
    
    await delay(0.1)  // Release
    play_sound("release_whoosh")
    spawn_attack_hitbox()
```

---

## Haptic Feedback Patterns

### Basic Rumble

```pseudocode
function trigger_rumble(intensity: float, duration: float):
    // intensity: 0.0-1.0
    // duration: seconds
    
    controller.set_vibration(intensity, intensity)
    await delay(duration)
    controller.set_vibration(0, 0)
```

### Asymmetric Rumble (Advanced Controllers)

```pseudocode
// DualSense, Xbox Series controllers
function trigger_directional_rumble(left: float, right: float, duration: float):
    controller.set_vibration(left, right)
    await delay(duration)
    controller.set_vibration(0, 0)

// Example: Hit from the left
function on_hit_from_left():
    trigger_directional_rumble(0.8, 0.3, 0.15)
```

### Rumble Patterns

```pseudocode
// Heartbeat (low health warning)
function heartbeat_rumble():
    while health < LOW_HEALTH_THRESHOLD:
        controller.set_vibration(0.3, 0.3)
        await delay(0.1)
        controller.set_vibration(0, 0)
        await delay(0.1)
        controller.set_vibration(0.5, 0.5)
        await delay(0.15)
        controller.set_vibration(0, 0)
        await delay(0.6)

// Escalating (charging attack)
function charge_rumble(charge_time: float):
    start_time = current_time
    while charging:
        progress = (current_time - start_time) / charge_time
        intensity = lerp(0.1, 0.8, progress)
        controller.set_vibration(intensity, intensity)
        await next_frame()
    controller.set_vibration(0, 0)
```

### Mobile Haptics

```pseudocode
// iOS
function trigger_ios_haptic(style: string):
    match style:
        "light": UIImpactFeedbackGenerator(style: .light).impactOccurred()
        "medium": UIImpactFeedbackGenerator(style: .medium).impactOccurred()
        "heavy": UIImpactFeedbackGenerator(style: .heavy).impactOccurred()
        "success": UINotificationFeedbackGenerator().notificationOccurred(.success)
        "warning": UINotificationFeedbackGenerator().notificationOccurred(.warning)
        "error": UINotificationFeedbackGenerator().notificationOccurred(.error)

// Android (varies by device)
function trigger_android_haptic(duration_ms: int, amplitude: int):
    // amplitude: 0-255
    vibrator.vibrate(VibrationEffect.createOneShot(duration_ms, amplitude))
```

---

## Timing Reference Table

| Effect | Duration | Notes |
|--------|----------|-------|
| Hitstop (light) | 30-50ms | 2-3 frames |
| Hitstop (heavy) | 100-150ms | 6-9 frames |
| Hit flash | 50-150ms | Single or multi-flash |
| Screenshake decay | 150-400ms | Based on trauma |
| Anticipation (player) | 17-83ms | 1-5 frames |
| Anticipation (enemy) | 250-500ms | 15-30 frames |
| Coyote time | 80-150ms | 5-9 frames |
| Jump buffer | 100-200ms | 6-12 frames |
| Sound sync tolerance | 20-50ms | Tighter is better |
| Rumble feedback | 50-200ms | Match visual duration |
