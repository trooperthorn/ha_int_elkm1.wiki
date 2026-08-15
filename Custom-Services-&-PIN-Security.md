To maintain security, the integration restricts sensitive actions. If you call an arming or bypassing service without providing a valid pin_code, the action will be rejected and a warning will appear in your logs.

Automation Example: Bypassing a Zone
If you want to automate bypassing a zone (e.g., bypassing a motion sensor when a pet mode is activated), you must include the PIN in the service data.



alias: "Elk-M1: Pet Mode (Bypass Living Room)"
trigger:
  - platform: state
    entity_id: input_boolean.pet_mode
    to: "on"
action:
  - service: elkm1.bypass_zone
    data:
      zone_number: 14
      pin_code: !secret elk_master_pin