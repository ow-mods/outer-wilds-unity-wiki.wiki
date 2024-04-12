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

(WIP)

## AlarmTotemTriggered
Runs every FixedUpdate step that the player is within a Dreamworld Alarm Totem's line of sight and is visible to the Totem.

## ConcealFromAlarmTotem
Runs when the player is holding an artifact in the dream world and has their artifact concealed while in the line of sight of a detector totem.
