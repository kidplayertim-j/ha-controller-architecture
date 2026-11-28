# ha-controller-architecture

A reusable capability-based controller architecture for Home Assistant, separating control intent, execution permission, and device operation. Includes reference blueprints, configuration examples, and a minimal demonstration package.

This repository was prepared with the assistance of ChatGPT in organizing, writing, and translating my ideas. There might be some mistakes.

## Overview

This repository accompanies my article on a capability-based controller architecture for Home Assistant. It contains reference blueprints and configuration examples adapted from my personal Home Assistant system, together with a minimal lighting demo using the same Power Controller blueprint.

The architecture separates what a device should do from whether automatic execution is permitted and how the device is operated. A capability may have a baseline Target, an optional Override, and an Execution Gate. The effective target is resolved from the applicable decision inputs. Controllers evaluate execution conditions and act on relevant events rather than continuously enforcing the desired state.

The examples illustrate how these design principles can be reused across lighting, circulation fans, and curtains without requiring identical controller implementations.

## Related articles

- [A Reusable Capability-Based Controller Architecture for Home Assistant](https://community.home-assistant.io/t/a-reusable-capability-based-controller-architecture-for-home-assistant/1036751) — Home Assistant Community.
- *From Simple Automations to Coordinated Control in Home Assistant* — companion application article (link to be added upon publication).

## Minimal lighting demo

[Progressive Control Example](examples/demo/progressive_control_example.yaml) is a single Home Assistant package demonstrating a minimal demonstration configuration of the Power Controller. Unlike the reference excerpts below, it is designed to be used after adapting three existing entity IDs and installing one blueprint.

It illustrates presence-based control, an illuminance guard, TV Focus and Reading Mode priority resolution, manual pause, procedural execution restrictions, and reconciliation after release. It uses simple on/off operation, without profile application scripts or other system-specific dependencies. Profile coordination discussed in the companion article is outside the scope of this demo.

### Installation

Requires Home Assistant Core 2024.10 or later for the blueprint syntax. This is a syntax minimum, not a verified runtime compatibility claim.

Copy the two files to the following suggested locations in your Home Assistant configuration directory:

| Repository file | Home Assistant path |
| --- | --- |
| [Power Controller blueprint](blueprints/controllers/power_controller_bp.yaml) | `/config/blueprints/automation/ha_controller/power_controller_bp.yaml` |
| [Demo package](examples/demo/progressive_control_example.yaml) | `/config/packages/progressive_control_example.yaml` |

If packages are not already enabled, merge the following into `configuration.yaml` (do not duplicate an existing `homeassistant:` key):

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Replace all occurrences of `binary_sensor.room_presence`, `sensor.room_illuminance`, and `light.room_main` in the demo with your existing entities. Check configuration and restart Home Assistant. Verify the generated entity IDs match the references in the package. If you choose another blueprint location, update `use_blueprint.path` accordingly; it is relative to `blueprints/automation/`.

Use a test light and disable competing automations while exploring the demo.

### Generated entities

| Entity ID | Purpose |
| --- | --- |
| `input_boolean.room_tv_focus` | TV activity request |
| `input_boolean.room_reading_mode` | Reading activity request |
| `input_boolean.room_manual_pause` | Manual execution restriction |
| `input_boolean.room_procedural_session` | Procedural execution restriction |
| `binary_sensor.room_lux_guard` | Activation-only illuminance guard |
| `binary_sensor.room_light_power_target` | Baseline intent |
| `sensor.room_light_power_override` | Prioritized activity intent |
| `binary_sensor.room_light_power_blocked` | Execution restriction |
| `sensor.room_unused_profile_override` | Neutral placeholder avoiding the blueprint's default `input_select.void_sel`; unused for profile application in simple mode |

The package also creates the `[Demo] Room Light Power Controller` automation using the published Power Controller in `simple` mode. Power Override is optional in the blueprint, but Power Blocked is required; an always-off binary sensor can represent no restrictions in a baseline-only configuration.

### Exploring the demo

Start with illuminance below 100 lux and all four activity and restriction helpers off. Observe the Power Target as presence and illuminance change. Enable TV Focus, then Reading Mode, and release them in reverse order to observe the Override handoff. Enable Manual Pause or Procedural Session, change an activity or manually operate the light, and release both restrictions to observe reconciliation.

With presence on and illuminance below 100 lux throughout, the following sequence illustrates expected behavior after each change settles:

| Step (cumulative) | Target | Override | Blocked | Light |
| --- | --- | --- | --- | --- |
| Establish presence | on | none | off | on |
| Enable TV Focus | on | off | off | off |
| Enable Reading Mode | on | on | off | on |
| Release Reading Mode | on | off | off | off |
| Release TV Focus | on | none | off | on |
| Enable Manual Pause | on | none | on | on |
| Enable TV Focus | on | off | on | on |
| Release Manual Pause | on | off | off | off |
| Release TV Focus | on | none | off | on |

Manual changes made while paused may be replaced on release. If both restrictions are active, both must be released. Reading Mode deliberately bypasses presence and illuminance; release it when reading ends or add a presence condition to its Override branch. Above 100 lux, baseline activation is inhibited when the light is off, but a valid `on` Override can still activate it. The demo uses a simplified threshold without hysteresis. If presence is unavailable, Target is unavailable; execution is suspended unless a valid Override exists. Unavailable illuminance does not block baseline activation.

The session helper represents an execution restriction only; it does not implement a waking routine. The blueprint is event-driven and does not continuously enforce device state. If necessary, change an input or release a restriction to initiate evaluation after startup.

The demo has been prepared against the published blueprint but has not yet been validated on a live Home Assistant installation.

## Reference files

### Core controllers

| File | Purpose |
| --- | --- |
| [Power Controller](blueprints/controllers/power_controller_bp.yaml) | Resolves power intent and supports simple and profile-aware activation. |
| [Profile Controller](blueprints/controllers/profile_controller_bp.yaml) | Applies lighting profiles when execution is permitted and applicable. |
| [Fan Power Controller](blueprints/controllers/fan_power_controller_bp.yaml) | Handles fan power intent and profile-aware activation. |
| [Fan Profile Controller](blueprints/controllers/fan_profile_controller_bp.yaml) | Handles fan profile updates. |
| [Curtain Controller](blueprints/controllers/curtain_controller_bp.yaml) | Executes position targets using a positive auto gate, movement-state checks, and position tolerance. |

### Supporting mechanisms

| File | Purpose |
| --- | --- |
| [Minimum Guard](blueprints/supporting/power_min_guard_bp.yaml) | Uses actual power transitions to manage a minimum-on timer. |
| [Automatic Pause Clear](blueprints/supporting/auto_pause_clear_bp.yaml) | Illustrates context-based release of manual control restrictions. |
| [Curtain Manual Detection](blueprints/supporting/curtain_manual_bp.yaml) | Infers manual movement using running-state transitions and an automatic movement attribution token. |

### Implementation examples

| File | Purpose |
| --- | --- |
| [Balcony Lighting](examples/lighting/balcony_light_pack.yaml) | Single-capability power control, illuminance guard, and minimum-on behavior. |
| [Living Room Main Lighting](examples/lighting/living_main_pack.yaml) | Separate power and profile decisions for a virtual light. |
| [Living Room Shared Configuration](examples/lighting/living_common_pack.yaml) | Reference excerpt showing shared execution restrictions, illuminance guards, and composition interfaces. |
| [Kitchen Circulation Fan](examples/ventilation/fan_kitchen_controller_pack.yaml) | Power and profile targets derived from airflow demand and environmental conditions. |
| [Guest Curtain](examples/curtain/curtain_pack.yaml) | Reference excerpt showing position targets, a positive execution gate, and manual movement detection. |

## Notes on the reference configurations

Except for the minimal lighting demo described above, these examples are intended for reading alongside the article. They are not standalone, ready-to-install packages or a complete Home Assistant configuration.

- Original entity IDs, blueprint references, and device-specific parameters are generally retained. Repository paths are organized for reading and do not necessarily match the original deployment paths.
- Display names, descriptions, comments, and diagnostic messages have been translated into English where applicable. Selected configurations have been excerpted and minor corrections made for publication.
- External dependencies are intentionally retained where they illustrate architectural boundaries. Presence processing, composition decisions, virtual device definitions, actuator execution scripts, and parts of the curtain position assignment and reset logic are outside the scope of this repository.
- The curtain controller and manual detection blueprints illustrate a short-lived attribution token, not a guaranteed identification of command origin.
- The published excerpts have not been tested as a standalone Home Assistant configuration. Review and adapt them before using them in another system.

## License

See [LICENSE](LICENSE) for the license applicable to the files in this repository.
