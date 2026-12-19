# 12. Graphics

## Every shader is inside the exe [V]

`AC4BFSP.exe` embeds **942 DXBC shaders** (7.4 MB, file offsets `0x1A39EA0..0x2188198`): 353 PS 4.0,
400 PS 4.1, 23 PS 5.0, 93 VS 4.0, 7 VS 4.1, 12 VS 5.0, 40 CS 5.0, plus a few HS/DS/GS. All carry RDEF
reflection, so cbuffer and variable names are readable. Shaders are created from bytecode pointers
in `.rdata`, so a hash-based swap at `ID3D11Device::Create*Shader` (the 3DMigoto method) can replace
any of them.

## One global constant layout [V]

682 of the 942 shaders share the first ~2 KB of cbuffer `$Globals` (b0) at identical offsets. The
lighting inputs are all there:

| Offset | Variable | Offset | Variable |
|---:|---|---:|---|
| 0 | g_AmbientCube (3 × float4) | 560 | g_WeatherInfo |
| 128 | **g_SunColor** | 576 | g_FogWeatherParams |
| 144 | **g_SunDirection** | 592 | g_FogParams |
| 1024 | g_OmniLights | 960 | g_FogColor |
| 1152 | g_DirectLights | 976 | g_FogSunBackColor |
| 1216 | g_SpotLights | 1520/1536/1552 | SH irradiance R/G/B |

The CPU writes this buffer by **fixed offset** (no name strings exist outside the shader blobs), so
one hook on its upload changes sun, ambient, fog and light colours for the whole frame, with no shader
recompile.

## The renderer is a hybrid light pre-pass [V]

- 194 deferred light-accumulation pixel shaders (`g_DeferredOmni/Direct/SpotLight`, reading albedo,
  normals and depth).
- 362 forward-lit material shaders: sun + ambient cube + SH + a baked world lightmap.
- The final look is 5 pixel shaders with a pre-LUT and 1D colour-balance LUTs.

**Trap:** the forward `g_SunColor` (`$Globals+128`) only lights water and transparent objects. The sun
on land comes from the **deferred** directional light, `g_DeferredDirectLight.m_Color` at
`$Globals+2096` [live]. A sun slider that touches only +128 looks broken.

## Tonemap

Our ACES tonemap replaces the final composite (bound in play only at `0x1EBD978`, ~60 binds/s). Mode 0
reproduces the original exactly, checked against a software (WARP) render of the same pass; that is the
oracle for "the mod off looks like the game".

Grading lessons from real feedback: per-channel contrast and a hard black clip looked "deep-fried".
Keep grading on **luminance**, change one parameter at a time, in small steps. The values the owner
kept: ACES, exposure −0.1, contrast 1.05, blacks 0.01.

## Renderer switches

The renderer reads a byte map of debug switches from its settings object. We exposed them on
Ctrl+F-keys (map: `graphics/SWITCHES.md` in the main repository). Community Patches' Graphics module rewrites most of those bytes **every frame**, so set
them through its page when both are loaded.

## Fog and weather at runtime

See chapter 5: fog density (WorldFog `+0x60`), air colour (`+0xAC`/`+0xBC`), time of day
(`0x27485B8`), weather presets (`sub_6C3370`).
