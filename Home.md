Welcome to the ha_int_elkm1 wiki!

Copy info from Gemini to ensure we get as best of data read as possible.


If you are using Alarmo as the primary "brain" for your home security logic, adding these advanced Elk commands bridges a massive gap between Home Assistant's software ecosystem and your hardwired hardware.

Because Alarmo typically prefers to manage its own states, timers, and bypasses internally, the physical Elk-M1 panel can easily fall out of sync if it rejects a command or doesn't know why Alarmo triggered. Here is how these specific features directly supercharge Alarmo's usability:

1. Virtual Zone Triggering (zt) - The Game Changer
This is the single most valuable feature for Alarmo users. Alarmo is fantastic at grouping non-Elk entities into security zones. For example, if your UniFi cameras detect a person in the backyard, or a Home Assistant-native water sensor detects a leak, Alarmo will trigger its own internal alarm state.

However, Alarmo cannot natively fire the physical sirens wired to your Elk panel, nor can it alert the central station monitoring your Elk system. By implementing the zt command as a service, you can configure an Alarmo Action to trigger a "dummy" hardwired zone on the Elk panel. This instantly forces the Elk panel into a full hardware alarm, bridging your modern smart home sensors directly into your legacy central station dialer.

2. Force Arming (a9, a:) - Fixing the Sync Issue
Alarmo has an excellent built-in feature to force-arm the system and automatically bypass open sensors (like a cracked window).

The problem arises when Alarmo sends a standard "Arm" command to the Elk panel while a zone is open. The Elk panel will silently reject the command for safety reasons. Home Assistant thinks the house is armed, but the physical panel is disarmed. By exposing the Elk's native Force Arm commands, you can configure Alarmo to use elkm1.arm_away_force instead of the standard arming service, ensuring the Elk hardware perfectly mirrors Alarmo's bypass logic.

3. Alarm Memory (AM) - Preventing Silent Failures
If the Elk panel was previously triggered, it holds an "Alarm Memory" state that must be cleared via a keypad before it allows itself to be armed again. If you attempt to arm via Alarmo while the Elk has an active alarm memory, the command drops into a black hole.

By exposing the AM state to Home Assistant, you can build a condition into Alarmo (or a Node-RED flow) that checks this attribute. If true, the automation can automatically send a command to clear the memory before sending the arming command, ensuring a smooth, error-free arming process every time you leave the house.

4. Entry/Exit Timers (EE) - Unified Dashboard Experience
Alarmo runs its own entry and exit countdown timers. If you arm the system using Alarmo via a wall-mounted tablet, the dashboard countdown works perfectly. But if Joanie arms the system using the physical Elk keypad by the garage door, Alarmo doesn't know a countdown has started; it only knows the state changed after the timer expires.

By capturing the Elk's EE broadcasts, you can create a unified dashboard experience. Regardless of whether the system is armed via Home Assistant or a physical keypad, your UI can instantly intercept the timer event and display the exact seconds remaining.

To get started on Phase 1 and intercept these broadcasts, we need to look at how the underlying library is handling the incoming serial stream. Are you already using custom callback handlers in the integration to catch specific ASCII strings, or will we need to map the AM and EE protocol definitions into the elkm1_lib library itself first?