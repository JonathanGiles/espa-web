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

There are two designs. They share the same case body, water-resistant drip-lip lid, and two-point wall mounting, and differ only in how the lid and PCB are held in place:

| | [Screw design](#screw-design) | [Screwless design](#screwless-design) |
|---|---|---|
| **Status** | Recommended, proven | Experimental, not yet test-printed |
| **Lid** | Four M2 countersunk screws | Clips on: hooks at one end, snap latch at the other |
| **PCB** | One M2 pan head screw | Slides under two lips, held down by the lid (no flexing parts) |
| **Tools needed** | Screwdriver | None |
| **Screws optional?** | — | Yes: it keeps every screw hole, so you can still screw the lid and PCB down |

::: tip Which design should I print?
Choose the **screw design** for a proven build. The **screwless design** is easier to open and close and still accepts all the screws, so it can't leave you worse off. Once it has been test-printed, it is intended to become the single recommended design.
:::

Click any image to view it full-size. The lid is shown in orange and the case in white, but you can print them in any colours you like.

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

## Screw Design

The lid is held down by four screws into the case's corner posts, and the PCB is screwed to a standoff inside the case.

<div class="enclosure-gallery">
  <div class="thumb" onclick="openLightbox('/images/enclosure/screw-assembled.jpg', 'Assembled')">
    <img src="/images/enclosure/screw-assembled.jpg" alt="Screw design, assembled, with the lid fixed by four corner screws" loading="lazy" />
    <div class="caption">Assembled</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screw-exploded.jpg', 'Exploded view')">
    <img src="/images/enclosure/screw-exploded.jpg" alt="Exploded view of the screw design showing lid, screws, PCB and case" loading="lazy" />
    <div class="caption">Exploded view</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/pcb-in-case.jpg', 'PCB fitted in the case')">
    <img src="/images/enclosure/pcb-in-case.jpg" alt="eSpa Mini v2 PCB fitted inside the case, with the lid removed" loading="lazy" />
    <div class="caption">PCB fitted in the case</div>
  </div>
</div>

### Downloads

| File | Description |
|------|-------------|
| <a href="/downloads/espa-enclosure-long-bambu.3mf" download>espa-enclosure-long-bambu.3mf</a> | **Bambu Studio project.** Case and lid in print orientation, assigned to white and orange filaments. Select your printer and print profile before slicing. |
| <a href="/downloads/espa-case-long.stl" download>espa-case-long.stl</a> | **Case.** Four corner posts with pilot holes for the lid screws, and a standoff for the PCB screw. |
| <a href="/downloads/espa-lid-long.stl" download>espa-lid-long.stl</a> | **Lid.** Fixed with four M2 countersunk screws. Flip it before printing (see [Printing](#printing-recommendations)). |

### Assembly

Two types of screw are used, one for the lid and one for the PCB:

* **Lid:** **M2 countersunk screws, 10mm length.** These pass through the lid and cut their own thread into the ⌀1.6mm pilot holes in the case's four corner posts, holding the lid securely closed.
* **PCB mounting:** **M2 pan head screws, 5mm length.** These secure the PCB to the standoff inside the case.

::: warning PCB screw: use pan head, not countersunk
For the PCB, use a **pan head** screw and do **not** exceed **5mm** length. A pan head bottoms out flat on top of the PCB, so it can't pull in any deeper. A countersunk head keeps wedging in as you tighten, and a longer screw can drive straight through the thin floor and out the bottom of the case.
:::

## Screwless Design

::: warning Experimental — not yet test-printed
The screwless design has not yet been test-printed. Please share your results if you try it.
:::

The lid clips on and the PCB drops into place, so the only screws you need are for wall mounting. The PCB mount has no flexing parts, so it works the same whether you print in PLA or PETG at home or order a resin print. Every screw hole from the screw design is kept, so you can still screw the lid and PCB down if you prefer, using the same screws listed under [Screw Design](#screw-design).

<div class="enclosure-gallery">
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-assembled.jpg', 'Assembled')">
    <img src="/images/enclosure/screwless-assembled.jpg" alt="Screwless design, assembled, with the clip-on lid" loading="lazy" />
    <div class="caption">Assembled</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-exploded.jpg', 'Exploded view')">
    <img src="/images/enclosure/screwless-exploded.jpg" alt="Exploded view of the screwless design showing clip lid, PCB and case" loading="lazy" />
    <div class="caption">Exploded view</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-latch.jpg', 'Lid latch (cable end)')">
    <img src="/images/enclosure/screwless-latch.jpg" alt="Close-up of the clip-on lid snap latch at the cable end" loading="lazy" />
    <div class="caption">Lid latch (cable end)</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-pcb-mount.jpg', 'PCB in the case')">
    <img src="/images/enclosure/screwless-pcb-mount.jpg" alt="eSpa Mini PCB seated in the screwless case" loading="lazy" />
    <div class="caption">PCB in the case</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-pcb-seat.jpg', 'PCB lips and stop rib')">
    <img src="/images/enclosure/screwless-pcb-seat.jpg" alt="Inside the empty screwless case, showing the two end-wall lips and the stop rib that locate the PCB" loading="lazy" />
    <div class="caption">PCB lips and stop rib</div>
  </div>
  <div class="thumb" onclick="openLightbox('/images/enclosure/screwless-lid-pads.jpg', 'Lid underside')">
    <img src="/images/enclosure/screwless-lid-pads.jpg" alt="Underside of the clip-on lid, showing the latch, hooks and the two pads that sit above the RJ45 socket" loading="lazy" />
    <div class="caption">Lid underside</div>
  </div>
</div>

### Downloads

| File | Description |
|------|-------------|
| <a href="/downloads/espa-case-long-clip.stl" download>espa-case-long-clip.stl</a> | **Case.** Adds a rim notch and latch recess for the clip-on lid, two 45° lips that hold the antenna end of the PCB, and a stop rib at the RJ45 end. Also accepts the screw-design lid. |
| <a href="/downloads/espa-lid-long-clip.stl" download>espa-lid-long-clip.stl</a> | **Lid.** Hooks under the rim at the antenna end and snaps closed at the cable end. Two small pads sit just above the RJ45 socket to stop the PCB lifting. Flip it before printing (see [Printing](#printing-recommendations)). |

### Assembly

* **PCB:** tilt the board slightly and slide its antenna end (the end opposite the RJ45 socket) under the two small lips on the case end wall, then lower the RJ45 end onto its support in front of the stop rib. Nothing needs to snap or flex. The board is loose until the lid goes on; the lid's two pads then stop it lifting. To remove it, take off the lid, lift the RJ45 end and slide the board out from under the lips. The lips are sized for a standard 1.6mm board. For a completely rattle-free fit, you can also add the optional M2 PCB screw.
* **Lid:** tilt the lid, hook the antenna end (the end opposite the cable) under the case rim, then press the cable end down until the latch clicks into place. To remove it, pull the small lip at the bottom of the latch arm outward and lift that end.
* **Mounting orientation:** mount the enclosure with the cable end pointing down. The latch is then at the bottom, where its slots face downward, and the top seam stays covered by the unbroken drip lip.
* **Material:** the case and PCB mount are rigid, so they suit PLA, PETG or resin. The lid's latch and hooks do flex slightly each time you open it; if you order the lid in brittle resin, consider using the four optional lid screws instead of relying on the latch.

## Printing Recommendations

These apply to both designs.

* **Material:** PETG or ASA recommended for heat resistance, as the enclosure will be located near your spa pool equipment. PLA may warp over time in warm environments.
* **Layer height:** 0.2mm works well for a balance of speed and quality.
* **Infill:** 15–20% is sufficient for structural integrity.
* **Orientation:** Print the case open side up, and the lid flat top down on the build plate. The Bambu Studio 3MF files are already oriented this way. The STL lid files are saved in assembled orientation, so flip them before slicing.
* **Supports:** Not required in this orientation. The undersides of the case rim and the lid's drip lip are angled at 45° so they print cleanly without supports.

## Wall Mounting

The case has two external mounting tabs (one at each end), joined to the case wall along their full width, with ⌀3.7mm clearance holes for fixing the enclosure to a wall or backboard.

* **Wall screws:** **#6 (⌀3.5mm) × 16mm pan-head wood screws.** The ⌀3.7mm holes are clearance holes, so the screw passes through the tab and threads directly into the wall or timber behind it. A pan head sits flush against the top of the tab and clamps the case down securely.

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
