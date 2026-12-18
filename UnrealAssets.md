# Unreal assets

These apply to every Unreal Engine project that follows DevConventions. Names in angle brackets, such as `<Prefix>`, are brand values; see [`Branding.md`](Branding.md).

## Names

- **Type prefixes and suffixes** follow [Epic's recommended asset naming](https://dev.epicgames.com/documentation/en-us/unreal-engine/recommended-asset-naming-conventions-in-unreal-engine-projects): `BP_`, `ABP_`, `WBP_`, `DA_`, `M_`, `MI_`, `SM_`, `T_` and so on.
- **No `<Prefix>` in an asset name.** The plugin's mount point already says who owns the asset (`/<Prefix>Core/…`), so the prefix only makes the name longer: `M_HandTranslucent`, not `M_<Prefix>HandTranslucent`. This covers every kind of asset, including maps and data assets.
- **Name it for what it is or does,** not for the class it comes from. A data asset that configures tracked hands is `DA_TrackedHandConfig`, even though its class is `U<Prefix>TrackedHandConfig`.
- **One exception: a Blueprint named for its parent class** keeps the prefix, because the class name is the name: `BP_<Prefix>Pawn` for `A<Prefix>Pawn`. It lets the stock Blueprint stand apart from a project's own `BP_Pawn` in class pickers and logs. Any other Blueprint, including a child of one of these, an animation Blueprint or a widget Blueprint, takes a plain name: `ABP_Hand_Base`, `BP_HandOrb`.
- **A map's built lighting data** keeps the map's name (`Showroom_Office_BuiltData`), which the editor sets when it renames the map.
- **Actor labels and outliner folders** describe the object (`Floor`, `WorkTable`) and carry no prefix either.
