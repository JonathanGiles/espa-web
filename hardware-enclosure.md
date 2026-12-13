---
title: eSpa 3D Printable Enclosure - Protect Your Spa Controller
description: Download free 3D printable enclosure files for the eSpa Mini v2 spa pool controller. STL files available for easy printing.
head:
  - - meta
    - property: og:title
      content: eSpa 3D Printable Enclosure - Protect Your Spa Controller
  - - meta
    - property: og:description
      content: Download free 3D printable enclosure files for the eSpa Mini v2 spa pool controller. STL files available for easy printing.
---

# 3D Printable Enclosure

A custom 3D printable enclosure is available for the eSpa Mini, designed to protect your PCB and provide a clean, finished look when installed in your spa pool cabinet.

There are two designs, sharing the same case body, water-resistant drip-lip lid, and two-point wall mounting:

* **Screw design (recommended)** — the lid is fixed with four small screws, and the PCB is held by a single screw. Proven and secure.
* **Screwless design (experimental)** — the lid clips on and the PCB snaps into place, so no screws are needed apart from the wall mounting.

## Renders

Click any thumbnail to view the full-size image. The lid is shown in orange and the case in white, but you can print them in any colour you like.

<style>
.enclosure-gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin: 1rem 0;
}
@media (max-width: 640px) {
  .enclosure-gallery { grid-template-columns: repeat(2, 1fr); }
}
.enclosure-gallery .thumb {
  display: block;
  overflow: hidden;
  border-radius: 6px;
  border: 1px solid var(--vp-c-divider);
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}
.enclosure-gallery .thumb:hover {
  transform: scale(1.03);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
.enclosure-gallery img {
  width: 100%;
  height: 160px;
  object-fit: cover;
  display: block;
}
.enclosure-gallery .caption {
  padding: 6px 8px;
  font-size: 0.8rem;
  color: var(--vp-c-text-2);
  text-align: center;
}

/* Lightbox overlay */
.lightbox-overlay {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(0, 0, 0, 0.85);
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.lightbox-overlay.active {
  display: flex;
}
.lightbox-overlay img {
  max-width: 90vw;
  max-height: 90vh;
  border-radius: 8px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
}
.lightbox-overlay .lightbox-caption {
  position: absolute;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  color: #fff;
  font-size: 0.9rem;
  background: rgba(0, 0, 0, 0.6);
  padding: 6px 16px;
  border-radius: 4px;
}
.lightbox-overlay .lightbox-close {
  position: absolute;
  top: 20px;
  right: 24px;
  color: #fff;
  font-size: 2rem;
  font-weight: bold;
  cursor: pointer;
  line-height: 1;
}
</style>

<div class="enclosure-gallery">
  <div class="thumb" onclick="openLightbox('/images/enclosure/screw-assembled.jpg', 'Screw design — assembled')">
    <img src="/images/enclosure/screw-assembled.jpg" alt="Screw design, assembled, with the lid fixed by four corner screws" loading="lazy" />
    <div class="caption">Screw design — assembled</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screw-exploded.jpg', 'Screw design — exploded')">
    <img src="/images/enclosure/screw-exploded.jpg" alt="Exploded view of the screw design showing lid, screws, PCB and case" loading="lazy" />
    <div class="caption">Screw design — exploded</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/pcb-in-case.jpg', 'PCB fitted in the case')">
    <img src="/images/enclosure/pcb-in-case.jpg" alt="eSpa Mini v2 PCB fitted inside the case, with the lid removed" loading="lazy" />
    <div class="caption">PCB fitted in the case</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-assembled.jpg', 'Screwless design — assembled')">
    <img src="/images/enclosure/screwless-assembled.jpg" alt="Screwless design, assembled, with the clip-on lid" loading="lazy" />
    <div class="caption">Screwless design — assembled</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-exploded.jpg', 'Screwless design — exploded')">
    <img src="/images/enclosure/screwless-exploded.jpg" alt="Exploded view of the screwless design showing clip lid, PCB and case" loading="lazy" />
    <div class="caption">Screwless design — exploded</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-latch.jpg', 'Screwless lid latch (cable end)')">
    <img src="/images/enclosure/screwless-latch.jpg" alt="Close-up of the clip-on lid snap latch at the cable end" loading="lazy" />
    <div class="caption">Screwless lid latch (cable end)</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-pcb-clips.jpg', 'Screwless PCB lips and snap clips')">
    <img src="/images/enclosure/screwless-pcb-clips.jpg" alt="Inside the screwless case, showing the end-wall lips and snap clips that hold the PCB" loading="lazy" />
    <div class="caption">Screwless PCB lips and snap clips</div>
  </div>
</div>

<div class="lightbox-overlay" id="lightbox" onclick="closeLightbox()">
  <span class="lightbox-close">&times;</span>
  <img id="lightbox-img" src="" alt="" />
  <div class="lightbox-caption" id="lightbox-caption"></div>
</div>

<script setup>
if (typeof window !== 'undefined') {
  window.openLightbox = function(src, caption) {
    const overlay = document.getElementById('lightbox');
    document.getElementById('lightbox-img').src = src;
    document.getElementById('lightbox-caption').textContent = caption;
    overlay.classList.add('active');
  }
  window.closeLightbox = function() {
    document.getElementById('lightbox').classList.remove('active');
  }
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape') window.closeLightbox();
  });
}
</script>

## Downloads

Each design needs its **case and its matching lid**. Most people should choose the **screw design**. The Bambu Studio 3MF files contain both parts in print orientation, with the case assigned white and the lid orange. They do not include printer or print-process settings; select your printer and profile in Bambu Studio before slicing. You can change the colours or filament assignments there.

| File | Description |
|------|-------------|
| <a href="/downloads/espa-enclosure-long-bambu.3mf" download>espa-enclosure-long-bambu.3mf</a> | **Bambu Studio project — screw design (recommended).** Case and lid as separate parts, assigned to white and orange filaments. |
| <a href="/downloads/espa-enclosure-long-clip-bambu.3mf" download>espa-enclosure-long-clip-bambu.3mf</a> | **Bambu Studio project — screwless design (experimental).** Case and lid as separate parts, assigned to white and orange filaments. |
| <a href="/downloads/espa-case-long.stl" download>espa-case-long.stl</a> | **Case — screw design (recommended).** Four corner posts with pilot holes for the lid screws, and a standoff for the PCB screw. |
| <a href="/downloads/espa-lid-long.stl" download>espa-lid-long.stl</a> | **Lid — screw design (recommended).** Fixed with four M2 countersunk screws. |
| <a href="/downloads/espa-case-long-clip.stl" download>espa-case-long-clip.stl</a> | **Case — screwless design (experimental).** Same body as the screw case, plus a rim notch and latch recess for the clip-on lid, and lips and snap clips that hold the PCB without a screw. The screw lid also fits it. |
| <a href="/downloads/espa-lid-long-clip.stl" download>espa-lid-long-clip.stl</a> | **Lid — screwless design (experimental).** Clip-on lid: hooks under the rim at the antenna end and a snap latch at the cable end. |

::: tip Which design should I print?
Choose the **screw design** unless you specifically want a tool-free enclosure. The **screwless design** is easier to open and close, but it has not yet been test-printed, so treat it as experimental. If you're unsure, print the screwless case: it also accepts the screw lid and the PCB screw, so you can fall back to screws if the clips don't suit you.
:::

## Printing Recommendations

* **Material:** PETG or ASA recommended for heat resistance, as the enclosure will be located near your spa pool equipment. PLA may warp over time in warm environments.
* **Layer height:** 0.2mm works well for a balance of speed and quality.
* **Infill:** 15–20% is sufficient for structural integrity.
* **Orientation:** Print the case open side up, and flip the lid so its flat top sits on the build plate. The STL lid files are saved in assembled orientation, so they will load the wrong way up until you flip them. The Bambu Studio 3MF files have both parts in print orientation already.
* **Supports:** Not required in this orientation. The undersides of the case rim and the lid's drip lip are angled at 45° so they print cleanly without supports.

## Assembly

### Screw design

Two types of screw are used, one for the lid and one for the PCB:

* **Lid:** **M2 countersunk screws, 10mm length.** These pass through the lid and cut their own thread into the ⌀1.6mm pilot holes in the case's four corner posts, holding the lid securely closed.
* **PCB mounting:** **M2 pan head screws, 5mm length.** These secure the PCB to the standoff inside the case.

::: warning PCB screw: use pan head, not countersunk
For the PCB, use a **pan head** screw and do **not** exceed **5mm** length. A pan head bottoms out flat on top of the PCB, so it can't pull in any deeper. A countersunk head keeps wedging in as you tighten, and a longer screw can drive straight through the thin floor and out the bottom of the case.
:::

### Screwless design (experimental)

The screwless design needs no screws for the lid or the PCB.

* **Lid:** two hooks and a snap latch replace the four lid screws. To fit it, tilt the lid, hook the antenna end (the end opposite the cable) under the case rim, then press the cable end down until the latch clicks into place. To remove it, pull the small lip at the bottom of the latch arm outward and lift that end. The latch arm flexes only slightly, so PETG, PLA and resin all work. Mount the enclosure with the cable end pointing down: the latch is then at the bottom, where its slots face downward, and the top seam stays covered by the unbroken drip lip.
* **PCB:** tilt the board slightly and slide its antenna end (the end opposite the RJ45 socket) under the two small lips on the case end wall. Then press the RJ45 end down until the two small clips snap over the board edge. To remove it, push both clips back toward the RJ45 end and lift. The clips are designed for a standard 1.6mm board. They are thin, so print this case in PETG or PLA rather than brittle resin. The PCB standoff is kept, so you can still add the M2 pan head screw if you want.

::: warning Not yet test-printed
The screwless design has not yet been test-printed. Please share your results if you try it.
:::

## Wall Mounting

The case has two external mounting tabs (one at each end), joined to the case wall along their full width, with ⌀3.7mm clearance holes for fixing the enclosure to a wall or backboard.

* **Wall screws:** **#6 (⌀3.5mm) × 16mm pan-head wood screws.** The ⌀3.7mm holes are clearance holes, so the screw passes through the tab and threads directly into the wall or timber behind it. A pan head sits flush against the top of the tab and clamps the case down securely.
