# Auto-Purge, Terrain Regen, and Auto-Sell

RedProtect includes automated maintenance systems designed to keep server worlds clean, active, and free from abandoned player claims.

---

## Contents
* [Auto-Purge](#auto-purge)
* [Terrain Regeneration (WorldEdit)](#terrain-regeneration-worldedit)
* [Auto-Sell](#auto-sell)
* [Exemptions and Manual Controls](#exemptions-and-manual-controls)

---

## Auto-Purge

The auto-purge system automatically removes claims belonging to players who have been inactive for an extended period.

In `config.conf` under the `purge` section:

```hocon
purge {
    # Enable automated claim purging
    enabled=false

    # Players or UUIDs exempt from purge and regen
    ignore-regions-from-players=[
        "FabioZumbi12",
        "AdminUUID"
    ]

    # Delete regions if the leader has not logged in for X days
    remove-oldest=90

    regen {
        # If WorldEdit is installed, regenerate terrain instead of just unprotecting
        enable=false

        # Maximum plot area in blocks allowed to be regenerated at once
        max-area-regen=500

        # Restart server every X regions regenerated (-1 to disable)
        stop-server-every=-1

        # Temporarily enable whitelist during regen process to prevent lag exploits
        whitelist-server-regen=true
    }
}
```

When a claim is purged without regeneration, its protection is deleted, returning the blocks to the wilderness for other players to harvest or claim.

---

## Terrain Regeneration (WorldEdit)

When `purge.regen.enable` is enabled, RedProtect leverages WorldEdit to regenerate abandoned plots back to their natural state based on the original world seed.

* **Fidelity**: Restores original surface terrain, trees, water bodies, ores, and subterranean structures.
* **Progressive Queue**: Large claims are regenerated in small batches to preserve server TPS and avoid memory spikes.
* **Area Limiter**: Regions exceeding `max-area-regen` will have protection removed without triggering terrain regeneration.

### Manual Regeneration Commands
Staff members with `redprotect.command.regen` can manually restore plots in-game:

* **Regenerate Region**:
  ```
  /rp regen [regionName]
  ```
* **Undo Regeneration**:
  ```
  /rp undo [regionName]
  ```
* **Regenerate All Player Claims**:
  ```
  /rp regenall <playerName>
  ```

---

## Auto-Sell

Rather than deleting abandoned regions, server economies can automatically convert inactive properties into purchasable plots:

In `config.conf` under the `sell` section:

```hocon
sell {
    # Enable automatic listing of inactive claims
    enabled=false

    # Players or UUIDs exempt from auto-sell
    ignore-regions-from-players=[
        "FabioZumbi12"
    ]

    # Put region up for sale if the leader has not visited after X days
    sell-oldest=60
}
```

When a region is auto-sold:
* Ownership transfers to `#server#`.
* The claim is listed for purchase via economy integration.
* The original owner cannot reclaim the property for free or collect the sale proceeds.

---

## Exemptions and Manual Controls

Administrators can protect specific regions from purge and automated cleanup:

* **Server Claims**: Claims defined with `/rp define` or owned by `#server#` are permanently immune to auto-purge and auto-sell.
* **Toggle Region Purge Status**:
  ```
  /rp can-purge [regionName]
  ```
* **Check Purge-Exempt Regions Count**:
  ```
  /rp purge-limit
  ```
