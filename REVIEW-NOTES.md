# Proofreading notes — things I flagged but did not change

Language-only pass: spelling, grammar, punctuation and phrasing. Technical steps, links and images unchanged except where noted.

- **AI-Navmesh**: stray `</p>` at the end of step 10.
- **Artificial-Intelligence**: the image tag `<img src="images/mcpunity.jpg"/ width="450">` has the `/` in the wrong place.
- **Basic-Unity**: step 3, "If you make those cubes 1 x 2 m, they can also be used" seems unfinished (used as what? a human-scale reference?). Also, WASD fly-through in Unity works while holding the *right* mouse button, not the left.
- **CC4_Timeline**: "MC Great and Talk" is probably "MC Greet and Talk".
- **Character-Controller-4**: the page name says "Character Controller" but CC4 is Character Creator 4 (I corrected the heading inside the page; renaming the page would break links, so I left it).
- **Doors**: in Option B §1 the steps go 1, 2, 4, 5 — step 3 is missing, and the troubleshooting table points to "Use a `Hinge` object (step 1.3)", so the missing step is probably the one about creating a Hinge object when the pivot is not on the hinge.
- **Home**: "an elective course that runs every second semester, from September to December" — September–December is the first semester in Taiwan, and "every second semester" can also read as "every other semester". Worth checking which you mean.
- **Install-Unity pages**: "add a free license (valid for one week only)" — the free Personal licence doesn't expire after a week; you may mean something else (e.g. a trial or the time before it must be renewed in the Hub).
- **MV-Filter** (Genesis Pro): "three are particularly useful… First, in the Stamp Creator…" — only the first of the three tools is described.
- **Meta-Link**: "linked in the video's description" — there is no video on the page.
- **Mixamo2**: in the short code summary of step 7, I changed `animator` to `_animator` and `position.×` to `position.x` so it matches the full script below it.
- **Optimisation**: the page is a stub — the "Main optimisation" and "Meta optimisation" headings have nothing under them.
- **Nature**: "renormalising their vortex" — I changed "vortex" to "vertex normals" (also in the heading), which is what Foliage Renormalizer does.
- **PCVR**: same misplaced `/` in every image tag (`<img src="…"/ width="450">`).
- **Pivot**: step 2 creates an empty object via "GameObject > 3D Object"; an empty is GameObject > Create Empty.
- **PolyDoor**: "You need to name your XR Origin 'Player'" — earlier on the page (and on the Doors page) it's the *tag* that must be Player.
- **Realword-Terrain**: the page name has a typo ("Realword" for "Real-World"); renaming would change its link, so I left it.
- **Recipe 5** (both copies): the Raycast Mask said ‘ray vr’ but the layer created in step 1 is ‘ray xr’ — I changed it to match.
- **Recipe 6** (both copies): the `using` lines in the script were broken (`using.System. Collections;`), which won't compile — I corrected them. Also, step 8 names the parameter ‘Jump’ but the script calls `SetBool("jump", …)`; Animator parameters are case-sensitive, so one of them needs to change.
- **Terrain**: step numbers had two 4s; I renumbered from the second one on (now 1–20).
- **Terrain-Adv**: the summary table lists Detail Resolution and Detail Resolution Per Patch twice, with different values (512 vs 1024 for Detail Resolution).
- **Unreal-to-Unity**: one image has `width=1000%` (probably meant 100%).
- **VR-Builder**: I changed "State and Date" to "State and Data" (the VR Builder category name). The user-manual link at the end shows one address but points to another.
- **VR-Climbable**: "organised in 5 parts" but only four are listed.
- **Water**: the Fish School Bundle link goes to your own Asset Store account page (`/account/assets`), not the product. "Orb fluid" was the Obi Fluid asset; I corrected the name. Two sections were numbered 7; the last is now 8.
