---
area: renderer
type: fixed
audience: players
title: Dynamic lights no longer stripe the ground
---
Local dynamic lighting could draw horizontal stripe bands across sloped ground, most visible around the character on the stock 3.3.5 client. The surface normal is now reconstructed over a wider depth baseline and the low-resolution light buffer is upsampled with a softer depth falloff, so the bands smooth out instead of following depth steps row by row.
