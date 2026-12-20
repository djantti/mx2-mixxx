# Traktor MX2 Mixxx mapping

This is an improved Native Instruments **Traktor MX2** mapping for [Mixxx](https://www.mixxx.org) (version 2.6 or higher). New features include expanded effect controls, sampler pads (8 or 4 per deck), bottom panel light modes, rate fader midpoint snapping and range functions, user configurable settings and customizable LED color themes.

## Controller overview

![Traktor MX2 (schematic view)](traktor_mx2.png)

Most knobs and buttons function as they are labeled and follow the manufacturer's original mapping where applicable. Mixxx's [standard controls](https://manual.mixxx.org/2.6/en/chapters/effects#controller-effects-mapping) are used for the top row effect knobs, the effect focus buttons and the effect toggle buttons. Secondary functions are accessed by holding the SHIFT button (**15**).

### Decks (1 - 29)

| No. | Element | Primary function | Secondary function |
| --- | --- | --- | --- |
| **1** | Effect main knob | Control effect chain dry / wet balance | Adjust effect chain super parameter |
| **2** | Effect param knob | **Normal mode**:<ul><li>Control effect meta parameter</li></ul>**Focus mode**:<ul><li>Adjust focused effect parameter</li> ||
| **3** | Effect focus button | <ul><li>Press to toggle effect parameter panel</li><li>Hold to enter effect focus select mode</li> | Cycle through effect chain presets |
| **4** | Effect toggle button | **Default**:<ul><li>Press to toggle effect on / off</li><li>Hold for momentary effect toggle</li></ul>**Focus select mode**:<ul><li>Choose focused effect</li></ul>**Focus mode**:<ul><li>Press to toggle focused effect parameter on / off</li></ul> ||
| **5** | FAV button | Use next color for selected track | Use previous color for selected track |
| **6** | ★ button | Add track to bottom of Auto DJ queue | Add track to top of Auto DJ queue |
| **7** | Browse encoder | <ul><li>Press to load selected track</li><li>Turn to scroll through items in tracks listing or an open menu</li><li>When the preview deck is playing, turning the encoder seeks through the track instead</li></ul> | <ul><li>Press to enter the active sidebar item</li><li>Turn to scroll through items in library sidebar</li> |
| **8** | ▶ button | <ul><li>Load and play selected track in preview deck</li><li>If a track is already playing, it will be paused instead</li></ul> | Eject the currently loaded preview deck track |
| **9** | VIEW button | Toggle big library mode on / off | Cycle bottom panel light effects |
| **10** | REV button | Hold to play track in reverse | Hold for reverse play with slip mode |
| **11** | FLX button | Toggle slip mode on / off ||
| **12** | TT button | Switch jog wheel to turntable mode ||
| **13** | JOG button | Switch jog wheel to jogging mode ||
| **14** | Jog wheel | <ul><li>Touch the top of the jog wheel and turn it to scratch</li><li>Turn the jog wheel from the outer ring to nudge the track</li></ul> | <ul><li>If a track is playing, turn the wheel to scratch in fine scratching speed</li><li>Turn the wheel to seek quickly through a stopped track</li><li>An active loop will also move while seeking</li></ul> |
| **15** | SHIFT button | Hold to activate secondary controller functions ||
| **16** | PLAY button | Toggle track playback | Jump to track start and stop ||
| **17** | CUE button | Set default cue point | Jump to set cue point and stop |
| **18** | Move encoder | **Default**:<ul><li>Hold to activate a rolling loop of the defined number of beats</li><li>Once released, playback will resume from the original position</li><li>Turn to beatjump backwards / forwards</li></ul>**Stems mode**:<ul><li>Turn while holding modifier pads (**26**) to control stem track volume</li><li>Press while holding a modifier pads (**26**) to cycle through stem Quick Effect presets</li></ul>**Samples mode** (4 samplers):<ul><li>Turn while holding modifier pads (**26**) to control sampler pre-fader gain</li></ul> | Press to activate and jump to the current loop while stopping playback |
| **19** | Keylock button | **Default**:<ul><li>Press to toggle keylock</li><li>Hold and turn loop encoder to change track pitch</li></ul>**Samples mode**:<ul><li>Hold and press pad buttons to toggle sampler keylock</li></ul> |
| **20** | Loop encoder | **Default**:<ul><li>Press to set and enable a loop of the defined number of beats</li><li>Turn to halve or double loop size</li><li>Turn while holding keylock button (**19**) to adjust track pitch or press for to reset pitch</li></ul>**Stems mode**:<ul><li>Turn while holding modifier pads (**26**) to adjust stem track effect super parameter</li><li>Press while *holding modifier pads (**26**) to toggle stem Quick Effect on / off or hold for momentary toggle</li></ul>**Samples mode** (4 samplers):<ul><li>Turn while holding modifier pads (**26**) to control sampler playback speed</li></ul> | Press to toggle the current loop on / off |
| **21** | Hotcues button | Activate hotcues mode for pad buttons ||
| **22** | Stems button | Activate stems mode for pad buttons ||
| **23** | Samples button | Activate samples mode for pad buttons ||
| **24** | Loops button | Activate loops mode for pad buttons ||
| **25** | Pad buttons | **Hotcues mode**:<ul><li>Seek to a set hotcue position</li><li>Set hotcue at the current position</li></ul>**Stems mode**:<ul><li>Toggle stem track mute</li></ul>**Samples mode**:<ul><li>Press to play loaded sampler track or hold to play until the pad is released</li><li>Load the selected track if the sampler is empty</li></ul>**Loops mode**:<ul><li>Hold to enable a rolling loop of 1/16, 1/8, 1/4 or 1/2 beats</li></ul> | **Hotcues mode**:<ul><li>Clear the set hotcue</li></ul>**Samples mode**:<ul><li>Eject the currently loaded track</li></ul>**Loops mode**:<ul><li>Hold to enable the default loop</li></ul> |
| **26** | Modifier pad buttons | **Hotcues mode**:<ul><li>Same as for upper row pad buttons (**25**)</li></ul>**Stems mode**:<ul><li>Hold to use as function modifiers for move and loop encoders</li></ul>**Samples mode**:<ul><li>4 samplers: Hold to use as function modifiers</li><li>8 samplers: Same as for upper row pad buttons (**25**)</li></ul>**Loops mode**:<ul><li>Hold to enable a rolling loop of 1, 2, 4 or 8 beats</li></ul> | Same as for upper row pad buttons (**25**) |
| **27** | SNC button | <ul><li>Press to sync tempo and phase if quantize is active</li><li>Hold to activate sync lock and press again to disable</li></ul> | Sync phase to the other deck |
| **28** | MST button | <ul><li>Press to set deck as the sync leader</li><li>Hold to enable / disable long range rate fader mode</li></ul> |
| **29** | Rate fader | Adjust playback speed ||

### Mixer deck columns (30 - 39)

| No. | Element | Function | Secondary function |
| --- | --- | --- | --- |
| **30** | GAIN knob | Adjust deck pre-fader gain ||
| **31** | ← button | **Default**:<ul><li>Send deck output to effect unit 1</li></ul>**Samples mode** (4 samplers):<ul><li>Press while holding modifier pads (**26**) to send upper row pad (**25**) sampler to effect unit 1</li></ul> ||
| **32** | → button | **Default**:<ul><li>Send deck output to effect unit 2</li></ul>**Samples mode** (4 samplers):<ul><li>Press while holding modifier pads (**26**) to send upper row pad (**25**) sampler to effect unit 2</li></ul> ||
| **33** | HI knob | Adjust high frequency filter ||
| **34** | MID knob | Adjust middle frequency filter ||
| **35** | LOW knob | Adjust low frequency filter ||
| **36** | Quick Effect knob | Control Quick Effect meta parameter ||
| **37** | 1 - 4 and FILTER buttons | Press to toggle Quick Effect on / off or hold for momentary toggle | Cycle through Quick Effect chain presets |
| **38** | Headphone button | **Default**:<ul><li>Toggle headphone cueing</li></ul>**Samples mode** (4 samplers):<ul><li>Press while holding modifier pads (**26**) to toggle upper row pad (**25**) sampler headphone cueing</li></ul> ||
| **39** | Volume fader | Adjust deck volume ||

### Center mixer column (40 - 46)

| No. | Element | Function |
| --- | --- | --- |
| **40** | MAIN knob | Adjust main output volume ||
| **41** | Level meters | Show the current instantaneous deck volume ||
| **42** | MIX knob | Adjust headphone cue / main mix ||
| **43** | VOL knob | Adjust headphone output volume ||
| **44** | FX button | <ul><li>Press to load configured Quick Effect preset to both decks</li><li>Press when holding a Quick Effect preset button (**37**) to load for a single deck only</li></ul> ||
| **45** | MIC button | Press to toggle microphone talkover or hold for momentary activation ||
| **46** | Crossfader | Adjust crossfader between decks ||

## Mapping options

Mapping options can be edited in the preferences window, under *Options -> Preferences -> Controllers -> Traktor MX2 ...*.

### Deck lighting

| Option | Default | Description |
| --- | --- | --- |
| Color theme | Default | <ul><li>Color theme used for button LEDs</li><li>Select *Custom* to use colors defined in the *Custom theme colors* section</li></ul> |
| Panel light effects | State triggers | Sets the active bottom panel light effect mode |
| Sync panel light effects for both decks | On | <ul><li>Use the same panel light effect mode for both decks</li><li>If disabled, separate modes can be set for each deck</li></ul> |
| Match pad colors to on-screen colors | On | <ul><li>Use on-screen colors for pad LEDs while in hotcues or stems mode</li><li>Selected theme colors will be used if this option is off</li></ul> |
| Use bright VU meter segments | On | <ul><li>Use full brightness for main VU meter LED segments</li><li>Dimmed LED brightness will be used if this option is off</li></ul> |

### Custom theme colors

| Option | Default | Description |
| --- | --- | --- |
| Effect focus button | White | Color for the effect focus button |
| Effect toggle buttons | Orange | Color for effect on / off toggle buttons |
| Effect assign buttons | Orange | Color for ← and → (effect assign) buttons |
| Favorite button | White | Color for the FAV button |
| Prepare button | White | Color for the ★ (prepare) button |
| Preview button | White | Color for the ▶ (preview) button |
| View button | White | Color for the VIEW button |
| Turntable mode button | Blue | Color for the wheel TT (turntable) mode button |
| Jog mode button | Blue | Color for the wheel JOG mode button |
| Slip mode button | Red | Color for the FLX (slip mode) button |
| Reverse play button | Red | Color for the REV (reverse play) button |
| Cue button | Blue | Color for the CUE button |
| Play button | Green | Color for the PLAY button |
| Keylock button | Magenta | Color for the keylock button |
| Sync button | Yellow | Color for the SNC (sync) button |
| Sync leader button | Yellow | Color for the MST (sync leader) button |
| Inactive mode buttons | Sky | Color for inactive pad mode buttons |
| Active mode button | Celeste | Color for the active pad mode button |
| Unconnected pads | White | <ul><li>Color for unconnected pads</li><li>Used for unset hotcues and unloaded samplers</li></ul> |
| Inactive pads | White | Color for connected, but currently inactive pads |
| Active pads | Green | Color for currently active pads |
| Alternate mode pads | Orange | <ul><li>Color for currently active pads in alternate mode</li><li>This includes looping samplers and pads activated while holding SHIFT</li></ul> |
| Modifier pads | White | <ul><li>Color for modifier pads</li><li>Used in stems mode and in samples mode with 4 samplers configured</li></ul> |
| Quick Effect button | White | <ul><li>Color for Quick Effect toggle button</li><li>Quick Effect preset colors take preference over this setting</li></ul> |
| Headphone button | White | Color for the headphone cue button |
| Talkover button | White | Color for the MIC (talkover) button |
| Signal peak indicators | Red | Color for the main output and microphone input peak indicator LEDs |
| Alternate mode indicators | Red | <ul><li>Color for buttons in alternate mode</li><li>Used by MST (sync leader) button when long range rate faders are active</li></ul> |

### Panel effect colors

| Option | Default | Description |
| --- | --- | --- |
| Use bright panel lights | On | <ul><li>Use full LED brightness for bottom panel lights</li><li>This also enables dim standby lights for *Beat indicators* and *State triggers* modes</li></ul> |
| Left deck color | Red | Color for deck A (left deck) bottom panel light effects |
| Right deck color | Blue | Color for deck B (right deck) bottom panel light effects |

### State trigger lights

| Option | Default | Description |
| --- | --- | --- |
| Track playing enable | On | Enable bottom panel light trigger for track playback |
| Track playing color | Blue | Bottom panel light color when a track is currently playing |
| Loop active enable | On | Enable bottom panel light trigger for active loops |
| Loop active color | Green | Bottom panel light color when a loop is currently active |
| Track ending enable | On | Enable bottom panel light trigger for track ending |
| Track ending color | Red | Bottom panel light color when the currently playing track is about to end |

### Quick FX buttons

| Option | Default | Description |
| --- | --- | --- |
| Button 1 preset | 1 | Quick Effect chain to load when preset button 1 is pressed |
| Button 1 color | Red | Color for Quick Effect preset button 1 |
| Button 2 preset | 2 | Quick Effect chain to load when preset button 2 is pressed |
| Button 2 color | Green | Color for Quick Effect preset button 2 |
| Button 3 preset | 3 | Quick Effect chain to load when preset button 3 is pressed |
| Button 3 color | Blue | Color for Quick Effect preset button 3 |
| Button 4 preset | 4 | Quick Effect chain to load when preset button 4 is pressed |
| Button 4 color | Yellow | Color for Quick Effect preset button 4 |
| Filter preset | 11 | Quick Effect chain to load when FILTER preset button is pressed |
| Filter color | Orange | Color for FILTER Quick Effect preset button |

### Jog wheels

| Option | Default | Description |
| --- | --- | --- |
| Jogging and nudging sensitivity | Medium | <ul><li>Sensitivity for turning the wheel by touching only the outer ring</li><li>Higher settings will allow for faster jogging and nudging movement</li></ul> |
| Movement smoothing | Medium | <ul><li>Controls jog wheel movement smoothing</li><li>Higher settings produce smooth but less responsive movement, while lower settings produce snappy but noisier movement</li></ul> |
| Input dead zone | Medium | <ul><li>Adjusts the jog wheel input dead zone</li><li>Higher settings ignore more subtle movements, but can make the wheel feel less responsive</li></ul> |
| Fine scratching speed | 50% | Controls the scratching speed when SHIFT button is held |
| Quick seek speed | 200% | Controls the jog wheel's quick seek speed when SHIFT button is held |
| Align quick seek to beatgrid | Off | Align quick seek wheel movements to beatgrid / seconds |
  
### Controls

| Option | Default | Description |
| --- | --- | --- |
| Long press timeout | 300 | Time in milliseconds required to hold a button before a long press is registered |
| Rate fader midpoint snapping | Off | Range over which rate faders automatically snap to the midpoint |
| Samplers per deck | 8 | <ul><li>Sets how many samplers each deck controls</li><li>When set to 4, the bottom row pads (**26**) act as modifier buttons</li></ul> |
| Make SHIFT button presses global | Off | Use either SHIFT button to control alternate functions on both decks |
| Use soft takeover for knobs and faders | On | <ul><li>Ignore knob and fader movements until they pass the current on-screen position</li><li>This can prevent sudden level jumps when physical and on-screen controls are out of sync</li></ul> |
| Use rolling loop pads by default | On | <ul><li>Use rolling loops as the default loop pad mode</li><li>Regular loops can be activated by holding the SHIFT button</li></ul> |

### Audio

| Option | Default | Description |
| --- | --- | --- |
| Enable software output gain control | Off | <ul><li>Use MAIN knob to control Mixxx's internal output gain</li><li>Enabling software output gain control is not recommended as it can lead to audio clipping issues</li></ul> |
