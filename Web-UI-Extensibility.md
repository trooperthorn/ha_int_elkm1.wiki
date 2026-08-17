Depending on where you are trying to access the list, you have two ways to get it now that the custom backend is built.

1. In Automations & Dashboards (Jinja Templates)
Gemini AI added the extra_state_attributes to your new group sensors, the list of open names is always instantly available in Home Assistant as a comma-separated string.

You can extract it using these Jinja2 templates in any markdown card or automation message:

# Get the list of open doors:
```text
{{ state_attr('sensor.open_doors', 'open_entities') }}
```
# Get the list of open windows:
```text
{{ state_attr('sensor.open_windows', 'open_entities') }}
```
(If nothing is open, these will return the string "None").

2. In Scripts (The Custom Service)
If you want to pull a master list of all open zones (doors, windows, and anything else) to use as a variable in a script, use the custom elkm1.get_security_summary action we wrote earlier.

Here is the YAML code to call it and use the list:
```text
action:
  - action: elkm1.get_security_summary
    response_variable: summary_data
  
  - action: notify.mobile_app_seans_phone
    data:
      # This pulls the exact Python list: ["Back Door", "Main Bedroom Window"]
      message: "The following zones are open: {{ summary_data.faulted_zone_names | join(', ') }}"
```