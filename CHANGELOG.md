# Changelog

## Unreleased

- `device-envoy-core`: drop the unused `profont` and `static_cell`
  dependencies, and make `portable-atomic` optional, enabled by the `wifi`
  feature that uses it. Flagged by Cargo's `unused_dependencies` lint in Rust
  1.100.
- `wifi_auto`: the captive portal form keeps non-ASCII characters in the SSID,
  password and custom fields (`Café` used to arrive as `Caf`), and a field
  that is too long is rejected instead of panicking. Decoding now uses the
  `nostd-urlencoded` crate.

## 0.3.1

Core, RP, ESP, and the `device-envoy` landing crate move together to 0.3.1.
Documentation only; no API or behavior changes.

- New tagline: "Easier Rust applications for ESP32 and Pico." READMEs (and so
  the docs.rs front pages) and crates.io descriptions now say what you can
  build instead of defining device abstractions.
- Add "Try it" links to the browser-run Cheap Yellow Display app and the
  starter templates, and move the animated LED strip example near the top of
  the workspace README.
- Build fixes for Rust 1.100: drop the `homepage` manifest field, now flagged
  as redundant with `repository`, and avoid a new `unreachable_code` error in
  the RP `led4_example1_trait` example.

## 0.3.0

Core, RP, and ESP move together to 0.3.0 for the breaking audio clip API change.

To migrate explicit clip types, replace `PcmClipBuf<R, N>` with `PcmClip<R, N>`
and `AdpcmClipBuf<R, N>` with `AdpcmClip<R, N>`. For heterogeneous playback,
use `&'static dyn Playable<R>` instead of references to unsized clip types.
Clip macros and `play(...)` usage stay the same.

- Breaking change: remove `PcmClipBuf`, `AdpcmClipBuf`, and the unsized clip
  types. `PcmClip<R, N>` and `AdpcmClip<R, N>` are now the sized clip types,
  with their lengths expressed as const generics. Clip data and metadata
  accessors are now `const fn`.
- Remove hidden plumbing re-exports: `led_strip::Command` and
  `led2d::Led2dStripAdapter` from RP and ESP, and `led_strip::LedStripCommandSignal`
  from ESP. RP retains its signal re-export for downstream macro expansions;
  both platforms retain the adapter aliases their panel macros use.
- Remove the hidden `led_strip::apply_correction` public re-export from
  `device-envoy-rp` and `device-envoy-esp`. Platform device tasks still apply
  their compile-time correction tables automatically.
- Add RP `led_strip_gamma` and `led_strip_linear` examples comparing an
  eight-step brightness wedge and full white with and without gamma and a current budget.

## 0.2.6

All three crates move to 0.2.6.

- `pcm_clip!` and `adpcm_clip!` now include each input file exactly once and
  reuse its immutable bytes for sample counts, WAV metadata, and decoding.
  Separate compile-time passes can no longer observe different file contents
  if an asset changes during compilation. Macro syntax, supported formats,
  compile-time processing, and runtime behavior are unchanged.
- Regression tests check inclusion counts and compile-time clip construction
  with default sample rates, explicit rates, resampling, and conditional
  declarations. Three RP2040 release audio examples have unchanged text, data,
  and BSS sizes before and after the fix.

## 0.2.5 (`device-envoy-core` only)

- The browser CYD shell (`www/cyd-simulator.js`) takes two new optional `app`
  settings, so pages outside the Linkage Blaze gallery can use it unmodified:
  `galleryUrl: null` removes the "Gallery" chip and link, and `repoUrl` sets
  the "GitHub repo" link (`null` removes it). The defaults are unchanged. The
  shell's `app` settings are now listed in a comment above
  `mountCydSimulator`. `device-envoy-rp` and `device-envoy-esp` stay at 0.2.4.

## 0.2.4

All three crates move to 0.2.4. The git tags `v0.2.2` and `v0.2.3` marked
browser-simulator snapshots used by Linkage Blaze; they were never published to
crates.io, so this release skips those numbers.

Browser CYD simulator (`device-envoy-core`, `wasm` feature):

- Phone layout: on a small screen the simulated CYD fills the space between the
  corner chips, and two-finger pinch zoom works, with a button to reset it.
- A time chosen with the clock control keeps running from that time instead of
  freezing. **Live** still returns to browser time.
- The "Wi-Fi connection is simulated in the browser" notice shown after BOOT
  fades after a few seconds instead of staying forever.

Documentation:

- The LED current-limit and gamma docs now say the lookup table is built at
  compile time (not at device initialization) and that applying it costs one
  table lookup per color channel.
- The `device-envoy-rp` docs.rs build uses only the Pico 1 target.

## 0.2.1 (`device-envoy-rp` only)

- Fix the docs.rs build of `device-envoy-rp` 0.2.0. Current nightly rustdoc
  reports four doc links as redundant, and the crate denies warnings. Only the
  documentation changed; `device-envoy-core` and `device-envoy-esp` stay at
  0.2.0.

## 0.2.0

Every declaration macro is now defined by a
[`macro-schema`](https://crates.io/crates/macro-schema) schema instead of a
hand-written `macro_rules!` parser. The macros report unknown, duplicate,
missing, and wrong-kind fields at the caller's tokens; their syntax and field
tables in the docs are generated from the schema; and every declared item gets
a generated configuration table. This release is a clean break: the 0.1 syntax
is not accepted.

Syntax changes:

- Shared group fields go inside the group's braces, and members are written
  `Name { ... }` rather than `Name: { ... }`. This affects `led_strips!`,
  `irs!`, `ir_keplers!`, `ir_mappings!`, `i2cs!`, and `lcd_text!`:

  ```rust,ignore
  // 0.1
  led_strips! {
      pio: PIO0,
      pub LedStrips {
          Strip0: { pin: PIN_2, len: 8, max_current: Current::Milliamps(250) },
      }
  }

  // 0.2
  led_strips! {
      pub LedStrips {
          pio: PIO0,

          Strip0 { pin: PIN_2, len: 8, max_current: Current::Milliamps(250) },
      }
  }
  ```

- Fields may be written in any order, a trailing comma is always optional, and
  every declaration and member accepts attributes.
- Every declaration accepts a visibility. Members inherit their group's
  visibility. ESP `servo!`, ESP `servo_player!`, and the IR groups were always
  `pub`; they now follow the visibility you write.
- RP `servo!` declares a named type, like ESP `servo!`. The PWM slice is passed
  to `new`, and the `ServoPwmSlice` bound checks that it is the pin's slice. The
  `slice`, `channel`, `odd`, and `even` fields are gone:

  ```rust,ignore
  // 0.1
  let mut servo = servo! { pin: p.PIN_11, slice: p.PWM_SLICE5 };

  // 0.2
  servo! { Servo11 { pin: PIN_11 } }
  let servo = Servo11::new(p.PIN_11, p.PWM_SLICE5);
  ```

- `pcm_clip!` accepts only `source_sample_rate_hz`; the `sample_rate_hz` alias
  is gone.
- ESP `led2d!` no longer takes `len`; the LED count comes from `led_layout`, as
  on RP.
- ESP `led_strip!` and `led2d!` name their output engine with a type:
  `engine: Spi` or `engine: Rmt` (from `device_envoy_esp::led_strip`) instead
  of `engine: Engine::Spi`. `Engine` is gone. Naming `Rmt` on a chip without
  an RMT peripheral is a compile error that says so.
- ESP `init_and_start!` takes only the peripherals binding:
  `init_and_start!(p);`. Create shared peripherals with functions, so you
  choose how to handle errors: `let rmt80 = device_envoy_esp::new_rmt80(p.RMT)?;`
  (add `.into_async()` for async devices) and
  `let ledc = device_envoy_esp::new_ledc(p.LEDC);`. The `rmt80:`, `mode:`, and
  `ledc:` options and the `rmt_mode` module are gone, and the macro no longer
  panics if RMT setup fails.
- In `led_strips!`, `max_frames` for a panel is set on the member rather than
  inside its `led2d` block.
- `pio_split!` has been removed.

API changes (RP and ESP now generate the same API):

- `led!` and `led2d!` constructors return `&'static Self`, like every other
  device. Core implements each device trait for `&T`, so code generic over a
  trait (`impl Led2d`, `impl LedStrip`, ...) accepts these handles.
- A panel implements only `Led2d`. Its strip is reached through `strip()`,
  which returns the underlying strip (it implements `LedStrip`). On RP,
  `led_strips!` panel members also return `&'static` panels.
- ESP `servo_player!` matches RP: `new` returns `&'static Self`, and the
  declared type implements `Servo` and `ServoPlayer`.
- `servo!`'s declared type is the servo: it implements `Servo`, and `new`
  returns `&'static Self` (RP) or `Result<&'static Self>` (ESP) instead of the
  runtime `ServoRp`/`ServoEsp`.
- RP `ServoPwmSlice` (replacing the hidden `ServoPwmPin`) and `WifiPio` are
  documented and sealed. A wrong slice reports "`PWM_SLICE4` is not the PWM
  slice for `PIN_11`" with a note on how to find a pin's slice.
- Constructor arguments go from most specific to least: the device's own pins,
  then its peripherals or channels, then its configuration data (such as
  `on_level` or an IR `button_map`), then shared resources, then the spawner.
  Group constructors take each member's arguments first and the shared
  resource last:

  ```rust,ignore
  // 0.1
  let (strip0, strip1) = LedStrips::new(p.PIO0, p.PIN_2, p.DMA_CH0, p.PIN_3, p.DMA_CH1, spawner)?;
  let lcd = Lcd::new(p.I2C0, p.PIN_4, p.PIN_5, spawner)?;
  let servo = Servo11::new(&ledc, p.GPIO11)?; // ESP
  let ir = IrMapping15::new(p.PIN_15, p.PIO0, &REMOTE_KEYS_MAP, spawner)?; // RP

  // 0.2
  let (strip0, strip1) = LedStrips::new(p.PIN_2, p.DMA_CH0, p.PIN_3, p.DMA_CH1, p.PIO0, spawner)?;
  let lcd = Lcd::new(p.PIN_4, p.PIN_5, p.I2C0, spawner)?;
  let servo = Servo11::new(p.GPIO11, &ledc)?; // ESP
  let ir = IrMapping15::new(p.PIN_15, &REMOTE_KEYS_MAP, p.PIO0, spawner)?; // RP
  ```

  RFID readers follow the same rule: their pins come before the SPI peripheral
  (and, on RP, its DMA channels):

  ```rust,ignore
  // 0.1
  RfidEsp::new(&RFID_STATIC, p.SPI2, sck, mosi, miso, cs, rst, spawner).await?;
  RfidRp::new_spi0(&RFID_STATIC, p.SPI0, sck, mosi, miso, p.DMA_CH0, p.DMA_CH1, cs, rst, spawner).await?;

  // 0.2
  RfidEsp::new(&RFID_STATIC, sck, mosi, miso, cs, rst, p.SPI2, spawner).await?;
  RfidRp::new_spi0(&RFID_STATIC, sck, mosi, miso, cs, rst, p.SPI0, p.DMA_CH0, p.DMA_CH1, spawner).await?;
  ```

  Schema fields are documented in the same order; you may still write them in
  any order.
- RP `led!`, `lcd_text!`, and `i2cs!` accept `impl Into<Peri<'static, _>>`,
  like the other RP macros.
- ESP `button_watch!`'s constructor parameter is named `pin`.
- ESP `led_strip!` and `led2d!` document `engine` as a defaulted field ("RMT
  where the chip has it, otherwise SPI").
- ESP `led_strip!`'s `reset_us` is a defaulted field, shown as "`60` (SPI only)".
  The `Rmt` engine ignores it; naming it on an `Rmt` strip is no longer an
  error.
- ESP `COMBO_TABLE` and `servo!`'s generated static struct are private.
- IR receivers (`ir!`, `ir_mapping!`, `ir_kepler!`, and their groups) return
  `&'static mut Self`, and `Ir`, `IrMapping`, `IrKepler`, and `Rfid` wait with
  `&mut self`, as `Button` does. Each event goes to exactly one waiting task, so
  the types now let only one task wait on a receiver; two tasks sharing one used
  to wake each other in a loop and split the events between them. Code generic
  over these traits takes `&mut impl Ir` (core forwards the traits for `&mut T`).
- `button_watch!` types no longer implement `Deref` to the internal
  `ButtonWatchRp`/`ButtonWatchEsp`; use the `Button` trait.
- On ESP, the strip behind a `led2d!` panel has no public `new`; reach it
  through the panel's `strip()`, as on RP.
- ESP `EngineResource`, the trait for the peripheral a strip's `new` takes, is
  documented and sealed. Passing the wrong engine's peripheral reports, for
  example, "`SPI2` cannot drive `Rmt` LEDs" with a note naming what to pass.

Behavior changes and fixes:

- RP IR macros default `pio` to `PIO0`, like the LED and audio macros.
- ESP `led2d!` chooses its engine by chip, as `led_strip!` does: RMT where
  available, otherwise SPI. Previously panels defaulted to RMT even on chips
  without it.
- ESP strip `len` and `reset_us` can name constants private to the caller's
  module.
- An ESP RMT LED strip no longer goes permanently dark after one failed
  transmission: the driver keeps its RMT channel, and write failures are logged
  as warnings instead of being dropped.
- LCD text write failures are logged as warnings instead of being dropped, and a
  display whose initialization fails is initialized again on its next frame.
- Generated code no longer requires your crate to depend on `paste`,
  `static_cell`, `heapless`, or `embassy_sync`.
- Every item the macros generate is documented, so a crate that denies
  `missing_docs` builds, and links in generated documentation resolve instead of
  pointing at your own crate.
- Two RP LED groups on one PIO in one module, ESP LEDC channel clashes, and
  duplicate LCD addresses fail to compile with errors that name the rule.
- Each macro's sample page in the docs (`LedStripGenerated`, `Led2dGenerated`,
  ...) is now the macro's own output for a real declaration, not a hand-written
  stand-in, so it shows the real constructor, the configuration table, and the
  trait impls. Several stand-ins had drifted (for example, ESP pages showed
  `impl Sized` parameters).
- Count-like fields (`len`, `max_frames`, `max_steps`, `max_clips`,
  `capacity`, and LCD `width`/`height`) accept expressions such as `4 * 2`;
  some failed to compile unless written as a literal or a constant.
- Generated trait impls read as you declared them in the docs
  (`impl LedStrip<8>`, `impl AudioPlayer<VOICE_22050_HZ>`,
  `impl Led2d<WIDTH, HEIGHT>`) rather than showing macro template code.
- The generated syntax docs describe field kinds as *name*, *value*, and
  *type*, and show prose defaults as text.
- Fixed links in generated documentation that did not resolve in your crate:
  `button_watch!`'s `PressedTo` links and `pcm_clip!`'s list of generated items.
- On ESP, a program can run more than one `button_watch!` button. Every button
  shared one background task with room for a single instance, so the second
  button's `new` failed with `Error::TaskSpawn`. Each declared button now has
  its own task, as on RP.

## 0.1.6

- Fixed CYD runtime orientation changes by upgrading `mipidsi`, so display
  drawing uses the current logical bounds after calibration.
- Increased the DNS tester frame buffer to fit the landscape calibration
  banner.
- Updated `embedded-graphics` to 0.8.2.

## 0.1.5

- Added portable CYD framebuffer pixel lookup and aligned pixel access across
  Core, RP, ESP, memory, and WebAssembly implementations with
  `embedded-graphics` behavior.
- Reduced browser-simulator touch latency by coalescing queued pointer events.
- Refined the CYD platform integrations, including shared display reset/enable
  handling and consistent `FlashBlock` value naming.
- Added the `device-envoy-cyd-starter` project and browser demo to the Core,
  RP, and ESP documentation, with a shared cross-platform documentation
  preview command.

## 0.1.4

- Fixed and expanded Core, RP, and ESP docs.rs output for the CYD APIs,
  including host and WebAssembly implementation documentation and embedded
  images.
- Replaced Core's absolute docs.rs self-links with version-local intra-doc
  links and added a release check that rejects unchecked Core self-links.
- Added colorful, clickable Linkage Blaze gallery previews to the Core, RP,
  and ESP CYD documentation.

## 0.1.3

- Refined the pre-adoption CYD display and touch APIs across Core, RP, and ESP,
  including logical coordinates, tiled drawing, and fallible touch reads.
- Expanded CYD image, memory, browser-simulation, and API documentation support
  and removed the experimental-status warnings from the public READMEs.

## 0.1.2

- Fixed the `device-envoy-rp` package so its generated PCM and ADPCM sample
  modules use audio assets included in the crate rather than files from a
  sibling workspace crate.
- This is an RP-only corrective release; `device-envoy-core` and
  `device-envoy-esp` remain at `0.1.1`.

## 0.1.1

- Expanded shared CYD display, touch, calibration, memory, and browser-simulator support.
- Reorganized shared Conway and DNS tester applications across host, WASM, RP, and ESP targets.
- Improved error propagation and diagnostics across the core and platform crates.
- Added audio playlist examples and strengthened audio wiring validation.
- Added pinned MSRV and Clippy CI checks.
- Updated `device-envoy-rp-blinky` and `device-envoy-esp-blinky` to depend on the new platform crate versions.

## 0.1.0

- Bumped published workspace crate versions to `0.1.0`.
- Updated downstream sample projects `device-envoy-rp-blinky` and `device-envoy-esp-blinky` to `0.1.0`.
- Fixed Pico W WiFi hang after `cyw43` 0.6→0.7 migration: `cyw43 0.7` requires the caller to supply the NVRAM blob; the empty slice previously passed is now replaced with the actual Pico W NVRAM constants.
- Fixed silent I2S audio after `embassy-rp` 0.9→0.10 migration: `PioI2sOut::new()` no longer auto-starts the state machine; `.start()` is now called explicitly after construction.
- Added `examples/rfid.rs` for the RP crate: a minimal runnable RFID example using the MFRC522 module over SPI0 (CS=PIN_1, SCK=PIN_2, MOSI=PIN_3, MISO=PIN_4, RST=PIN_5).

## 0.0.6-alpha.1

- Added Conway's Game of Life WebAssembly demo published to GitHub Pages at `carlkcarlk.github.io/device-envoy/conway/`.
- Updated downstream sample projects `device-envoy-rp-blinky` and `device-envoy-esp-blinky` to `0.0.6-alpha.1`.

## 0.0.6-alpha.0

- Expanded ESP support and validation to cover all ESP architectures/chips currently targeted by `esp-hal` in this workspace flow (`esp32`, `esp32c2`, `esp32c3`, `esp32c5`, `esp32c6`, `esp32c61`, `esp32h2`, `esp32s2`, `esp32s3`) via capability-aware checks, examples, and board-generation tooling.
- Reworked ESP example generation around board profiles and templates, including chip-capability-aware example selection and improved per-chip pin/peripheral mapping.
- Improved ESP servo behavior by fixing coarse PWM quantization in `ServoEsp::set_degrees` (using raw LEDC duty counts for more accurate pulse widths).
- Improved workspace check coverage and tooling around `check-all`/xtask flows for cross-chip validation.
- Bumped workspace crate versions to `0.0.6-alpha.0`.
- Updated downstream sample projects `device-envoy-rp-blinky` and `device-envoy-esp-blinky` to `0.0.6-alpha.0`.
- Moved `CHANGELOG.md` and `CONTRIBUTING.md` to the repository root and added `docs/release_checklist.md`.

## 0.0.4-alpha.2

- Added article link to README: "device-envoy: Making Embedded Fun with Rust, Embassy, and Composable Device Abstractions".

## 0.0.4-alpha.1

- Added new Conway's Game of Life pattern (`examples/conway.rs`).
- Added video link to README.

## 0.0.4-alpha.0

- Added first-class support for compressed audio clips (IMA ADPCM WAV) via `adpcm_clip!`.
- `AudioPlayer` now supports mixed playback of PCM clips, ADPCM clips, tones, and silence in a single `play(...)` call.
- Added `AdpcmClip`/`AdpcmClipBuf` and const conversion paths between PCM and ADPCM clip forms.
- Split clip generation into explicit `pcm_clip!` and `adpcm_clip!` flows, with generated constants including `SAMPLE_RATE_HZ`, `PCM_SAMPLE_COUNT`, and `ADPCM_DATA_LEN`.
- Improved generated docs for audio player and clip modules, including clearer generated API references.
- Added/expanded compile-only validation around resampling and sample-count invariants.

## 0.0.3-alpha.3

- Added compile-time audio resampling via `AudioClipBuf::with_resampled`.
- Added `audio_player::resampled_sample_count(...)`.
- `audio_clip!` namespaces (now split into `pcm_clip!`/`adpcm_clip!`) include `SAMPLE_RATE_HZ`, `SAMPLE_COUNT`, and `resampled_sample_count(...)`.
- Added `resampled_type!`; renamed `samples_ms!` to `samples_ms_type!`.
- `audio_player!` now generates `<Name>AudioClip` aliases (for example `AudioPlayer8AudioClip`).
- Added compile-only negative test for invalid resample destination count.
- Improved generated docs and added xtask generated-doc consistency checks.
