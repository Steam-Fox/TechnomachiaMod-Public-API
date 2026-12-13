# TechnomachiaMod-Public-API
Public API for Technomachia, providing developers with access to the mod's systems and integration capabilities.

## Overview
Work in progress.

## Requirements
Work in progress.

## Installation
Work in progress.

## Integration Guide

### Initialization Timing

All API calls must be performed after all mods have been loaded but before `PostSetupRecipes`.

Technomachia uses `PostSetupRecipes` as its final integration point for processing compatibility and registered damage classes.

Calling the API methods after this stage may result in incomplete registration or incorrect integration. Mods that miss this initialization window may be considered **not integrated** by Technomachia.

**Recommended timing:** Perform all Technomachia API calls after all mods have been loaded and before `PostSetupRecipes`.

### Obtaining the Mod Reference

To access Technomachia's public API, you must first obtain a reference to its `Mod`instance.

This can be done using `ModLoader.Mods.GetMod()`:

```csharp
Mod techno = ModLoader.Mods.GetMod("Technomachia");
```

Once obtained, the reference can be used to invoke Technomachia's public API through `Mod.Call()`.

```chsarp
techno.Call("MethodName", ...);
```

### Call API

Technomachia exposes its public API through the `Technomachia.Call()` method.

API operations are identified by their respective method names, which must be provided as the first argument.

**General syntax:**

```csharp
Technomachia.Call("MethodName", ...);
```

All calls must follow the initialization timing requirements described above.

#### RegisterDamageClass

Registers a custom damage class into Technomachia's damage class systems.

This method allows external mods to integrate their own or other mods damage classes with Technomachia, assigning them an existing or custom damage path and providing the necessary display information.

**Call identifier:** `RegisterDamageClass`.

**Syntax:**
```csharp
Technomachia.Call(
  "RegisterDamageClass",
  modName,
  damageClass,
  path,
  internalPathName,
  displayName,
  fullName,
  description,
  isSelectable,
  icon
);
```

**Parameters:**

|Name|Type|Required|Description|
|---|---|---|---|
|`modName`|`string`|Yes|The name of the mod registering the damage class.|
|`damageClass`|`DamageClass`|Yes|The damage class to register.|
|`path`|`LocalizedText`|Yes|The localized name of the damage path the class belongs to.|
|`internalPathName`|`string`|Yes|The internal code name of the damage path.|
|`displayName`|`LocalizedText`|Yes|The localized display name of the damage class|
|`fullName`|`string`|Yes|The full name associated with the damage class, such as `DamageClass.Melee.FullName`.|
|`description`|`LocalizedText`|Yes|The localized description of the damage class.|

**Optional arguments:**

|Name|Type|Required|Description|
|---|---|---|---|
|`isSelectable`|`bool`|No|Determines whether the damage class can be selected. Defaults to `true`.|
|`icon`|`Texture2D`|No|The texture used as the damage class icon. Defaults to `null`.|

#### RegisterNoCompat

Registers an incompatibility between the calling mod and another mod.

This operation allows external mods to declare incompatibilities with other nods through Technomachia's compatibility system.

**Call identifier:** `RegisterNoCompat`.

**Syntax:**

```csharp
techno.Call(
  "RegisterNoCompat",
  modName,
  incompatModName
);
```

**Required arguments:**

|Name|Type|Description
|---|---|---|
|`modName`|`string`|The name of the mod registering the incompatibility.|
|`incompatModName`|`string`|The name of the mod being registered as incompatible.|

## Examples
Work in progress.

## Compatibility
Work in progress.

## Versioning
Work in progress.

## License
Work in progress.
