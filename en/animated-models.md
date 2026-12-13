---
title: Animated models
description: ''
published: true
date: '2026-12-13T09:21:12.095Z'
tags: []
editor: markdown
dateCreated: '2026-12-13T09:15:04.606Z'
---

SimCity 4 can show **animated models**. The game uses at least three forms of animation. This page describes each form, how to make a prop animated, and the known problems.

## Forms of animation

### ATC/AVP files

[ATC](/atc) and [AVP](/avp) files are mostly used for animated people. Maxis also used them for the default railroad crossing signals and traffic lights. They can be props or sprites.

These animations have no 3D information. They are flat 2D images, made of a series of frames.

- The frames are packed densely into one 256x256 [FSH](/fsh) file.
- If one 256x256 image is not sufficient, a multi-image FSH is possible.
- Each frame can be at most 256x256 pixels. Keep frames much smaller to keep the FSH file small.
- The frames do not always align with the 4x4 blocks of [DXT](/dxt) compression. This can cause artifacts.

To make this type of animation in [gmax](/gmax), use the SC4 [Bitmap Animation Builder (BAB)](/bitmap-animation-builder).

### Effect Directory

[Effect Directory](/effdir) animations are used in many contexts. Examples are smoke, steam, sparkle effects, disasters, fauna, the Maxis windmill blades, and any 3D model (other than automata) that moves freely across the map.

An effect is attached to an [S3D](/s3d) model through the `REGP` section of the S3D. [Xannepan](/people/xannepan) used this method for many of his mods.

### Animated S3D files

Most [S3D](/s3d) models are static, but the format also supports animation. [Reader](/reader) shows this with the "frame count" and "frame rate" settings.

Maxis used animated S3Ds for these, among others:

- the state fair animations
- some vehicle headlights
- graffiti spraying animations

[Jondor](/people/jondor) used animated S3Ds for his railroad crossing signals.

Animated S3Ds are useful to show movement as a series of frames, mostly when the materials stay the same in each frame. For example, the graffiti animations change the `X`, `Y`, `Z`, `U` and `V` coordinates. This enlarges the model from a point to a rectangle.

## Make a prop animated

Set the property `kSC4BuildingModelClassProperty` (`0xEA123CEF`) in the prop exemplar to one of these values:

| Value | Animation form |
|---|---|
| `0xAA123BF9` | ATC/AVP files |
| `0xEA123BE1` | Animated S3D files |

Do not use 0xAA123BF9 for an S3D. A test with an [RKT1](/resource-key-type) S3D gave these results:

- The model had the correct orientation only in the South view.
- All zoom levels used the zoom 5 model.

### RKT4 props with states

With [RKT4](/resource-key-type), the property is (tentatively) an array. The array tells for each state whether it is animated. The pairs are: state number, then class value.

For example, this array gives four states. States 0, 1 and 3 are animated. State 2 is not animated.

    0, 0xEA123BE1, 1, 0xEA123BE1, 2, 0x00000000, 3, 0xEA123BE1

Use this, for example, to stop an animation at night.

## Animation with one material for each frame

Maxis did not use this method, but it works: give each frame of an S3D its own material. [memo](/people/memo) used this method for a proof-of-concept animated fountain prop. The fountain has 6 frames. Each frame was rendered in HD and exported separately with [BAT4Blender](/bat4blender).

The limits of this method are not known yet. In some tests, the model did not show at all, and the cause is not known.

- FSH format `A1R5G5B5` did not work.
- FSH format  A8R8G8B8  works.

Do not use too many resources. Each frame adds its own textures.

## Known problems

### Shadows

Other buildings do not cast their shadow onto an animated prop. The shadow masks out the animation instead. A static prop does show the shadow correctly.

Possible workaround: put a second, static flat prop under the animated prop.

If the prop is raised a little, the model shows on top of the shadow. This is the same as for all other BATs.

An animated S3D also does not cast a shadow itself. Possible workaround: add a second, invisible static prop that casts the shadow.

### Blurry textures

Models with much detail can look blurry, mostly in the far zoom levels. Other modders saw the same problem. The fountain test used the Blackman-Harris pixel filter. Other render settings and pixel filters were not tested yet.

The aim is that zoom 5 SD looks at least as good as zoom 5 HD in the game. In the test, this was not the case. DXT compression can be part of the cause.

## Source

This page is based [on a post](https://community.simtropolis.com/forums/topic/763334-bat4blender/?page=3&tab=comments#comment-1807316) by memo on Simtropolis.

