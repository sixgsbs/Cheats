# Premium Client (Stage 1: core architecture)

Packages (`dev.premium.client`):
- `core`     Module, Category, ModuleManager, SafetyGuard
- `settings` Setting, BooleanSetting, NumberSetting (ms sliders), ModeSetting
- `config`   ConfigManager (profiles, autosave, import/export)
- `modules`  one subpackage per category

Add a module: extend `Module`, `add(...)` settings, register in `PremiumClient`.
Restricted modules (`restricted=true`) only run in private (integrated) worlds.

Verify versions in gradle.properties at https://fabricmc.net/develop before building.
