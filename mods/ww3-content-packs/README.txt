=============================================================
McWW3 - CONTENT PACKS  (READ THIS BEFORE UPDATING THE MOD)
=============================================================


#############################################
###  UPDATING McWW3 - DO THIS EVERY TIME  ###
#############################################

When you install a new version of McWW3:

  1. DELETE the entire "core" folder inside this ww3-content-packs folder.

  2. Put the NEW "core" folder in its place.

That's it.

DO NOT do this:
  X  Drag the new "core" folder onto the old one and click "Merge" / "Replace".
  X  Copy the new files "over the top" of the old ones.

#############################################


-----------------------
WHAT IS A CONTENT PACK?
-----------------------

A content pack is a folder of JSON files that tells McWW3 what to add to the
game: vehicles, weapons, engines, radars, sounds, effects, physics profiles,
and so on. No coding or recompiling is required, the mod reads these files on
startup (and on /ww3-reload).

The mod itself ships with almost no content built in. Everything you see in
game - every aircraft, vehicle, missile, etc - is defined in a content pack.


------------
HOW IT WORKS
------------

This directory (ww3-content-packs) holds your content packs.

  ww3-content-packs/
  |
  +-- core/          <-- one content pack (the official McWW3 content)
  +-- my_cool_pack/  <-- another content pack (yours)
  +-- ...

* Each folder inside ww3-content-packs is its own content pack.
* All packs are loaded and merged together at runtime.
* "core" is the official pack and belongs to the mod (see the update
  instructions at the top of this file).


----------------------------
MAKING YOUR OWN CONTENT PACK
----------------------------

Full guide here: https://mcww3.com/wiki/content-packs/make-a-content-pack
