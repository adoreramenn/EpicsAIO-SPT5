# epic's all in one, but for SPT 5.0

> **this is NOT the mod.** it's a vibecoded slop patch that makes the mod run on 5.0.
> the mod is by [EpicRangeTime](https://github.com/EpicRangeTime/EpicRangeTime-Weapons), so get it from them, thank them, and do NOT bother them if my patch is broken.

## read this or it won't work
you need, in this order:

1. **WTT-CommonLib 4.0.0**, the SPT 5.0 version. install it.
2. **the original Epic's All in One 5.0.5.** copy its `EpicsAIO` server folder into `SPT_Runtime/user/mods/`.
   do NOT copy its `BepInEx` folder. that's for SPT 4.1 and will ruin your day.
3. **the zip from releases.** extract it into your SPT folder and say yes when it asks to replace files.
4. **ShaderRelink**, unless you like your guns pink.

## what i did to it
- got the server code running on SPT 5.0 and WTT-CommonLib 4.0.x
- fixed up Badger's quests, because 5.0 wants extra info in them
- took the TA31 ACOGs out back. their optics are broken in 5.0

## what i didn't do
- port Project Refresh, the original's shader plugin. that's what ShaderRelink is for
- check every magnified scope. some might be broken the same way the TA31s were
- remove the TA31 mounts and killflash. you can still get them, there's just nothing to put them on
- touch the models. they were made for older unity versions, so some might look weird or not load

# why?
because it has a stupid amount of gun parts in it, and it didn't work on 5.0.

## for nerds
this repo only has the files i changed, based on commit `e608686`. the first command downloads the rest of the code from Epic's repo. you need git and the .NET 10 SDK.

```
dotnet msbuild get-original.proj
dotnet build EpicsAIO/EpicsAIO.csproj -c Release -p:UseLocalSpt=true -p:SPTPath=<your SPT folder> -p:WttDll=<path to WTT-ServerCommonLib.dll>
```

## for lawyers
the original code and configs are MIT, copyright EpicRangeTime, see [license-code.md](license-code.md).
my changes are [GPL-3.0](COPYING), copyright (C) 2026 adoreramenn.
the 3D assets are all rights reserved, see [LICENSE.md](LICENSE.md). none of them are in here.
