(native-instruments-traktor-mx2)=

# Native Instruments Traktor MX2

Native Instruments Traktor MX2 is a two-deck DJ controller with an integrated 96 kHz / 24-bit sound card. It features stereo sound output using two unbalanced RCA connectors, a headphone (1/8" / 3.5 mm TRS) output jack and a dynamic microphone input jack (1/4" / 6.3 mm TRS). The controller uses an external power adapter and can not be powered directly from the USB Type-C connector.

- [Manufacturer's product page](https://www.native-instruments.com/de/products/traktor/dj-controllers/traktor-mx2/)
- [Mapping forum thread](https://mixxx.discourse.group/t/improved-mapping-for-traktor-mx2/34243)

:::{versionadded} 2.6.0
:::

## Compatibility

Traktor MX2 is a standard HID and USB audio class device, which makes it fully compatible with Mixxx. It requires no proprietary drivers when used on Linux or macOS.

For Windows, download and install the latest Traktor MX2 audio driver from the [manufacturer's website](https://support.native-instruments.com/support/solutions/articles/69000882238-native-instruments-drivers-other-files).

## Audio hardware setup

To use the MX2's audio outputs and inputs, select {guilabel}`Traktor MX2` as the audio device. In the output settings, set {guilabel}`Main` to {guilabel}`Channels 1 - 2` and {guilabel}`Headphones` to {guilabel}`Channels 3 - 4`. If a microphone is connected, set {guilabel}`Microphone 1` as {guilabel}`Channels 1 - 2` in the input settings.

## Controller overview

```{figure-md}
:align: center
:width: 100%

<img src="../../_static/controllers/native_instruments_traktor_mx2.png" alt="Native Instruments Traktor MX2 (schematic view)" class="pretty-figures" width="100%">

*Native Instruments Traktor MX2 (schematic view)*
```

## Mapping Description

Most knobs and buttons function as they are labeled and follow the manufacturer's original mapping where applicable. Mixxx's [standard controls](https://manual.mixxx.org/2.6/en/chapters/effects#controller-effects-mapping) are used for the top row effect knobs, the effect focus buttons and the effect toggle buttons. Secondary functions are accessed by holding the {hwlabel}`SHIFT` button.

Mixxx's MX2 mapping also has several useful features not available on the manufacturer's version. This includes dedicated sampler pads, custom bottom panel LED colors and five selectable light effect modes.

   :::{note}
   The effect focus button (**3**) will blink when an effect is focused. In focus mode the effect toggle buttons (**4**) and parameter knobs (**2**) control a single selected effect.
   :::

### Jog wheel modes

The jog wheel mode can be changed by pressing {hwlabel}`TT` or {hwlabel}`JOG` buttons.

```{list-table}
:header-rows: 1

* - Wheel mode
  - Description
* - Turntable mode (*default*)
  - The top surface is used for scratching, while the sides nudge the track to adjust playback position
* - Jog mode
  - Both the top surface and the sides nudge the track to adjust position
```

### Pad button modes

Pad button modes can be switched by pressing buttons **21 - 24**.

```{list-table}
:header-rows: 1

* - Pad mode
  - Description
* - Hotcues (*default*)
  - All pad buttons are used for setting and triggering hotcues
* - Stems
  - - Top 4 pads toggle stem tracks on / off
    - Lower 4 pads are used as modifier buttons
* - Samples
  - - In 8 sampler mode all pads control sampler playback
    - In 4 sampler mode the lower 4 pads are used as modifier buttons
* - Loops
  - All pad buttons are used for triggering loops
```

   :::{note}
   Using the stems mode requires loading a stem file. The pad buttons will be disabled if no stems tracks are detected and the stems mode is active.
   :::

### Light effects modes

Light effect modes can be switched by pressing {hwlabel}`SHIFT` + {hwlabel}`VIEW`. By default the same effect mode is used for both decks, but this can be changed in the controller settings.

```{list-table}
:header-rows: 1

* - Effect mode
  - Description
* - Off
  - Bottom panel lights are turned off
* - Deck lights
  - Static lighting with user selectable colors for both decks
* - State triggers (*default*)
  - Color effects for track playing, loop active and track ending
* - Beat indicators
  - Blinking beatgrid synced lights
* - VU meters
  - Auxillary six segment VU meters
```

## Mapping details

### Decks (1 - 29)

```{flat-table}
:header-rows: 1

* - No.
  - Element
  - Primary function
  - Secondary function
* - **1**
  - Effect main knob
  - Control effect chain dry / wet balance
  - Adjust effect chain super parameter
* - **2**
  - Effect param knob
  - - **Normal mode**:
      - Control effect meta parameter
    - **Focus mode**:
      - Adjust focused effect parameter
  -
* - **3**
  - Effect focus button
  - - Press to toggle effect parameter panel
    - Hold to enter effect focus select mode
  - Cycle through effect chain presets
* - **4**
  - Effect toggle button
  - - **Default**:
      - Press to toggle effect on / off
      - Hold for momentary effect toggle
    - **Focus select mode**:
      - Choose focused effect
    - **Focus mode**:
      - Press to toggle focused effect parameter on / off
  -
* - **5**
  - {hwlabel}`FAV` button
  - Use next color for selected track
  - Use previous color for selected track
* - **6**
  - {hwlabel}`★` button
  - Add track to bottom of Auto DJ queue
  - Add track to top of Auto DJ queue
* - **7**
  - Browse encoder
  - - Press to load selected track
    - Turn to scroll through items in tracks listing or an open menu
    - When the preview deck is playing, turning the encoder seeks through the track instead
  - - Press to enter the active sidebar item
    - Turn to scroll through items in library sidebar
* - **8**
  - {hwlabel}`▶` button
  - - Load and play selected track in preview deck
    - If a track is already playing, it will be paused instead
  - Eject the currently loaded preview deck track
* - **9**
  - {hwlabel}`VIEW` button
  - Toggle big library mode on / off
  - Cycle bottom panel light effects
* - **10**
  - {hwlabel}`REV` button
  - Hold to play track in reverse
  - Hold for reverse play with slip mode
* - **11**
  - {hwlabel}`FLX` button
  - Toggle slip mode on / off
  -
* - **12**
  - {hwlabel}`TT` button
  - Switch jog wheel to turntable mode
  -
* - **13**
  - {hwlabel}`JOG` button
  - Switch jog wheel to jogging mode
  -
* - **14**
  - Jog wheel
  - - Touch the top of the jog wheel and turn it to scratch
    - Turn the jog wheel from the outer ring to nudge the track
  - - If a track is playing, turn the wheel to scratch in fine scratching speed
    - Turn the wheel to seek quickly through a stopped track
    - An active loop will also move while seeking
* - **15**
  - {hwlabel}`SHIFT` button
  - Hold to activate secondary controller functions
  -
* - **16**
  - {hwlabel}`PLAY` button
  - Toggle track playback
  - Jump to track start and stop
* - **17**
  - {hwlabel}`CUE` button
  - Set default cue point
  - Jump to set cue point and stop
* - **18**
  - Move encoder
  - - **Default**:
      - Hold to activate a rolling loop of the defined number of beats
      - Once released, playback will resume from the original position
      - Turn to beatjump backwards / forwards
    - **Stems mode**:
      - Turn while holding modifier pads (**26**) to control stem track volume
      - Press while holding a modifier pads (**26**) to cycle through stem Quick Effect presets
    - **Samples mode** (4 samplers):
      - Turn while holding modifier pads (**26**) to control sampler pre-fader gain
  - Press to activate and jump to the current loop while stopping playback
* - **19**
  - Keylock button
  - - **Default**:
      - Press to toggle keylock
      - Hold and turn loop encoder to change track pitch
    - **Samples mode**:
      - Hold and press pad buttons to toggle sampler keylock
  -
* - **20**
  - Loop encoder
  - - **Default**:
      - Press to set and enable a loop of the defined number of beats
      - Turn to halve or double loop size
      - Turn while holding keylock button (**19**) to adjust track pitch or press for to reset pitch
    - **Stems mode**:
      - Turn while holding modifier pads (**26**) to adjust stem track effect super parameter
      - Press while *holding modifier pads (**26**) to toggle stem Quick Effect on / off or hold for momentary toggle
    - **Samples mode** (4 samplers):
      - Turn while holding modifier pads (**26**) to control sampler playback speed
  - Press to toggle the current loop on / off
* - **21**
  - Hotcues button
  - Activate hotcues mode for pad buttons
  -
* - **22**
  - Stems button
  - Activate stems mode for pad buttons
  -
* - **23**
  - Samples button
  - Activate samples mode for pad buttons
  -
* - **24**
  - Loops button
  - Activate loops mode for pad buttons
  -
* - **25**
  - Pad buttons
  - - **Hotcues mode**:
      - Seek to a set hotcue position
      - Set hotcue at the current position
    - **Stems mode**:
      - Toggle stem track mute
    - **Samples mode**:
      - Press to play loaded sampler track or hold to play until the pad is released
      - Load the selected track if the sampler is empty
    - **Loops mode**:
      - Hold to enable a rolling loop of 1/16, 1/8, 1/4 or 1/2 beats
  - - **Hotcues mode**:
      - Clear the set hotcue
    - **Samples mode**:
      - Eject the currently loaded track
    - **Loops mode**:
      - Hold to enable the default loop
* - **26**
  - Modifier pad buttons
  - - **Hotcues mode**:
      - Same as for upper row pad buttons (**25**)
    - **Stems mode**:
      - Hold to use as function modifiers for move and loop encoders
    - **Samples mode**:
      - 4 samplers: Hold to use as function modifiers
      - 8 samplers: Same as for upper row pad buttons (**25**)
    - **Loops mode**:
      - Hold to enable a rolling loop of 1, 2, 4 or 8 beats
  - Same as for upper row pad buttons (**25**)
* - **27**
  - {hwlabel}`SNC` button
  - - Press to sync tempo and phase if quantize is active
    - Hold to activate sync lock and press again to disable
  - Sync phase to the other deck
* - **28**
  - {hwlabel}`MST` button
  - - Press to set deck as the sync leader
    - Hold to enable / disable long range rate fader mode
  -
* - **29**
  - Rate fader
  - Adjust playback speed
  -
```

### Mixer deck columns (30 - 39)

```{flat-table}
:header-rows: 1

* - No.
  - Element
  - Primary function
  - Secondary function
* - **30**
  - {hwlabel}`GAIN` knob
  - Adjust deck pre-fader gain
  -
* - **31**
  - {hwlabel}`←` button
  - - **Default**:
      - Send deck output to effect unit 1
    - **Samples mode** (4 samplers):
      - Press while holding modifier pads (**26**) to send upper row pad (**25**) sampler to effect unit 1
  -
* - **32**
  - {hwlabel}`→` button
  - - **Default**:
      - Send deck output to effect unit 2
    - **Samples mode** (4 samplers):
      - Press while holding modifier pads (**26**) to send upper row pad (**25**) sampler to effect unit 2
  -
* - **33**
  - {hwlabel}`HI` knob
  - Adjust high frequency filter
  -
* - **34**
  - {hwlabel}`MID` knob
  - Adjust middle frequency filter
  -
* - **35**
  - {hwlabel}`LOW` knob
  - Adjust low frequency filter
  -
* - **36**
  - Quick Effect knob
  - Control Quick Effect meta parameter
  -
* - **37**
  - {hwlabel}`1-4` and {hwlabel}`FILTER` buttons
  - Press to toggle Quick Effect on / off or hold for momentary toggle
  - Cycle through Quick Effect chain presets
* - **38**
  - Headphone button
  - - **Default**:
      - Toggle headphone cueing
    - **Samples mode** (4 samplers):
      - Press while holding modifier pads (**26**) to toggle upper row pad (**25**) sampler headphone cueing
  -
* - **39**
  - Volume fader
  - Adjust deck volume
  -
```

### Center mixer column (40 - 46)

```{flat-table}
:header-rows: 1

* - No.
  - Element
  - Primary function
  - Secondary function
* - **40**
  - {hwlabel}`MAIN` knob
  - Adjust main output volume
  -
* - **41**
  - Level meters
  - Show the current instantaneous deck volume
  -
* - **42**
  - Headphone {hwlabel}`MIX` knob
  - Adjust headphone cue / main mix
  -
* - **43**
  - Headphone {hwlabel}`VOL` knob
  - Adjust headphone output volume
  -
* - **44**
  - {hwlabel}`FX` button
  - - Press to load configured Quick Effect preset to both decks
    - Press when holding a Quick Effect preset button (**37**) to load for a single deck only
  -
* - **45**
  - {hwlabel}`MIC` button
  - Press to toggle microphone talkover or hold for momentary activation
  -
* - **46**
  - Crossfader
  - Adjust crossfader between decks
  -
```

## Mapping options

Mapping options can be edited in the preferences window, under {guilabel}`Preferences` → {guilabel}`Controllers` → {guilabel}`Traktor MX2 ...`.

### Deck lighting

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Color theme
  - Default
  - - Color theme used for button LEDs
    - Select {guilabel}`Custom` to use colors defined in the {guilabel}`Custom theme colors` section
* - State trigger lights
  - State triggers
  - Sets the active bottom panel light effect mode
* - Sync panel light effects for both decks
  - On
  - - Use the same panel light effect mode for both decks
    - If disabled, separate modes can be set for each deck
* - Match pad colors to on-screen colors
  - On
  - - Use on-screen colors for pad LEDs while in hotcues or stems mode
    - Selected theme colors will be used if this option is off
* - Use bright VU meter segments
  - On
  - - Use full brightness for main VU meter LED segments
    - Dimmed LED brightness will be used if this option is off
```

### Custom theme colors

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Effect focus button
  - White
  - Color for the effect focus button
* - Effect toggle buttons
  - Orange
  - Color for effect on / off toggle buttons
* - Effect assign buttons
  - Orange
  - Color for {hwlabel}`←` and {hwlabel}`→` (effect assign) buttons
* - Favorite button
  - White
  - Color for the {hwlabel}`FAV` (favorite) button
* - Prepare button
  - White
  - Color for the {hwlabel}`★` (prepare) button
* - Preview button
  - White
  - Color for the {hwlabel}`▶` (preview) button
* - View button
  - White
  - Color for the {hwlabel}`VIEW` button
* - Turntable mode button
  - Blue
  - Color for the wheel {hwlabel}`TT` (turntable) mode button
* - Jog mode button
  - Blue
  - Color for the wheel {hwlabel}`JOG` mode button
* - Slip mode button
  - Red
  - Color for the {hwlabel}`FLX` (slip mode) button
* - Reverse play button
  - Red
  - Color for the {hwlabel}`REV` (reverse play) button
* - Cue button
  - Blue
  - Color for the {hwlabel}`CUE` button
* - Play button
  - Green
  - Color for the {hwlabel}`PLAY` button
* - Keylock button
  - Magenta
  - Color for the keylock button
* - Sync button
  - Yellow
  - Color for the {hwlabel}`SNC` (sync) button
* - Sync leader button
  - Yellow
  - Color for the {hwlabel}`MST` (sync leader) button
* - Inactive mode buttons
  - Sky
  - Color for inactive pad mode buttons
* - Active mode button
  - Celeste
  - Color for the active pad mode button
* - Unconnected pads
  - White
  - - Color for unconnected pads
    - Used for unset hotcues and unloaded samplers
* - Inactive pads
  - White
  - Color for connected, but currently inactive pads
* - Active pads
  - Green
  - Color for currently active pads
* - Alternate mode pads
  - Orange
  - - Color for currently active pads in alternate mode
    - This includes looping samplers and pads activated while holding {hwlabel}`SHIFT`
* - Modifier pads
  - White
  - - Color for modifier pads
    - Used in stems mode and in samples mode with 4 samplers configured
* - Quick Effect button
  - White
  - - Color for Quick Effect toggle button
    - Quick Effect preset colors take preference over this setting.
* - Headphone button
  - White
  - Color for the headphone cue button
* - Talkover button
  - White
  - Color for the {hwlabel}`MIC` (talkback) button
* - Signal peak indicators
  - Red
  - Color for the main output and microphone input peak indicator LEDs
* - Alternate mode indicators
  - Red
  - - Color for buttons in alternate mode
    - Used by {hwlabel}`MST` (sync leader) button when long range rate faders are active
```

### Panel effect colors

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Use bright panel lights
  - On
  - - Use full LED brightness for bottom panel lights
    - This also enables dim standby lights for {guilabel}`Beat indicators` and {guilabel}`State triggers` modes
* - Left deck color
  - Red
  - Color for deck {hwlabel}`A` (left deck) bottom panel light effects
* - Right deck color
  - Blue
  - Color for deck {hwlabel}`B` (right deck) bottom panel light effects
```

   :::{note}
   Left and right deck colors are used for all bottom panel light effects, except for {guilabel}`State triggers` that has its own color settings.
   :::

### Panel light triggers

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Track playing enable
  - On
  - Enable bottom panel light trigger for track playback
* - Track playing color
  - Blue
  - Bottom panel light color when a track is currently playing
* - Loop active enable
  - On
  - Enable bottom panel light trigger for active loops
* - Loop active color
  - Green
  - Bottom panel light color when a loop is currently active
* - Track ending enable
  - On
  - Enable bottom panel light trigger for track ending
* - Track ending color
  - Red
  - Bottom panel light color when the currently playing track is about to end
```

### Quick Effect buttons

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Button 1 preset
  - 1
  - Quick Effect chain to load when preset button {hwlabel}`1` is pressed
* - Button 1 color
  - Red
  - Color for Quick Effect preset button {hwlabel}`1`
* - Button 2 preset
  - 2
  - Quick Effect chain to load when preset button {hwlabel}`2` is pressed
* - Button 2 color
  - Green
  - Color for Quick Effect preset button {hwlabel}`2`
* - Button 3 preset
  - 3
  - Quick Effect chain to load when preset button {hwlabel}`3` is pressed
* - Button 3 color
  - Blue
  - Color for Quick Effect preset button {hwlabel}`3`
* - Button 4 preset
  - 4
  - Quick Effect chain to load when preset button {hwlabel}`4` is pressed
* - Button 4 color
  - Yellow
  - Color for Quick Effect preset button {hwlabel}`4`
* - Filter preset
  - 11
  - Quick Effect chain to load when {hwlabel}`FILTER` preset button is pressed
* - Filter color
  - Orange
  - Color for {hwlabel}`FILTER` Quick Effect preset button
```

### Jog wheels

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Jogging and nudging sensitivity
  - Medium
  - - Sensitivity for turning the wheel by touching only the outer ring
    - Higher settings will allow for faster jogging and nudging movement
* - Movement smoothing
  - Medium
  - - Controls jog wheel movement smoothing
    - Higher settings produce smooth but less responsive movement, while lower settings produce snappy but noisier movement
* - Input dead zone
  - Medium
  - - Adjusts the jog wheel input dead zone
    - Higher settings ignore more subtle movements, but can make the wheel feel less responsive
* - Fine scratching speed
  - 50%
  - Controls the scratching speed when {hwlabel}`SHIFT` button is held
* - Quick seek speed
  - 200%
  - Controls the jog wheel's quick seek speed when {hwlabel}`SHIFT` button is held
* - Align quick seek to beatgrid
  - Off
  - Align quick seek wheel movements to beatgrid / seconds
```

### Controls

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Long press timeout
  - 300
  - Time in milliseconds required to hold a button before a long press is registered
* - Rate fader midpoint snapping
  - Off
  - Range over which rate faders automatically snap to the midpoint
* - Samplers per deck
  - 8
  - - Sets how many samplers each deck controls
    - When set to 4, the bottom row pads (**26**) act as modifier buttons
* - Make {hwlabel}`SHIFT` button presses global
  - Off
  - Use either {hwlabel}`SHIFT` button to control alternate functions on both decks
* - Use soft takeover for knobs and faders
  - On
  - - Ignore knob and fader movements until they pass the current on-screen position
    - This can prevent sudden level jumps when physical and on-screen controls are out of sync
* - Use rolling loop pads by default
  - On
  - - Use rolling loops as the default loop pad mode
    - Regular loops can be activated by holding the {hwlabel}`SHIFT` button
```

### Audio

```{flat-table}
:header-rows: 1

* - **Option**
  - **Default**
  - **Description**
* - Enable software output gain control
  - Off
  - Use {hwlabel}`MAIN` knob to control Mixxx's internal output gain
```

   :::{note}
   Enabling software output gain control is not recommended as it can lead to audio clipping issues.
   :::
