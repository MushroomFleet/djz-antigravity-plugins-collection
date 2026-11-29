# Implementation Patterns

Architecture and code patterns for robust juice systems.

---

## Event-Driven Architecture

### Event Queue Pattern

Decouple juice triggers from juice execution to prevent conflicts and enable prioritization.

```pseudocode
// Event types
enum JuiceEventType {
    SCREENSHAKE,
    HITSTOP,
    FLASH,
    SOUND,
    PARTICLE,
    HAPTIC
}

struct JuiceEvent {
    type: JuiceEventType
    intensity: float
    duration: float
    position: Vector2?  // Optional, for positional effects
    data: Dictionary    // Additional parameters
    priority: int       // Higher = more important
    timestamp: float
}

class JuiceEventQueue {
    queue: PriorityQueue[JuiceEvent] = []
    
    function enqueue(event: JuiceEvent):
        event.timestamp = current_time
        queue.push(event)
    
    function process():
        // Process all events this frame
        while not queue.empty():
            event = queue.pop()
            dispatch(event)
    
    function dispatch(event: JuiceEvent):
        match event.type:
            SCREENSHAKE: screenshake_manager.add_trauma(event.intensity)
            HITSTOP: hitstop_manager.trigger(event.duration)
            FLASH: flash_manager.trigger(event.data.target, event.duration)
            SOUND: audio_manager.play(event.data.sound_id, event.data)
            PARTICLE: particle_manager.spawn(event.data.prefab, event.position)
            HAPTIC: haptic_manager.trigger(event.intensity, event.duration)
```

### Event Aggregation

Combine similar events to prevent stacking.

```pseudocode
class JuiceAggregator {
    pending_shake: float = 0
    pending_hitstop: float = 0
    pending_flash_targets: Set[Node] = {}
    
    function add_shake(amount: float):
        pending_shake = max(pending_shake, amount)  // Use max, not sum
    
    function add_hitstop(duration: float):
        pending_hitstop = max(pending_hitstop, duration)
    
    function flush():
        if pending_shake > 0:
            screenshake_manager.add_trauma(pending_shake)
            pending_shake = 0
        
        if pending_hitstop > 0:
            hitstop_manager.trigger(pending_hitstop)
            pending_hitstop = 0
```

---

## Data-Driven Configuration

### Juice Profile Asset

```pseudocode
// Data asset that can be edited without code changes
class JuiceProfile:
    // Screenshake
    shake_trauma: float = 0.3
    shake_duration: float = 0.15
    shake_curve: AnimationCurve
    
    // Hitstop
    hitstop_duration: float = 0.08
    
    // Visual
    flash_color: Color = WHITE
    flash_duration: float = 0.1
    particle_prefab: PackedScene
    particle_count: int = 8
    
    // Audio
    impact_sound: AudioClip
    pitch_variation: float = 0.15
    volume_variation: float = 0.1
    
    // Haptic
    haptic_intensity: float = 0.5
    haptic_duration: float = 0.1
```

### Profile Registry

```pseudocode
class JuiceRegistry:
    profiles: Dictionary[string, JuiceProfile] = {}
    
    function register(name: string, profile: JuiceProfile):
        profiles[name] = profile
    
    function get(name: string) -> JuiceProfile:
        return profiles.get(name, default_profile)
    
    function trigger(name: string, position: Vector2, target: Node? = null):
        profile = get(name)
        
        // Apply all juice from profile
        screenshake_manager.add_trauma(profile.shake_trauma)
        hitstop_manager.trigger(profile.hitstop_duration)
        
        if target:
            flash_manager.trigger(target, profile.flash_color, profile.flash_duration)
        
        particle_manager.spawn(profile.particle_prefab, position, profile.particle_count)
        audio_manager.play(profile.impact_sound, profile.pitch_variation, profile.volume_variation)
        haptic_manager.trigger(profile.haptic_intensity, profile.haptic_duration)

// Usage
JuiceRegistry.register("light_hit", light_hit_profile)
JuiceRegistry.register("heavy_hit", heavy_hit_profile)
JuiceRegistry.register("critical_hit", critical_hit_profile)

// On hit
JuiceRegistry.trigger("light_hit", hit_position, target_enemy)
```

---

## Manager Architecture

### Central Juice Controller

```pseudocode
// Singleton that coordinates all juice systems
class JuiceController:
    static instance: JuiceController
    
    // Sub-managers
    screenshake: ScreenshakeManager
    hitstop: HitstopManager
    flash: FlashManager
    particles: ParticleManager
    audio: AudioManager
    haptics: HapticManager
    
    // Settings
    master_intensity: float = 1.0
    accessibility_settings: AccessibilitySettings
    
    function trigger_impact(profile: JuiceProfile, context: ImpactContext):
        if not accessibility_settings.effects_enabled:
            return
        
        intensity = master_intensity * profile.intensity_multiplier
        
        if accessibility_settings.screenshake_enabled:
            screenshake.add_trauma(profile.shake_trauma * intensity)
        
        if accessibility_settings.hitstop_enabled:
            hitstop.trigger(profile.hitstop_duration)
        
        if accessibility_settings.flash_enabled:
            flash.trigger(context.target, profile.flash_duration * intensity)
        
        // Particles always available (less problematic)
        particles.spawn(profile.particle_prefab, context.position,
                       profile.particle_count * accessibility_settings.particle_density)
        
        audio.play(profile.impact_sound)
        
        if accessibility_settings.haptics_enabled:
            haptics.trigger(profile.haptic_intensity * intensity, profile.haptic_duration)
```

### Screenshake Manager

```pseudocode
class ScreenshakeManager:
    trauma: float = 0
    shake_power: float = 2
    decay_rate: float = 1.0
    max_offset: Vector2 = (50, 50)
    max_rotation: float = 0.1
    noise_x: OpenSimplexNoise
    noise_y: OpenSimplexNoise
    noise_r: OpenSimplexNoise
    
    function add_trauma(amount: float):
        trauma = min(trauma + amount, 1.0)
    
    function update(delta: float) -> (Vector2, float):
        if trauma <= 0:
            return (Vector2.ZERO, 0)
        
        trauma = max(trauma - decay_rate * delta, 0)
        shake = pow(trauma, shake_power)
        
        offset = Vector2(
            max_offset.x * shake * noise_x.get_noise_1d(time * 20),
            max_offset.y * shake * noise_y.get_noise_1d(time * 20)
        )
        rotation = max_rotation * shake * noise_r.get_noise_1d(time * 20)
        
        return (offset, rotation)
```

### Hitstop Manager

```pseudocode
class HitstopManager:
    frozen_actors: Array[Actor] = []
    remaining_time: float = 0
    
    function trigger(duration: float, actors: Array[Actor] = null):
        remaining_time = max(remaining_time, duration)
        
        if actors:
            for actor in actors:
                if actor not in frozen_actors:
                    frozen_actors.append(actor)
                    actor.freeze()
    
    function update(delta: float):
        if remaining_time > 0:
            remaining_time -= delta
            
            if remaining_time <= 0:
                unfreeze_all()
    
    function unfreeze_all():
        for actor in frozen_actors:
            actor.unfreeze()
        frozen_actors.clear()
```

---

## Object Pooling

### Generic Pool

```pseudocode
class ObjectPool[T]:
    prefab: T
    pool: Array[T] = []
    active: Array[T] = []
    initial_size: int = 20
    
    function initialize():
        for i in range(initial_size):
            obj = instantiate(prefab)
            obj.set_active(false)
            pool.append(obj)
    
    function get() -> T:
        if pool.empty():
            // Expand pool
            obj = instantiate(prefab)
        else:
            obj = pool.pop()
        
        obj.set_active(true)
        active.append(obj)
        return obj
    
    function release(obj: T):
        obj.set_active(false)
        obj.reset()
        active.remove(obj)
        pool.append(obj)
```

### Particle Pool

```pseudocode
class ParticlePool:
    pools: Dictionary[PackedScene, ObjectPool[ParticleInstance]] = {}
    
    function get_pool(prefab: PackedScene) -> ObjectPool:
        if prefab not in pools:
            pools[prefab] = ObjectPool(prefab)
            pools[prefab].initialize()
        return pools[prefab]
    
    function spawn(prefab: PackedScene, position: Vector2, count: int = 1):
        pool = get_pool(prefab)
        
        for i in range(count):
            particle = pool.get()
            particle.position = position
            particle.emit()
            
            // Auto-release when finished
            particle.on_finished = () => pool.release(particle)
```

---

## Performance Optimization

### Effect Budget System

```pseudocode
class EffectBudget:
    max_particles_per_frame: int = 100
    max_sounds_per_frame: int = 8
    max_flashes_per_frame: int = 4
    
    particles_this_frame: int = 0
    sounds_this_frame: int = 0
    flashes_this_frame: int = 0
    
    function can_spawn_particles(count: int) -> bool:
        return particles_this_frame + count <= max_particles_per_frame
    
    function can_play_sound() -> bool:
        return sounds_this_frame < max_sounds_per_frame
    
    function request_particles(count: int) -> int:
        available = max_particles_per_frame - particles_this_frame
        granted = min(count, available)
        particles_this_frame += granted
        return granted
    
    function reset():
        particles_this_frame = 0
        sounds_this_frame = 0
        flashes_this_frame = 0
```

### LOD for Effects

```pseudocode
class EffectLOD:
    // Distance-based quality
    function get_particle_count(base_count: int, distance: float) -> int:
        if distance < 500:
            return base_count
        elif distance < 1000:
            return base_count * 0.5
        elif distance < 2000:
            return base_count * 0.25
        else:
            return 0  // Too far, skip
    
    // Performance-based quality
    function get_quality_multiplier(current_fps: float, target_fps: float) -> float:
        if current_fps >= target_fps:
            return 1.0
        else:
            // Scale down effects when FPS drops
            return current_fps / target_fps
```

### Shader Optimization

```pseudocode
// Batch similar effects
class FlashBatcher:
    flash_targets: Array[Node] = []
    flash_material: ShaderMaterial  // Shared material
    
    function add_target(node: Node):
        flash_targets.append(node)
        node.material = flash_material
    
    function update_all(flash_amount: float):
        // Single uniform update affects all targets
        flash_material.set_shader_param("flash_amount", flash_amount)
```

---

## Accessibility Implementation

### Settings Structure

```pseudocode
class AccessibilitySettings:
    // Visual
    screenshake_intensity: float = 1.0  // 0-1, 0 = disabled
    flash_effects: enum { OFF, REDUCED, FULL } = FULL
    motion_blur: bool = true
    particle_density: float = 1.0  // 0-1
    
    // Audio
    master_volume: float = 1.0
    
    // Haptic
    haptics_enabled: bool = true
    haptic_intensity: float = 1.0
    
    function apply_to_profile(profile: JuiceProfile) -> JuiceProfile:
        modified = profile.clone()
        
        modified.shake_trauma *= screenshake_intensity
        
        match flash_effects:
            OFF: modified.flash_duration = 0
            REDUCED: modified.flash_duration *= 0.5
            FULL: pass
        
        modified.particle_count = int(modified.particle_count * particle_density)
        modified.haptic_intensity *= haptic_intensity if haptics_enabled else 0
        
        return modified
```

### Flash Safety

```pseudocode
class FlashSafetyChecker:
    flash_history: Array[FlashEvent] = []
    WINDOW_DURATION: float = 1.0  // 1 second
    MAX_FLASHES_PER_SECOND: int = 3
    SCREEN_COVERAGE_THRESHOLD: float = 0.2  // 20%
    
    function can_flash(coverage: float) -> bool:
        if coverage < SCREEN_COVERAGE_THRESHOLD:
            return true  // Small flashes always OK
        
        // Count recent large flashes
        now = current_time
        recent = flash_history.filter(f => now - f.time < WINDOW_DURATION)
        
        if recent.length >= MAX_FLASHES_PER_SECOND:
            return false
        
        return true
    
    function record_flash(coverage: float):
        flash_history.append(FlashEvent(current_time, coverage))
        // Prune old entries
        flash_history = flash_history.filter(f => current_time - f.time < 2.0)
```

---

## Engine-Specific Patterns

### Unity

```csharp
// ScriptableObject for juice profiles
[CreateAssetMenu(fileName = "JuiceProfile", menuName = "Juice/Profile")]
public class JuiceProfile : ScriptableObject
{
    [Header("Screenshake")]
    public float shakeTrauma = 0.3f;
    public AnimationCurve shakeCurve;
    
    [Header("Hitstop")]
    public float hitstopDuration = 0.08f;
    
    [Header("Visual")]
    public Color flashColor = Color.white;
    public float flashDuration = 0.1f;
    public GameObject particlePrefab;
    
    [Header("Audio")]
    public AudioClip[] impactSounds;
    [Range(0, 0.3f)] public float pitchVariation = 0.15f;
}

// Event channel pattern
[CreateAssetMenu(fileName = "JuiceEvent", menuName = "Juice/Event Channel")]
public class JuiceEventChannel : ScriptableObject
{
    public event Action<JuiceProfile, Vector3> OnJuiceTriggered;
    
    public void Trigger(JuiceProfile profile, Vector3 position)
    {
        OnJuiceTriggered?.Invoke(profile, position);
    }
}
```

### Godot

```gdscript
# Resource for juice profiles
class_name JuiceProfile extends Resource

@export var shake_trauma: float = 0.3
@export var shake_curve: Curve
@export var hitstop_duration: float = 0.08
@export var flash_color: Color = Color.WHITE
@export var flash_duration: float = 0.1
@export var particle_scene: PackedScene
@export var impact_sounds: Array[AudioStream]
@export var pitch_variation: float = 0.15

# Autoload singleton
extends Node

signal juice_triggered(profile: JuiceProfile, position: Vector2)

func trigger(profile: JuiceProfile, position: Vector2) -> void:
    juice_triggered.emit(profile, position)
```

### Unreal (Blueprints + C++)

```cpp
// Data asset
UCLASS(BlueprintType)
class UJuiceProfile : public UDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere, Category = "Screenshake")
    float ShakeTrauma = 0.3f;
    
    UPROPERTY(EditAnywhere, Category = "Screenshake")
    UCurveFloat* ShakeCurve;
    
    UPROPERTY(EditAnywhere, Category = "Hitstop")
    float HitstopDuration = 0.08f;
    
    UPROPERTY(EditAnywhere, Category = "Particles")
    UNiagaraSystem* ParticleSystem;
    
    UPROPERTY(EditAnywhere, Category = "Audio")
    TArray<USoundBase*> ImpactSounds;
};

// Game instance subsystem for global access
UCLASS()
class UJuiceSubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()
public:
    UFUNCTION(BlueprintCallable)
    void TriggerJuice(UJuiceProfile* Profile, FVector Position);
};
```
