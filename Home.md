# Welcome to the SCPSL-ModLoader wiki!
HarmonyPatchs will be autoinjected!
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
