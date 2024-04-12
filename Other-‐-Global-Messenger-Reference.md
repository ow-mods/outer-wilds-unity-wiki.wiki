# Global Messenger Callbacks

Outer Wilds has a built-in global event system called Global Messenger, which you can reference quite easily using the static function:

```cs
GlobalMessenger.AddListener("EnterConversation", () => {
// run some callback here that will run when you enter a conversation
});
```

Sometimes a callback will have variables associated with them that you'll need to add for the callback to work, and you'll want to plug them into your callback.

```cs
GlobalMessenger<string, bool>.AddListener("DialogueConditionChanged", OnDialogueConditionChanged);

private void OnDialogueConditionChanged(string condition, bool state)
{
// callback
}
```

You can also fire your own events by using `GlobalMessenger.FireEvent("SomeString")` but keep in mind that since events are all strings and not references, you should make sure your event has a unique name that won't accidentally be used by other mods.

The following is a list of known GlobalMessenger callbacks, when they're actually called, and the types associated with the callbacks.

(WIP - this information is incomplete, and may be missing situations where these events are called)

## AlarmTotemTriggered
Fired every FixedUpdate step that the player is within a Dreamworld Alarm Totem's line of sight and is visible to the Totem.

## BigBangHelmetCrack
Fired when the player's helmet is cracked at the end of the game.

## BreakPlayerForceAlignment
Fired when the player is no longer aligned with a force volume.

## ChangeGUIMode
Fired when the GUI Render Mode is changed.

## ConcealFromAlarmTotem
Fired every FixedUpdate step when the player is holding an artifact in the dream world and has their artifact concealed while in the line of sight of an Alarm Totem.

## CometDestroyed
Fired when the Interloper is destroyed near the end of the loop.

## DeathSequenceComplete
Fired when the player dies in a way that ends the current loop.

## DebugWarpVessel
Fired when you press a specific key code (E + U) while debug input is enabled.

## DialogueConditionsReset
Fired at the beginning of the time loop when all non-persistent dialogue conditions are reset.

## EnableBigHeadMode
Fired when the player eats an expired marshmallow, or teleports to the Eye of the Universe on the same cycle that they had eaten one.

## EndFastForward
Fired when the player stops dozing off at a campfire.

## EndViewingProjector
Fired when the player stops looking at a Vision Staff projection (including the Prisoner vault).

## EnterConversation
Fired when the player enters dialogue with an NPC or sign.

## EnterCloak
Fired when the player enters a cloaking field (such as the Stranger's, or a New Horizons cloaking field) at the end of the first frame the player enters one.

## EnterDarkZone
Fired when the player enters a dark area, such as a cave, where all ambient lights and fog should be disabled.

## EnterDreamWorld
Fired when the player enters the Dreamworld by any means.

## EnterFlashlightPromptTrigger
Fired whenever the player enters a trigger that causes the Flashlight prompt to appear in the center of the screen.

## EnterSatelliteCameraMode
Fired when the satellitecam input mode is enabled. A ton of different things listen to this, even interactables that have nothing to do with the satellite.

## ExitConversation
Fired when the player stops talking to an NPC or sign.

## ExitDarkZone
Fired when the player exits a dark area, such as a cave, and re-enables ambient lights and fog.

## ExitFlashlightPromptTrigger
Fired whenever the player exits a trigger that causes the Flashlight prompt to appear in the center of the screen.

## ExitRoastingMode
Fired when the player steps out of a campfire or dies, to stop them from playing the roasting animation and sound effects.

## ExitSatelliteCameraMode
Fired when the satellitecam input mode is disabled and normal input is re-enabled.

## FakePlayerMeditationDeath
Fired when the player tries to meditate near a Stranger campfire while holding an artifact and they wake up in the Dreamworld.

## FlashbackStart
Fired when the end of loop flashback begins

## GhostsAwoken
Fired when a set of Ghost Birds have their AI activated

## IdentifySignal
Fires when the player learns a signal with their Signalscope. (todo only the first time?)

## InitPlayerForceAlignment
Fired when the player first starts to be aligned by a force volume.

## MemoryUplinkComplete
Fired when the end of loop flashback is finished.

## OnModelRocketShipDestroyed
Fired when Mica's model ship is destroyed by launching it into the sun or Hollow's Lantern (this is the same time the player would be granted the Mica's Wrath achievement).

## PlayerDreamWarp
Fired when the player enters a different area in the Dreamworld via a DreamWarpVolume.

## PlayerEnterBlackHole
Fired when the player enters a black hole that has an exit white hole, and the player is not inside their ship or a Nomai shuttle.

## PlayerEscapedTimeLoop
Fired when the player has escaped the Time Loop (todo what does this mean, looks like pulling the AWC out of the ATP?)

## PlayerFogWarp
Fired when the player enters a Dark Bramble Fog Warp volume to transition between nodes while in their ship.

## PlayerGrabbedByGhost
Fired when the player is grabbed by a Ghost Bird, before they are woken up.

## PlayerReleasedByGhost
Fired when a Ghost Bird is no longer holding the player.

## PlayerRepositioned
Fired when the player enters a Dark Bramble Fog Warp Volume to transition between nodes while not in their ship.

## PlayerResurrection
Fired when the player death is prevented, except when meditation fails at a Stranger campfire.

## ShipDestroyed
Fired when the player's ship is destroyed in a destruction volume.

## StartFastForward
Fired when the player starts to doze off at a campfire.

## StartViewingProjector
Fired when the player enters a Vision Torch's projection (includes the Prisoner Vault)

## StopSleepingAtCampfire
Fired when the player stops dozing off, either manually or automatically.

## StopSleepingAtDreamCampfire
Fired when the player stops dozing off at a Stranger campfire and is not transported to the Dreamworld.

## TriggerDeathByDreamworldEscape
Fired when the player ends the game by dying and entering the Dreamworld, getting the "You can't wake up" ending.

## TriggerDeathByQuantumMoon
Fired when the player ends the game at the sixth location and gets the "Your journey has reached its end" ending.

## TriggerDeathByRingworldEscape
Fired when the player ends the game inside the Stranger and gets the "Lone Inhabitant on an abandoned world" ending.

## TriggerDeathByVoid
Fired when the player ends the game by surviving the supernova, getting the "You drift until your ship's supplies are depleted" ending.

## TriggerFlashback
Fired when the end-of-loop flashback is told to run.

## TurnOffFlashlight
Fired when the player's flashlight is turned off.

## TurnOnFlashlight
Fired when the player's flashlight is turned on.

## WarpPlayer
Fired when the player is moved into the Dreamworld, before EnterDreamworld is called.