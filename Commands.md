By default, xAdmin comes with a handful of basic commands:

## Chat

### Mute
**Desc:** Used to chat mute the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Unmute
**Desc:** Used to chat unmute the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Gag
**Desc:** Used to voice mute the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Ungag
**Desc:** Used to voice unmute the target

| Arguments | Type |
| ---------- |------|
| target | ply |


## Discipline

### Kick
**Desc:** Used to kick the target

| Arguments | Type |
| ---------- |------|
| target | ply |
| reason | string |

### Ban
**Desc:** Used to ban the target

| Arguments | Type |
| ---------- |------|
| target | ply |
| time | string/integer |
| reason | string |

### Unban
**Desc:** Unban the provided id

| Arguments | Type |
| ---------- |------|
| targetid | string |


## Fun

### Cloak
**Desc:** Used to cloak the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Uncloak
**Desc:** Used to uncloak the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Freeze
**Desc:** Used to freeze the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Unfreeze
**Desc:** Used to unfreeze the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Setmodel
**Desc:** Used to set the target's model

| Arguments | Type |
| ---------- |------|
| target | ply |
| model | string |


## Groups

### Setgroup
**Desc:** Used to set the target's group

| Arguments | Type |
| ---------- |------|
| target | ply |
| group | string |

### Getgroup
**Desc:** Used to get the target's group

| Arguments | Type |
| ---------- |------|
| target | ply |


## Teleport

### Bring
**Desc:** Used to bring the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Return
**Desc:** Used to return the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Goto
**Desc:** Used to goto the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Revtp
**Desc:** Revives and brings the target

| Arguments | Type |
| ---------- |------|
| target | ply |


## Util

### Noclip
**Desc:** Used to initiate noclip

| Arguments | Type | Optional |
| ---------- |------|------|
| target | ply | Yes |

### Health
**Desc:** Used to set the target's health

**Aliases:** hp

| Arguments | Type |
| ---------- |------|
| target | ply |
| amount | integer |

### Armor
**Desc:** Used to set the target's armor

| Arguments | Type |
| ---------- |------|
| target | ply |
| amount | integer |

### God
**Desc:** Used to god the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Ungod
**Desc:** Used to ungod the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Slay
**Desc:** Used to kill the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Revive
**Desc:** Used to revive the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Respawn
**Desc:** Used to force respawn the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Strip
**Desc:** Used to strip the target

| Arguments | Type |
| ---------- |------|
| target | ply |

### Give
**Desc:** Used to give the target a weapon

| Arguments | Type |
| ---------- |------|
| target | ply |
| weapon | string |



## Misc

### Cleardecals
**Desc:** Used to clear everyone's decals

| Arguments | Type |
| ---------- |------|

### Freezeprops
**Desc:** Used to freeze all props

| Arguments | Type |
| ---------- |------|

### Steamid
**Desc:** Used to get the target's SteamID64

**Aliases:** sid, id

| Arguments | Type |
| ---------- |------|
| target | ply |