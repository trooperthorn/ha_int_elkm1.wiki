# Advanced Configuration & Automations

The Elk-M1 integration goes beyond basic state reporting by exposing raw panel events to the Home Assistant event bus. This allows you to build incredibly powerful automations.

## Elk Voice Announcements

The Elk-M1 features a built-in voice synthesizer with a vocabulary of over 500 words. This integration intercepts those raw numerical commands and translates them into human-readable text. 

Whenever the Elk panel speaks, the integration fires an `elkm1_voice_announcement` event.

### Event Payload Structure
```json
{
    "event_type": "elkm1_voice_announcement",
    "data": {
        "source": "elk_m1",
        "raw_ids": [415, 234, 74],
        "message": "System Is Armed"
    }
}