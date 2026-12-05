---
name: vector-web-anim
description: Panduan animasi vektor & timeline menggunakan Synfig CLI, SVG.js, dan Theatre.js (integrasi Three.js/Remotion) di Termux Ubuntu headless.
---

# Vector & Timeline Animation (Synfig CLI, SVG.js, Theatre.js)
1. **SVG.js (`@svgdotjs/svg.js`)**: Gunakan untuk manipulasi dan animasi elemen SVG ringan di dalam komponen Remotion atau Hyperframe HTML.
2. **Theatre.js (`@theatre/core`)**: Gunakan untuk mengatur keyframe timeline kompleks pada objek 3D Three.js atau elemen DOM di Remotion.
3. **Synfig CLI (`synfig`)**: Gunakan untuk merender file animasi vektor `.sif` / `.sifz` secara headless ke urutan PNG atau MP4 (`synfig -t ffmpeg input.sifz -o output.mp4`) tanpa membuka GUI.
