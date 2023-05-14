## Gameplay
- `xiamomc.morph.morph`: Determines whether a player could disguise itself
  - Default: `true`
- `xiamomc.morph.unmorph`: Determines whether a player could undisguise itself
  - Default: `true`

- `xiamomc.morph.mirror`: Determines whether a player could use features from InteractionMirror
  - Default: `true`
- `xiamomc.morph.mirror.immune`: Determines whether a player could immune from InteractionMirror
  - Default: `unset`

- `xiamomc.morph.headmorph`: Determines whether a player can disguise itself using heads
  - *Hold a skull then **Sneak + Right Click** to use this feature*
  - Default: `true`

- `xiamomc.morph.chatoverride`: Determines whether a player could use ChatOverride
  - Default: `true`
- `xiamomc.morph.chatoverride.reveal`: Determines whether a player should be revealed for the real owner if someone sends a message with ChatOverride
  - Default: `true`

- `xiamomc.morph.skill`: Determines if a player could activate skills
  - ***Abilities don't get affected, however.***
  - Default: `true`

- `xiamomc.morph.request.send`: Determines if a player can send exchange requests
  - Default: `true`
- `xiamomc.morph.request.accept`: Determines if a player can accept exchange requests
  - Default: `true`
- `xiamomc.morph.request.deny`: Determines if a player can deny exchange requests
  - *Players can still hang the request until it timed out.*
  - Default: `true`

## Management
- `xiamomc.morph.query`: Determines whether a player could check for someone's disguise state
  - Default: `unset (default to op)`
- `xiamomc.morph.toggle`: Determines whether a player could toggle plugin options through the command
  - Default: `unset (default to op)`
- `xiamomc.morph.reload`: Determines whether a player could reload this plugin through the command
  - Default: `unset (default to op)`

- `xiamomc.morph.manage.grant`: Determines whether a player could grant disguises to others
  - Default: `unset (default to op)`
- `xiamomc.morph.manage.revoke`: Determines whether a player could revoke disguises from others
  - Default: `unset (default to op)`
- `xiamomc.morph.manage.morph`: Determines whether a player could change someone's current disguise
  - Default: `unset (default to op)`
- `xiamomc.morph.manage.unmorph`: Determines whether a player could forcibly undisguise someone
  - Default: `unset (default to op)`