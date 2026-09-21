I started M33kAuras mainly for my own use and guildies. Feel free to use it. WeakAuras is a huge addon, and I can't promise that every feature or old Aura will work correctly.

The WeakAuras developers weren't wrong about its design being incompatible with secret values. A lot of what we used to do depends on checking information that addons can no longer check. But some things are still possible, including displaying secret values, and that's why I started working on this fork.

M33kAuras currently supports Midnight and Forever. The original notes are in [PR #8](https://github.com/m33shoq/M33kAuras/pull/8); the information below includes changes made since then.

# Secret values

The frustrating part is that you need to know when information is supposed to be secret. An Aura can work outside combat and stop matching its trigger settings once restrictions become active. Being able to show a cooldown doesn't mean we can check how much time is left on it.

The aim is to make things work where the available APIs allow it. When a trigger can't check a secret value, a filter that needs that value won't match. This means some familiar options won't work in all situations, even when the trigger can still display the information.

The **Secret values** descriptions in trigger options explain those limits. For how secrets work in Lua, see [Secret Values](https://warcraft.wiki.gg/wiki/Secret_Values) on Warcraft Wiki.

# Triggers

* **Auras:** Secret auras can't be tracked by the Aura trigger. Non-secret auras can still be found during restrictions by selecting their names or exact spell IDs. These lookups may only find one instance of an aura with that name or ID.
* **Spell Cooldowns:** Secret cooldowns and counts can be displayed, but options that need to check those values won't work while the cooldown is secret. Spell Usable can ignore cooldown and charge requirements with **Ignore Spell Cooldown/Charges**. Spell Activation Overlay is also useful for tracking procs.
* **Casts:** Names, icons and progress can be displayed when secret. Filters that need secret cast information won't match.
* **Totems:** Totem presence can be tracked, and secret names, icons and progress can be displayed. Filters that need secret totem information won't match.
* **Power:** Secret power can be displayed, but a check like `power > 30` won't work when that power value is secret.
* **Threat and Character Stats:** These work with the information available. A filter won't match if the value it needs is secret or unavailable.
* **Items:** Item triggers should generally work as before.
* **Removed triggers:** Health, Combat Log, Range Check and Assisted Combat Next Cast. Custom Combat Log events aren't supported either. Swing Timer is available on Forever.

Aura, cooldown and cast options have searchable lists of never-secret spells. Check the list for the information you want to track: a never-secret cooldown doesn't mean the spell's aura is also never secret.

**Secret Restrictions Active** is available as a load option and in the Conditions trigger. It tracks the general aura/cooldown restrictions, rather than whether a particular spell or value is secret.

# Displaying secret progress

* `progressType = "durationObject"` supports [duration objects](https://warcraft.wiki.gg/wiki/ScriptObject_DurationObject) in Text, Icon and Progress Bar. It works similarly to timed progress, but doesn't support adjusting minimum or maximum progress.
* Ordinary `"timed"` progress still requires non-secret `duration` and `expirationTime` values.
* Progress Bars accept secret `value` and `total` fields for `"static"` progress. Adjusting minimum and maximum progress has limitations when those values are secret.
* Bar overlays (`additionalProgress`) support secret values and duration objects. Normalized bounds let you specify a fraction of the bar without calculating against its duration. Overlays are clipped to the bar, and negative relative offsets aren't applied.
* Bar ticks also support secret static progress and duration objects.
* Supported **(Boolean)** color and alpha properties can use secret booleans. Ordinary conditions that check secret values won't match.

See [TSU Progress information](Trigger-State-Updater-%28TSU%29#progress-information), [Overlays](Trigger-State-Updater-%28TSU%29#overlays) and [custom Overlay Info](Custom-Code-Blocks#overlay-info) for the fields you can use.

There are also some display limitations. Secret text can prevent automatic sizing, which can affect Dynamic Group positioning. Time text can't change decimal precision based on a secret remaining time, and a spark can't be hidden based on whether secret progress is full or empty.

# Older Auras and documentation

If you want to start fresh after migration from WeakAuras, run:

```lua
/run M33KAURAS_WIPE_ALL_SETTINGS()
```

This opens a confirmation to clear all M33kAuras aura settings and its archive, including anything copied from WeakAuras, and disable further migration. It also removes Auras you created or imported afterwards. Your original WeakAuras saved variables aren't changed.

Importing an Aura doesn't make its custom code compatible with the current APIs. Some Auras can be adapted; others depend on information that is no longer available.

Much of this wiki comes from WeakAuras. Pages marked **OUT OF DATE** are kept for reference, but their examples and advice may no longer apply to M33kAuras.
