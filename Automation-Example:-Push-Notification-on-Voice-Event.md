Automation Example: Push Notification on Voice Event
Instead of wiring physical audio outputs from the Elk panel, you can use this event to send push notifications or cast TTS to smart speakers.

### Event Payload Structure
```json
alias: "Elk-M1: Voice to Notification"
mode: parallel
trigger:
  - platform: event
    event_type: elkm1_voice_announcement
action:
  - service: notify.mobile_app_pixel_8
    data:
      title: "Elk-M1 Announcement"
      message: "{{ trigger.event.data.message }}"