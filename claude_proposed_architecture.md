# DELUGE FIRMWARE - PROPOSED NEW ARCHITECTURE

**Document Version**: 1.0
**Date**: 2025-09-30
**Status**: Design Proposal

---

## EXECUTIVE SUMMARY

This document proposes a clean-slate architectural redesign of the Deluge firmware, addressing the critical issues identified in the comprehensive subsystem analysis. The new architecture prioritizes:

1. **Clear Boundaries**: Strict layering with one-way dependencies
2. **Dependency Injection**: No global singletons
3. **Interface Segregation**: Components communicate through interfaces
4. **RAII & Modern C++**: Smart pointers, no manual memory management
5. **Testability**: All components can be unit tested in isolation
6. **Real-Time Safety**: Guaranteed bounded execution times
7. **Single Responsibility**: Each component has one clear purpose

---

## GUIDING PRINCIPLES

### 1. Hexagonal Architecture (Ports & Adapters)
```
┌──────────────────────────────────────────────────────┐
│                  Application Core                     │
│     (Domain Logic - No external dependencies)        │
│                                                       │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Sequencer  │  │  Synthesis   │  │  Effects   │ │
│  │   Engine    │  │   Engine     │  │   Engine   │ │
│  └─────────────┘  └──────────────┘  └────────────┘ │
└──────────────────────────────────────────────────────┘
         ↓  Ports (Interfaces)
┌──────────────────────────────────────────────────────┐
│              Adapters (Infrastructure)                │
│                                                       │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Hardware   │  │  File System │  │    GUI     │ │
│  │   Drivers   │  │   Adapter    │  │  Renderer  │ │
│  └─────────────┘  └──────────────┘  └────────────┘ │
└──────────────────────────────────────────────────────┘
```

### 2. Dependency Rule
**Inner layers never depend on outer layers**

```
Core Domain → Interfaces ← Adapters
```

### 3. No Global State
**All dependencies passed explicitly through constructors**

### 4. Command/Query Separation
- Commands: Modify state, return void or error
- Queries: Return data, never modify state

### 5. Event-Driven Communication
Components communicate through events, not direct calls

---

## PROPOSED PROJECT STRUCTURE

```
deluge-next/
├── CMakeLists.txt
├── README.md
│
├── src/
│   ├── core/                    # Core domain (no external deps)
│   │   ├── types/               # Value types, IDs, enums
│   │   ├── error/               # Error handling utilities
│   │   └── time/                # Time/tempo abstractions
│   │
│   ├── domain/                  # Business logic
│   │   ├── audio/
│   │   │   ├── synthesis/       # Synth engine (pure DSP)
│   │   │   ├── effects/         # Audio effects (pure DSP)
│   │   │   ├── voice/           # Voice management logic
│   │   │   └── mixer/           # Audio mixing logic
│   │   ├── sequencer/
│   │   │   ├── clip/            # Clip logic
│   │   │   ├── song/            # Song structure
│   │   │   ├── timeline/        # Playback timing
│   │   │   └── pattern/         # Pattern/note logic
│   │   ├── midi/
│   │   │   ├── routing/         # MIDI routing logic
│   │   │   ├── mpe/             # MPE handling
│   │   │   └── learn/           # MIDI learn
│   │   └── modulation/
│   │       ├── lfo/             # LFO algorithms
│   │       ├── envelope/        # Envelope generators
│   │       └── matrix/          # Modulation routing
│   │
│   ├── application/             # Application services (orchestration)
│   │   ├── audio_engine/        # Audio engine coordinator
│   │   ├── playback_service/    # Playback coordinator
│   │   ├── midi_service/        # MIDI service
│   │   ├── storage_service/     # File operations service
│   │   └── ui_coordinator/      # UI coordination
│   │
│   ├── interfaces/              # Port definitions (pure virtual)
│   │   ├── audio/
│   │   │   ├── i_audio_output.hpp
│   │   │   ├── i_audio_renderer.hpp
│   │   │   └── i_sample_provider.hpp
│   │   ├── storage/
│   │   │   ├── i_file_system.hpp
│   │   │   ├── i_song_repository.hpp
│   │   │   └── i_sample_loader.hpp
│   │   ├── midi/
│   │   │   ├── i_midi_port.hpp
│   │   │   ├── i_midi_device.hpp
│   │   │   └── i_midi_router.hpp
│   │   ├── ui/
│   │   │   ├── i_display.hpp
│   │   │   ├── i_input_handler.hpp
│   │   │   └── i_view_renderer.hpp
│   │   ├── memory/
│   │   │   ├── i_allocator.hpp
│   │   │   └── i_pool.hpp
│   │   └── system/
│   │       ├── i_clock.hpp
│   │       └── i_event_queue.hpp
│   │
│   ├── infrastructure/          # Adapters (concrete implementations)
│   │   ├── hal/                 # Hardware abstraction layer
│   │   │   ├── rza1/            # RZ/A1 specific drivers
│   │   │   ├── audio_codec/     # Codec driver
│   │   │   ├── usb/             # USB driver
│   │   │   └── spi_flash/       # Flash memory
│   │   ├── storage/
│   │   │   ├── fatfs_adapter/   # FatFS wrapper
│   │   │   ├── xml_serializer/  # XML serialization
│   │   │   └── sample_cache/    # Sample caching
│   │   ├── midi/
│   │   │   ├── serial_midi/     # DIN MIDI driver
│   │   │   ├── usb_midi/        # USB MIDI driver
│   │   │   └── midi_clock/      # Clock handling
│   │   ├── ui/
│   │   │   ├── led_matrix/      # LED matrix driver
│   │   │   ├── oled_display/    # OLED driver
│   │   │   ├── button_scanner/  # Button scanning
│   │   │   └── encoder_reader/  # Encoder reading
│   │   ├── memory/
│   │   │   ├── region_allocator/
│   │   │   ├── pool_allocator/
│   │   │   └── cache_manager/
│   │   └── system/
│   │       ├── timer/           # Hardware timers
│   │       └── irq/             # Interrupt management
│   │
│   ├── presentation/            # UI/Presentation layer
│   │   ├── views/               # View implementations
│   │   ├── controllers/         # View controllers
│   │   ├── view_models/         # View models (state)
│   │   └── renderers/           # Rendering logic
│   │
│   └── main.cpp                 # Application entry point
│
├── test/
│   ├── unit/                    # Unit tests (pure logic)
│   ├── integration/             # Integration tests
│   ├── mocks/                   # Mock implementations
│   └── fixtures/                # Test fixtures
│
└── tools/
    ├── simulator/               # Desktop simulator
    └── profiler/                # Performance profiler
```

---

## DETAILED COMPONENT DESIGN

### 1. AUDIO ENGINE

#### Current Problems
- Global voice pool
- Tight Voice↔Sound coupling
- Unclear ownership
- Voice stealing during allocation

#### Proposed Design

**Interfaces** (`interfaces/audio/`):
```cpp
// i_audio_renderer.hpp
class IAudioRenderer {
public:
    virtual ~IAudioRenderer() = default;
    virtual void renderBlock(AudioBuffer& buffer, size_t frames) = 0;
    virtual void noteOn(VoiceId voice, Note note, Velocity vel) = 0;
    virtual void noteOff(VoiceId voice) = 0;
};

// i_voice_allocator.hpp
class IVoiceAllocator {
public:
    virtual ~IVoiceAllocator() = default;
    virtual std::optional<VoiceId> allocate(InstrumentId instrument) = 0;
    virtual void release(VoiceId voice) = 0;
    virtual VoiceStats getStats() const = 0;
};

// i_sample_provider.hpp
class ISampleProvider {
public:
    virtual ~ISampleProvider() = default;
    virtual std::expected<SampleData, Error> loadSample(SampleId id) = 0;
    virtual void prefetch(SampleId id) = 0;
};
```

**Implementation** (`domain/audio/`):
```cpp
// Audio engine owns all audio objects, dependency injected
class AudioEngine final : public IAudioRenderer {
public:
    AudioEngine(std::unique_ptr<IVoiceAllocator> voice_alloc,
                std::unique_ptr<ISampleProvider> sample_provider,
                std::unique_ptr<IMemoryPool> voice_pool,
                AudioEngineConfig config);

    void renderBlock(AudioBuffer& buffer, size_t frames) override;
    void noteOn(VoiceId voice, Note note, Velocity vel) override;
    void noteOff(VoiceId voice) override;

private:
    // Owned dependencies (no globals!)
    std::unique_ptr<IVoiceAllocator> voice_allocator_;
    std::unique_ptr<ISampleProvider> sample_provider_;
    std::unique_ptr<IMemoryPool> voice_pool_;
    std::vector<std::unique_ptr<Voice>> voices_;
    AudioEngineConfig config_;
};
```

**Key Improvements**:
- ✅ No global state
- ✅ Clear ownership (AudioEngine owns voices)
- ✅ Dependency injection (testable)
- ✅ Interface-based (mockable)
- ✅ RAII (automatic cleanup)

---

### 2. SEQUENCER/PLAYBACK

#### Current Problems
- Global `playbackHandler`, `currentSong`, `currentPlaybackMode`
- God object (3,219 lines)
- Deep call chains (8 levels)
- Temporal coupling

#### Proposed Design

**Interfaces** (`interfaces/sequencer/`):
```cpp
// i_timeline.hpp
class ITimeline {
public:
    virtual ~ITimeline() = default;
    virtual void tick(Ticks amount) = 0;
    virtual TimePosition getCurrentPosition() const = 0;
    virtual void setPosition(TimePosition pos) = 0;
};

// i_clock_source.hpp
class IClockSource {
public:
    virtual ~IClockSource() = default;
    virtual Tempo getCurrentTempo() const = 0;
    virtual void setTempo(Tempo tempo) = 0;
    virtual bool isRunning() const = 0;
};

// i_event_scheduler.hpp
class IEventScheduler {
public:
    virtual ~IEventScheduler() = default;
    virtual void scheduleNote(TimePosition when, NoteEvent event) = 0;
    virtual void scheduleTransport(TimePosition when, TransportEvent event) = 0;
    virtual std::vector<ScheduledEvent> getEventsAt(TimePosition pos) = 0;
};
```

**Implementation** (`domain/sequencer/`):
```cpp
// Separate concerns into focused classes
class PlaybackEngine {
public:
    PlaybackEngine(std::unique_ptr<IClockSource> clock,
                   std::unique_ptr<IEventScheduler> scheduler);

    void start();
    void stop();
    void tick();

private:
    std::unique_ptr<IClockSource> clock_;
    std::unique_ptr<IEventScheduler> scheduler_;
};

class ClockCoordinator {
public:
    ClockCoordinator(std::unique_ptr<IClockSource> internal_clock,
                     std::unique_ptr<IClockSource> external_clock);

    void selectSource(ClockSource source);
    Tempo getCurrentTempo() const;

private:
    std::unique_ptr<IClockSource> internal_;
    std::unique_ptr<IClockSource> external_;
    ClockSource active_source_;
};

class TempoCalculator {
public:
    static Tempo calculateFromInterval(TimeDuration interval);
    static TimeDuration intervalFromTempo(Tempo tempo);
    static void applySwing(SwingAmount swing, TimePosition& pos);
};
```

**Key Improvements**:
- ✅ Single Responsibility (each class one purpose)
- ✅ No temporal coupling (clear interfaces)
- ✅ Testable (can mock clock, scheduler)
- ✅ No deep call chains (event-based)

---

### 3. MIDI SYSTEM

#### Current Problems
- Global `midiEngine`
- 10+ level call chains
- ISR-unsafe operations
- Boolean locks (not atomic)

#### Proposed Design

**Interfaces** (`interfaces/midi/`):
```cpp
// i_midi_port.hpp
class IMidiPort {
public:
    virtual ~IMidiPort() = default;
    virtual void send(MidiMessage msg) = 0;
    virtual std::optional<MidiMessage> receive() = 0;
};

// i_midi_router.hpp
class IMidiRouter {
public:
    virtual ~IMidiRouter() = default;
    virtual void routeMessage(MidiMessage msg, PortId source) = 0;
    virtual void addRoute(PortId from, PortId to, MidiFilter filter) = 0;
};
```

**Implementation** (`domain/midi/`):
```cpp
class MidiEngine {
public:
    MidiEngine(std::vector<std::unique_ptr<IMidiPort>> ports,
               std::unique_ptr<IMidiRouter> router);

    void processIncoming();  // Called from main loop
    void send(MidiMessage msg, PortId port);

private:
    std::vector<std::unique_ptr<IMidiPort>> ports_;
    std::unique_ptr<IMidiRouter> router_;

    // Lock-free ring buffer for ISR → main thread
    LockFreeRingBuffer<MidiMessage, 256> incoming_buffer_;
};

// Hardware adapter
class SerialMidiPort final : public IMidiPort {
public:
    SerialMidiPort(IUartDriver* uart);

    void send(MidiMessage msg) override;
    std::optional<MidiMessage> receive() override;

    // Called from ISR
    void onByteReceived(uint8_t byte);

private:
    IUartDriver* uart_;
    LockFreeRingBuffer<uint8_t, 64> rx_buffer_;  // ISR writes here
    MidiParser parser_;
};
```

**Key Improvements**:
- ✅ ISR-safe (lock-free buffers)
- ✅ No global state
- ✅ Clear separation (domain vs. hardware)
- ✅ Testable (mock ports)

---

### 4. STORAGE/FILE I/O

#### Current Problems
- Blocking audio thread
- Single global file handle
- No transactions
- Manual reference counting

#### Proposed Design

**Interfaces** (`interfaces/storage/`):
```cpp
// i_file_system.hpp
class IFileSystem {
public:
    virtual ~IFileSystem() = default;
    virtual std::expected<FileHandle, Error> open(Path path, FileMode mode) = 0;
    virtual std::expected<size_t, Error> read(FileHandle handle, std::span<uint8_t> buffer) = 0;
    virtual std::expected<void, Error> write(FileHandle handle, std::span<const uint8_t> data) = 0;
    virtual void close(FileHandle handle) = 0;
};

// i_song_repository.hpp
class ISongRepository {
public:
    virtual ~ISongRepository() = default;
    virtual std::expected<Song, Error> load(SongId id) = 0;
    virtual std::expected<void, Error> save(const Song& song) = 0;
    virtual std::vector<SongInfo> list() = 0;
};

// i_sample_cache.hpp
class ISampleCache {
public:
    virtual ~ISampleCache() = default;
    virtual std::shared_ptr<SampleData> get(SampleId id) = 0;
    virtual void preload(SampleId id) = 0;
    virtual void evict(SampleId id) = 0;
};
```

**Implementation** (`application/storage_service/`):
```cpp
class StorageService {
public:
    StorageService(std::unique_ptr<IFileSystem> fs,
                   std::unique_ptr<ISongRepository> song_repo,
                   std::unique_ptr<ISampleCache> sample_cache);

    // Async API - never blocks
    std::future<std::expected<Song, Error>> loadSongAsync(SongId id);
    std::future<std::expected<void, Error>> saveSongAsync(const Song& song);

    // Sample access - returns cached or schedules load
    std::shared_ptr<SampleData> getSample(SampleId id);

private:
    std::unique_ptr<IFileSystem> fs_;
    std::unique_ptr<ISongRepository> song_repo_;
    std::unique_ptr<ISampleCache> sample_cache_;

    // Worker thread for I/O
    std::thread io_thread_;
    LockFreeQueue<IORequest> io_queue_;
};

// Transactional wrapper
class TransactionalFile {
public:
    TransactionalFile(IFileSystem* fs, Path path);

    void write(std::span<const uint8_t> data);
    std::expected<void, Error> commit();  // Atomic rename
    void rollback();  // Delete temp file

private:
    IFileSystem* fs_;
    Path final_path_;
    Path temp_path_;
};
```

**Key Improvements**:
- ✅ Async I/O (never blocks audio)
- ✅ Multiple open files
- ✅ Transactional writes
- ✅ Smart pointers (no manual refcount)

---

### 5. GUI/VIEWS

#### Current Problems
- Global view singletons
- 40+ global UI modes
- Tight model coupling
- Complex input routing

#### Proposed Design

**Interfaces** (`interfaces/ui/`):
```cpp
// i_view.hpp
class IView {
public:
    virtual ~IView() = default;
    virtual void render(IDisplayContext& display) = 0;
    virtual InputResult handleInput(InputEvent event) = 0;
    virtual void onActivate() = 0;
    virtual void onDeactivate() = 0;
};

// i_view_model.hpp
class IViewModel {
public:
    virtual ~IViewModel() = default;
    virtual void update() = 0;  // Update from model
    virtual void observeModel(IModelObserver* observer) = 0;
};
```

**Implementation** (`presentation/`):
```cpp
// State machine for UI modes
enum class UIState {
    Idle,
    NoteEntry,
    MidiLearn,
    SaveDialog,
    // ... others
};

class UIStateMachine {
public:
    void transition(UIState new_state);
    UIState currentState() const { return current_; }
    bool canTransition(UIState target) const;

private:
    UIState current_{UIState::Idle};
    std::map<UIState, std::set<UIState>> valid_transitions_;
};

// View manager (NOT a singleton!)
class ViewManager {
public:
    ViewManager(std::unique_ptr<IDisplayContext> display,
                std::unique_ptr<IInputRouter> input);

    void pushView(std::unique_ptr<IView> view);
    void popView();
    void replaceView(std::unique_ptr<IView> view);

    void render();
    void handleInput(InputEvent event);

private:
    std::unique_ptr<IDisplayContext> display_;
    std::unique_ptr<IInputRouter> input_;
    std::vector<std::unique_ptr<IView>> view_stack_;
    UIStateMachine state_machine_;
};

// Example view (NOT a singleton!)
class InstrumentClipView final : public IView {
public:
    InstrumentClipView(ClipViewModel& view_model);

    void render(IDisplayContext& display) override;
    InputResult handleInput(InputEvent event) override;

private:
    ClipViewModel& view_model_;  // Reference, not owned
    // No access to currentSong - get data from view model
};
```

**Key Improvements**:
- ✅ No global views (passed as dependencies)
- ✅ State machine (clear transitions)
- ✅ MVVM pattern (views don't access model)
- ✅ Testable (mock display, input)

---

### 6. MEMORY MANAGEMENT

#### Current Problems
- Global allocator
- Unbounded allocation time
- Fragmentation
- No leak detection
- Not thread-safe

#### Proposed Design

**Interfaces** (`interfaces/memory/`):
```cpp
// i_allocator.hpp
class IAllocator {
public:
    virtual ~IAllocator() = default;
    virtual void* allocate(size_t bytes, size_t alignment) = 0;
    virtual void deallocate(void* ptr) = 0;
    virtual AllocationStats getStats() const = 0;
};

// i_pool.hpp
template<typename T>
class IPool {
public:
    virtual ~IPool() = default;
    virtual T* acquire() = 0;
    virtual void release(T* object) = 0;
    virtual size_t available() const = 0;
};
```

**Implementation** (`infrastructure/memory/`):
```cpp
// Real-time safe allocator
class RTSafeAllocator final : public IAllocator {
public:
    RTSafeAllocator(void* memory, size_t size);

    void* allocate(size_t bytes, size_t alignment) override;
    void deallocate(void* ptr) override;

    // Guaranteed O(1) or returns nullptr
    void* tryAllocate(size_t bytes, TimeBudget budget);

private:
    // Fixed-size bins for O(1) allocation
    std::array<FreeList, 16> bins_;
};

// Object pool (RAII wrapper)
template<typename T>
class ObjectPool final : public IPool<T> {
public:
    explicit ObjectPool(size_t capacity);

    std::unique_ptr<T, PoolDeleter<T>> acquire();  // RAII!
    void release(T* object) override;

private:
    std::vector<std::unique_ptr<T>> pool_;
    std::queue<T*> available_;
};

// Smart pointer with custom deleter
template<typename T>
using PoolPtr = std::unique_ptr<T, PoolDeleter<T>>;

// Usage:
PoolPtr<Voice> voice = voice_pool->acquire();
// Automatically returned to pool when out of scope!
```

**Key Improvements**:
- ✅ Bounded allocation time (O(1) bins)
- ✅ RAII (smart pointers)
- ✅ No manual refcounting
- ✅ Thread-safe (lock-free for common case)
- ✅ Leak detection (track alloc/free balance)

---

### 7. MODULATION SYSTEM

#### Current Problems
- `offsetof` undefined behavior
- Padding bug workaround
- Magic numbers
- Tight Sound/Voice coupling

#### Proposed Design

**Interfaces** (`interfaces/modulation/`):
```cpp
// i_modulation_matrix.hpp
class IModulationMatrix {
public:
    virtual ~IModulationMatrix() = default;
    virtual void setRouting(ModSource src, ModDest dest, Amount amount) = 0;
    virtual Amount getModulation(ModDest dest) const = 0;
    virtual void updateSources(const SourceValues& sources) = 0;
};

// i_parameter.hpp
class IParameter {
public:
    virtual ~IParameter() = default;
    virtual void setValue(ParamValue value) = 0;
    virtual ParamValue getValue() const = 0;
    virtual void applyModulation(Amount mod) = 0;
};
```

**Implementation** (`domain/modulation/`):
```cpp
// Type-safe parameter value
struct ParamValue {
    int32_t raw;  // Internal representation

    static ParamValue fromNormalized(float norm);  // 0.0 to 1.0
    float toNormalized() const;

    static constexpr ParamValue neutral() { return {NEUTRAL_VALUE}; }

private:
    static constexpr int32_t NEUTRAL_VALUE = 536870912;  // Documented!
};

// Parameter with modulation
class ModulatableParameter final : public IParameter {
public:
    ModulatableParameter(ParamValue initial, ParamRange range);

    void setValue(ParamValue value) override;
    ParamValue getValue() const override;
    void applyModulation(Amount mod) override;

private:
    ParamValue base_value_;
    Amount current_mod_{0};
    ParamRange range_;
};

// Modulation matrix (no offsetof!)
class ModulationMatrix final : public IModulationMatrix {
public:
    void setRouting(ModSource src, ModDest dest, Amount amount) override;
    Amount getModulation(ModDest dest) const override;
    void updateSources(const SourceValues& sources) override;

private:
    // Store by value, not offset calculation
    std::array<Amount, MAX_DESTINATIONS> destination_values_;
    std::vector<Routing> routings_;  // Sparse storage
};
```

**Key Improvements**:
- ✅ No `offsetof` (store values directly)
- ✅ Type-safe (ParamValue wrapper)
- ✅ Documented constants
- ✅ No memory layout dependency

---

## DEPENDENCY INJECTION EXAMPLE

**Main Application Setup** (`main.cpp`):
```cpp
int main() {
    // 1. Create hardware adapters
    auto uart = std::make_unique<RZA1UartDriver>(UART_CONFIG);
    auto spi_flash = std::make_unique<RZA1SpiFlashDriver>(FLASH_CONFIG);
    auto audio_codec = std::make_unique<RZA1AudioCodecDriver>(CODEC_CONFIG);

    // 2. Create infrastructure services
    auto file_system = std::make_unique<FatFsAdapter>(spi_flash.get());
    auto midi_port = std::make_unique<SerialMidiPort>(uart.get());
    auto display = std::make_unique<OledDisplayAdapter>(/* ... */);

    // 3. Create domain services
    auto voice_allocator = std::make_unique<VoiceAllocator>(MAX_VOICES);
    auto sample_cache = std::make_unique<SampleCache>(file_system.get(), CACHE_SIZE);
    auto clock_source = std::make_unique<InternalClock>(SAMPLE_RATE);

    // 4. Create application services
    auto audio_engine = std::make_unique<AudioEngine>(
        std::move(voice_allocator),
        sample_cache.get(),
        AUDIO_CONFIG
    );

    auto playback_engine = std::make_unique<PlaybackEngine>(
        std::move(clock_source),
        audio_engine.get()
    );

    auto midi_engine = std::make_unique<MidiEngine>(
        std::vector{std::move(midi_port)},
        playback_engine.get()
    );

    auto storage_service = std::make_unique<StorageService>(
        std::move(file_system),
        sample_cache.get()
    );

    // 5. Create UI
    auto view_manager = std::make_unique<ViewManager>(
        std::move(display),
        /* input */
    );

    // 6. Create application coordinator
    Application app{
        std::move(audio_engine),
        std::move(playback_engine),
        std::move(midi_engine),
        std::move(storage_service),
        std::move(view_manager)
    };

    // 7. Run main loop
    app.run();

    return 0;
}
```

**Key Benefits**:
- ✅ Explicit dependencies (visible in main())
- ✅ No hidden initialization order
- ✅ Easy to swap implementations
- ✅ Testable (inject mocks)

---

## TESTING STRATEGY

### Unit Tests (Pure Logic)
```cpp
TEST(VoiceAllocatorTest, AllocatesVoicesRoundRobin) {
    // No hardware, no globals!
    VoiceAllocator allocator(4);

    auto v1 = allocator.allocate(InstrumentId{1});
    auto v2 = allocator.allocate(InstrumentId{1});
    auto v3 = allocator.allocate(InstrumentId{1});
    auto v4 = allocator.allocate(InstrumentId{1});
    auto v5 = allocator.allocate(InstrumentId{1});  // Should steal oldest

    EXPECT_TRUE(v1.has_value());
    EXPECT_TRUE(v5.has_value());
    EXPECT_EQ(v1.value(), v5.value());  // Stole first voice
}
```

### Integration Tests (With Mocks)
```cpp
TEST(AudioEngineTest, RendersVoicesCorrectly) {
    auto mock_allocator = std::make_unique<MockVoiceAllocator>();
    auto mock_samples = std::make_unique<MockSampleProvider>();

    EXPECT_CALL(*mock_samples, loadSample(_))
        .WillOnce(Return(test_sample_data));

    AudioEngine engine(
        std::move(mock_allocator),
        std::move(mock_samples),
        DEFAULT_CONFIG
    );

    AudioBuffer buffer(BUFFER_SIZE);
    engine.renderBlock(buffer, BUFFER_SIZE);

    // Verify buffer contents
}
```

### Hardware Tests (On Device)
```cpp
TEST_ON_DEVICE(RZA1AudioCodecTest, OutputsSineWave) {
    RZA1AudioCodecDriver codec(CODEC_CONFIG);
    codec.initialize();

    // Generate sine wave
    std::array<int16_t, 1024> sine_wave = generateSineWave(440.0f);

    codec.write(sine_wave);

    // Verify with oscilloscope or ADC loopback
}
```

---

## MIGRATION STRATEGY

### Phase 1: Foundation
1. Set up new project structure
2. Define core interfaces
3. Port hardware drivers to adapters
4. Create mock implementations
5. Build skeleton application

**Deliverable**: Boots, displays UI, no audio yet

### Phase 2: Audio Core
1. Port DSP algorithms (pure functions)
2. Implement new voice management
3. Port synthesis engine
4. Port effects
5. Test with simple sounds

**Deliverable**: Plays sine waves, basic synth

### Phase 3: Sequencer
1. Port timing/clock system
2. Port clip/pattern logic
3. Port playback engine
4. Test with simple sequences

**Deliverable**: Plays back sequences

### Phase 4: MIDI
1. Port MIDI routing
2. Port MIDI devices
3. Port MPE support
4. Test with MIDI controllers

**Deliverable**: Full MIDI support

### Phase 5: Storage
1. Port XML serialization
2. Port sample loading
3. Port cluster system
4. Test song load/save

**Deliverable**: Loads/saves songs

### Phase 6: Full UI
1. Port all views
2. Port menu system
3. Port LED rendering
4. Test all workflows

**Deliverable**: Complete UI

### Phase 7: Advanced Features
1. Port DX7 synth
2. Port audio clip recording
3. Port automation
4. Port all effects

**Deliverable**: Feature parity

### Phase 8: Optimization & Polish
1. Profile and optimize
2. Fix bugs
3. Add missing features
4. Documentation

**Deliverable**: Production-ready firmware

---

## RISK MITIGATION

### Technical Risks
1. **Performance Regression**: Mitigate with continuous profiling
2. **Memory Overhead**: Careful design of smart pointers, custom allocators
3. **Real-Time Violations**: Strict time budgets, profiling tools
4. **Bug Introduction**: Comprehensive test suite, gradual rollout

### Process Risks
1. **Scope Creep**: Strict phase boundaries, no new features during port
2. **Burnout**: Work in focused sprints, celebrate milestones
3. **Community Fragmentation**: Maintain compatibility layer, gradual transition

---

## SUCCESS CRITERIA

### Code Quality
- ✅ Zero global mutable state
- ✅ 100% of domain logic unit tested
- ✅ All interfaces documented
- ✅ Static analysis passes (clang-tidy, cppcheck)
- ✅ Memory leak detection passes

### Performance
- ✅ Audio rendering <80% of available time
- ✅ Voice allocation <100μs
- ✅ MIDI latency <5ms
- ✅ UI response <50ms

### Compatibility
- ✅ Loads all existing songs
- ✅ Sounds identical (within 0.1% THD)
- ✅ All workflows supported

---

## CONCLUSION

This proposed architecture addresses all critical issues in the current Deluge firmware:

**Current**: Global state, tight coupling, unclear responsibilities, untestable
**Proposed**: Dependency injection, clear interfaces, single responsibility, fully testable

**The migration is ambitious but achievable through systematic, phased approach.**

Each phase delivers working firmware, allowing validation and iteration.

---

*End of Architecture Proposal*
*Next Steps: Review, refine, begin Phase 1 implementation*
