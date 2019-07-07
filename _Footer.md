Example for Plugin:
```CSharp
static class Mod
  {
    public static void OnLoad()
    {
      GameConsole.Console.singleton.AddLog("Example Mod is Work", Color.green, false);
    }
  }
```
HarmonyPatchs will be autoinjected!