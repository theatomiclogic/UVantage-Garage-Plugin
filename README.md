# UVantage Garage: vehicles as toy cars

A garage plugin for Unturned servers. Vehicles become toy cars that players keep in car cases. Take one out, throw it on the ground, and it unfolds as a hologram into the real vehicle.

**[Download UVantage-Garage-Plugin.zip](../../releases/latest/download/UVantage-Garage-Plugin.zip)**

By downloading, you agree to the [UVantage Terms of Service](https://uvantage.net/terms).

![The three car cases](images/cases.png)

![The menu of a full case](images/menu.png)

![A vehicle unfolding](images/hologram.png)

| Case | Holds | Size in the inventory |
|---|---|---|
| Small Car Case | 3 cars | 2 x 2 |
| Tire Car Case | 7 cars | 3 x 3 |
| Display Car Case | 20 cars | 5 x 3 |

## Install

You need an Unturned server with RocketMod.

1. Unzip the download into `Servers/<YourServer>/`:
   - `Rocket/Plugins/AtomicGarage.dll` is the plugin. Only the server needs it.
   - `Bundles/AtomicGarage/` is the mod with the toys, cases and holograms. **The server and every player need it.**
2. Get the mod to the players. There is no Workshop page for it yet.
   - Real server: upload the `AtomicGarage` folder to the Steam Workshop and add the file id to `File_IDs` in `Servers/<YourServer>/WorkshopDownloadConfig.json`. Then remove the copy in `Bundles/`.
   - Test on your own PC: copy the folder to `Unturned/Bundles/Workshop/Content/` too and restart the game.
3. Give players the permission in `Rocket/Permissions.config.xml`. Admins get `garage.admin`.
   ```xml
   <Permission Cooldown="0">garage</Permission>
   ```
4. Restart the server. The log should say `AtomicGarage 1.1.0: ... 63 vehicles with a toy of their own`.

**Updating?** Replace the plugin and the mod together, on the server and for the players. Settings and stored cars stay.

## Play
- Craft a case (metal scrap, bars, sheets and cloth) or get one from an admin.
- Lock your vehicle, look at it or sit in it, and type `/garage`. It folds up into your case, with fuel, damage, paint, skin, tyres, battery, turret ammo, the trunk, and everything built on it: boxes with their loot, gun racks, sentries, generators with their fuel, signs, plants, mannequins and so on. All of it is back at the same place when you throw the toy.
- Equip the case: a menu opens with a picture, the name, the fuel and the condition of every car in it. Click a car and it is in your hand. Throw it.
- `/garage crate` opens the case like a crate instead, for dragging cars around or from one case into another.
- Changed your mind? Put the toy away without throwing it and it is back in its case.
- Toy cars cannot be loose in the pockets, on the ground or in a crate. The case can: whoever has the case has the cars.

| Command | What it does |
|---|---|
| `/garage` | stores the vehicle you look at or sit in, otherwise lists your cars |
| `/garage open` | opens the menu of your case (`/garage open 2` = your second case) |
| `/garage crate` | opens your case like a crate, to sort cars |
| `/garage list` | all your toy cars with fuel and condition |
| `/garage out <number or name>` | unfolds a car in front of you without throwing it. Also works in safe zones where throwing is off |
| `/garage give <player> <vehicle>` | admin: a full new car in the player's case |
| `/garage case <small, medium or large> [player]` | admin: a case |
| `/garage restore <player>` | admin: brings back cars whose case disappeared. Also takes cars out of a case that lies in a crate or that an offline player has, so only use it when the case is really gone |

## Settings (`Rocket/Plugins/AtomicGarage/AtomicGarage.configuration.xml`)
| Setting | Standard | Meaning |
|---|---|---|
| Hologram | Film | `Film`: about 7.5 seconds until the vehicle is real. `Quick`: the same in about 3 seconds |
| StoreRange | 7 | how far away the vehicle may be, in metres |
| StoreCooldownSeconds | 3 | pause between two stored vehicles |
| MaxStoreSpeed | 2 | faster vehicles cannot be stored |
| RequireOwnership | true | only vehicles locked to you |
| AllowGroupCars | true | also vehicles locked to your group |
| StoreFromDriverSeat | true | `/garage` works while you sit in it |
| KeepTrunkItems, KeepBarricades | true | false: trunk items fall out, things built on the vehicle are destroyed |
| LockWhenDeployed | true | the new vehicle is locked to the player who threw it |
| OnlyOwnerCanUse | false | true: a stolen case is useless to the thief |
| AllowNewToys | true | toy items from shops, kits or `/i` become a full new vehicle. Set to false if players can get these items too easily |
| GiveStarterCase | false | every player gets one small case the first time |
| CaseMenu | true | false: equipping a case opens it like a crate, without the menu |
| BlockedVehicles | empty | ids, GUIDs or names: `<Vehicle>tank</Vehicle>` |

The mod is silent: neither the toys nor the hologram have sounds of their own.

All messages can be translated in `AtomicGarage.en.translation.xml`.

## Any vehicle, also from other mods
Every vehicle on the server works at once. All 63 standard vehicles have a model of their own, in many paint colours. Cars that the game paints in a random colour get the nearest of 16. In the menu every vehicle has a picture of itself. A modded vehicle first looks like a general toy car, bike, plane, helicopter, blimp, boat or train, and its hologram is stretched to its size. It still becomes the right vehicle.

**The plugin then makes the real toys by itself.** After the start it looks for vehicles without a toy of their own, builds toy, icon, menu picture and hologram for them mod by mod in the background. Your part:
1. Install **Unity 2022.3.62f3** (free, with Unity Hub) on the server's computer. Without it everything works, but modded vehicles keep the general look.
2. Wait. About 30 to 45 seconds for 12 to 30 vehicles. The server log says `toys for 23 of 23 vehicles from <mod> are built`.
3. Players need the finished toys too, because the game only shows models it has on disk. Upload the folders in `Rocket/Plugins/AtomicGarage/Toys/Packs/` to the Steam Workshop (all in one file is fine) and add the file id to `WorkshopDownloadConfig.json`. From the next start on they are used. They hold copies of the vehicle models, so ask the makers of those mods first.

Playing on the same computer? Set `GameFolder` to your Unturned folder and the plugin copies the toys there and uses them at once, as soon as no player is online. Restart the game to load them.

| Setting | Meaning |
|---|---|
| AutoToys | false: modded vehicles keep the general look |
| VehicleIconUrl | only for servers without Unity: web address of your own vehicle pictures for the menu, for example `https://example.com/icons/{id}.png`. `{id}`, `{guid}` and `{workshop}` (the mod's file id) are filled in. Used only for vehicles without a toy of their own. Empty = the general picture. Players who switched off web images in the game do not see them |
| UnityPath | path of `Unity.exe` if it is not in the usual place |
| GameFolder | your own Unturned folder, only for playing on the server's computer |
| FirstToyId | first item id for these toys (standard 40000). Ids in use are skipped |

A vehicle whose model cannot be read is listed in `Toys/failed.txt` and keeps the general look.

## Something does not work?
The server log has a line for every step: `<player> was told: ...`, `opened a case`, `threw <car>`, `hologram <name> for <vehicle> at <place>, players near it: <number>`.

## Good to know
- Item ids 52510-52869 belong to this mod. Cases: 52510 small, 52511 tire, 52512 display.
- The garage is saved at the same moment as the world. After a crash both go back to the same point, so no car exists twice or gets lost.
- A dropped case that the server cleans up does not destroy the cars. They move into the player's next case with room.
- The menu is light: all pictures of a mod lie on one sheet, and a full case of 20 cars is about 60 small messages, sent once when it opens.
- The mod is built and tested for Windows. Players on Linux or Mac may see wrong colours or no hologram.
- Trains only work next to tracks, and only the train that belongs to the map. Cars do not open on water, boats do.

## Help

Questions or bugs: open an issue here, or ask in the [UVantage Discord](https://discord.gg/NuktZyWCWX).

## Terms

By using this you agree to the [UVantage Terms of Service](https://uvantage.net/terms). The toy models of the standard vehicles are made from Unturned's own models, which belong to Smartly Dressed Games.
