---
area: renderer
type: fixed
audience: players
title: Fixed a crash when returning to the game after minimizing
---
Minimizing or Alt-Tabbing could leave the previous frame's captured depth and backbuffer in place, and the first restored frame then crashed inside d3d9.dll. The captured frame is now always finished and stale captures are dropped.
