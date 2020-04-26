Adding to the Toolkit Quick Menu is easy through your own addon.

First make a Def file to define your addon in ToolkitCore.

**[Addon.xml](https://github.com/hodldeeznuts/ToolkitCore/blob/master/toolkitcore/Defs/Addon.xml)**
```
<Defs>
  <ToolkitCore.Models.ToolkitAddon>
    <defName>ToolkitCore</defName>
    <label>ToolkitCore</label>
    <menuClass>ToolkitCore.AddonMenu</menuClass>
  </ToolkitCore.Models.ToolkitAddon>
</Defs>
```

Make sure to change the `menuClass` property to your Method you define in the next step.

Create a class that uses interface `ToolkitCore.Interfaces.IAddonMenu` which a MenuOptions method. You can add multiple FloatMenuOptions to a list that will be used in the Quick Menu. Use them to open a new window or execute an action.

**[AddonMenu.cs](https://github.com/hodldeeznuts/ToolkitCore/blob/master/toolkitcore/AddonMenu.cs)**
```
        List<FloatMenuOption> IAddonMenu.MenuOptions() => new List<FloatMenuOption>
        {
            new FloatMenuOption("Settings", delegate ()
            {
                Window_ModSettings window = new Window_ModSettings(LoadedModManager.GetMod<ToolkitCore>());
                Find.WindowStack.TryRemove(window.GetType());
                Find.WindowStack.Add(window);
            }),
            new FloatMenuOption("Message Log", delegate()
            {
                Window_MessageLog window = new Window_MessageLog();
                Find.WindowStack.TryRemove(window.GetType());
                Find.WindowStack.Add(window);
            }),
            new FloatMenuOption("Help", delegate()
            {
                Application.OpenURL("https://github.com/hodldeeznuts/ToolkitCore/wiki");
            })
        };
```