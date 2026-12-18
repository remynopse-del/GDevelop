# Starlink integration notes: GDevelop

## Role

GDevelop is the visual/event-based authoring alternative for projects where fast 2D prototyping, reusable behaviors and scene editing matter more than direct Lua/Java source control.

## Architecture boundary

Upstream README describes separate Core game structures, GDJS runtime, GDevelop.js bindings, React/Electron editor and Extensions. Treat these as distinct subsystems. Starlink should not vendor the full editor into an Android app without a measured size, licensing, runtime and touch-UX assessment.

## Android evaluation plan

1. Confirm the current official Android export path and any account/service requirements.
2. Test the editor in a mobile browser on a real Android device; desktop browser success is not evidence of touch usability.
3. Create a minimal 2D project with touch input, collision, scene transition and local save.
4. Export an APK using the currently supported upstream path.
5. Verify offline runtime behavior, package permissions, ABIs, signing and installation.
6. Record any cloud-only dependencies and free-tier limits before recommending GDevelop as a fully free workflow.

## Interoperability

Use GDevelop as an independent backend. Do not convert its event JSON into Star2D scene files without a versioned importer and fixtures. Share only portable assets (PNG, audio, fonts) where licensing permits.

## Current limitation

This branch adds integration documentation only. No editor port, export or device test is claimed.
