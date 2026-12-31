---
name: frontend-motion-kit
description: Rules for using Hairline, React Bits, GSAP, and Lenis in React/Next.js UIs.
---
When building landing pages or interactive marketing sections, use these libraries purposefully:
- `greensock/GSAP`: Subtle, GPU-composited scroll reveals and timeline animations (`transform`, `opacity` only; respect `prefers-reduced-motion`).
- `darkroomengineering/lenis`: Smooth scrolling on landing pages only (disable on map/data workspaces like Leaflet so scrolling/zooming stays crisp).
- `DavidHDev/react-bits`: Selective animated/interactive React & Next.js components where they add clarity—don't stack flashy widgets everywhere.
- `lucasmarkes/hairline`: Interactive isometric line figures for technical/product illustrations that respond to the pointer.
