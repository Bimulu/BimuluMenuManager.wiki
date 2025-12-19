# 📘 BimuluMenuManager – Fuldstændige Eksempel-menuer

Denne side indeholder **komplette, færdige menuer** til BimuluMenuManager.  
Alle eksempler er **production-ready** og viser forskellige use cases.

📁 Placér `.yml` filerne i: `plugins/BimuluMenuManager/menus/`

Kør derefter `/menu reload`

---

## 🏠 hub.yml – Hub / Navigation

```yml
id: hub
title: "<gold><bold>Hub</bold></gold>"
rows: 5

items:
  "20":
    material: COMPASS
    name: "<aqua><bold>Warps</bold></aqua>"
    lore:
      - "<gray>Åbn warp-menuen</gray>"
    actions:
      LEFT:
        run:
          - "OPEN:warps"

  "22":
    material: EMERALD
    name: "<green><bold>Shop</bold></green>"
    lore:
      - "<gray>Åbn shoppen</gray>"
    actions:
      LEFT:
        run:
          - "OPEN:shop"

  "24":
    material: REDSTONE
    name: "<yellow><bold>Settings</bold></yellow>"
    actions:
      LEFT:
        run:
          - "OPEN:settings"

  "31":
    material: BOOK
    name: "<white><bold>Ranks</bold></white>"
    actions:
      LEFT:
        run:
          - "OPEN:ranks"

  "44":
    material: BARRIER
    name: "<red>Luk</red>"
    actions:
      ANY:
        run:
          - "CLOSE"
```

---

## 🌍 warps.yml – Warp-menu
```yml
id: warps
title: "<aqua><bold>Warps</bold></aqua>"
rows: 4

items:
  "10":
    material: GRASS_BLOCK
    name: "<green>Spawn</green>"
    actions:
      LEFT:
        run:
          - "PLAYER:warp spawn"
          - "CLOSE"
      RIGHT:
        run:
          - "MESSAGE:<yellow>Warp: spawn</yellow>"

  "12":
    material: OAK_BOAT
    name: "<gold>Market</gold>"
    actions:
      LEFT:
        run:
          - "PLAYER:warp market"
          - "CLOSE"

  "31":
    material: ARROW
    name: "<gray>Tilbage</gray>"
    actions:
      LEFT:
        run:
          - "OPEN:hub"
```

---

## ⚙️ settings.yml – Settings & Permissions

```yml
id: settings
title: "<yellow><bold>Settings</bold></yellow>"
rows: 3

items:
  "11":
    material: NOTE_BLOCK
    name: "<gold>Spil lyd</gold>"
    actions:
      LEFT:
        cooldown: "3s"
        cooldown_fail:
          - "MESSAGE:<red>Vent %cooldown_remaining%</red>"
        run:
          - "SOUND:ENTITY_EXPERIENCE_ORB_PICKUP:1:1"

  "13":
    material: FEATHER
    name: "<aqua>Fly (VIP)</aqua>"
    actions:
      LEFT:
        conditions:
          all:
            - "PERMISSION:bimulumenumanager.vip"
        run:
          - "PLAYER:fly"
          - "MESSAGE:<green>Fly toggled.</green>"
        fail:
          - "MESSAGE:<red>Du er ikke VIP.</red>"

  "15":
    material: ARROW
    name: "<gray>Tilbage</gray>"
    actions:
      LEFT:
        run:
          - "OPEN:hub"
```

---
## 💰 shop.yml – Shop (Vault + Cost + Cooldown)