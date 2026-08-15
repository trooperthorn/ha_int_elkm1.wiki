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