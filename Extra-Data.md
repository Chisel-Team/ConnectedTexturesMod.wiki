# Extra Data

This page describes all the different things that can be supplied in the `extra` block in the CTM json data. Different texture types use this data differently, but some things can be applied to all.

## Global Data

All texture types can have `light` data provided. The syntax is as follows:

```
extra
  └─ light : Fullbright. Can be either a number (0-15) or an object. When using an object, block and sky light can be supplied separately.
       ├─ block : Ranged from 0 to 15. Applies artificial lighting. (Light from torches, glowstone, etc)
       └─ sky : Ranged from 0 to 15. Applies daylighting. (Light as if sun-lit in the Day cycle)
```

Providing this will cause that texture to "glow" brighter than the current light level. If the current light level is above the provided value, nothing will change.