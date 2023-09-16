Looking for example at `AllBlackboardDefinitions` whether on [cyberdoc](https://jac3km4.github.io/cyberdoc/#16281) or directly on [RED4ext.SDK](https://github.com/WopsS/RED4ext.SDK/blob/3a41c61f6d6f050545ab62681fb72f1efd276536/include/RED4ext/Scripting/Natives/Generated/game/bb/AllScriptDefinitions.hpp) can lead to question its size and memory management, and generally speaking how it works when using:

```swift
@addField(PlayerStateMachineDef)
public let AnotherBoardDefinition: BlackboardID_Uint;
```

but also when inheriting, e.g. from existing classes.

All credits to psiberx on Discord:

![Screenshot 2023-09-16 123245](https://github.com/cyb3rpsych0s1s/4ddicted/assets/21016014/9d3ea3b3-b1eb-41e7-88e6-7c8c54175a11)

And the previous discussion:

![Screenshot 2023-09-16 123921](https://github.com/cyb3rpsych0s1s/4ddicted/assets/21016014/2830fe33-376a-4ec9-a9ff-373a7effd45d)



