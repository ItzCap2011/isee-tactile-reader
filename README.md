# iSee - Tactile Reader

[Open the interactive simulation](https://itzcap2011.github.io/isee-tactile-reader/)

An interactive concept for camera glasses paired directly with a portable, standalone Braille reader.

## Animated book demonstration

[Watch A day at the town library](https://itzcap2011.github.io/isee-tactile-reader/book-demo.html).

A 36-second, code-rendered animation shows a fictional blind character using the iSee concept with an open printed book. The block-style town library, avatar, book, camera visualization, fingertip movement and animated pins were created in Three.js. It includes spoken narration, English captions, chapter controls and a downloadable H.264 MP4. It was rendered with local tools, without a paid video-generation service.

The clip illustrates proposed use. It is not footage of a working physical prototype or a real user trial; camera input is preset and pin travel is magnified. The book contains an original sample story used in the simulator.

## Latest design

- One row of 28 six-dot cells: 168 animated pins.
- Clear-lens and sunglasses kits, both with a proposed selling price of S$2,499.
- Rear USB-C charging and a left-side ON/OFF slider. Use the Rear / power view to inspect and click the switch.
- Internal processor, RAM, storage, direct wireless radio, battery, charging circuitry, speaker and piezo driver, visible in the exploded view.
- Processor candidate: Radxa ZERO 3W with RK3566, 2 GB RAM and 16 GB eMMC.
- Planned offline recognition, reading-order correction, Braille translation and speech in the board, without a phone or external network.
- Audio Back, Play / Pause and Forward keys on top; Braille Previous and Next keys on the front edge.
- Book, newspaper, article, sign and note examples.
- Guided a–z Braille lessons with letter selection and spoken dot instructions.
- Magnified piezo cutaway and refreshed downloadable GLB models for both kits.

## Try it

Choose a sample and run a simulated scan. Use Previous and Next to move through the Braille sections, or Play to hear them. Select Learn Braille for letter practice. Turning off the reader stops scan and speech and clears its pins; turning it on restores the loaded section.

Drag the 3D model to rotate, scroll to zoom, or focus the canvas and use arrow keys, plus/minus and Home. Switch between the assembled, rear, exploded and cutaway views. On a touch screen, drag to rotate and pinch to zoom.

## Mobile layout

On phones, use **3D model** to explore the reader and **Scan & read** to try it. The reading view has quick Book, News and Lessons choices, a single horizontally scrollable 28-cell Braille row, and fixed Previous, Play/Pause and Next controls at the bottom. These controls remain available while scrolling.

The layout includes large touch targets, larger select text, safe-area padding and a compact phone header. It adapts to phone rotation and returns to the full combined layout on desktop. Pinching the 3D model zooms it without activating the physical buttons. Touch screens use a lower render resolution to reduce graphics load.

## Scope and targets

This website uses preset text boxes to demonstrate capture and reading order. It does not implement live camera OCR, physical wireless communication or measured actuator performance. Its simple English sample translator uses uncontracted six-dot Braille. Browser speech uses available system voices and is a demonstration of the proposed hardware speech feature.

The landed production target is S$1,250 per kit (S$90 glasses + S$1,160 reader). It is not a confirmed supplier quotation. Manufacturing quality, processor performance, tactile usability, charging, wireless operation and battery life still require physical validation.

The reader battery target is 3.7 V / 5,000 mAh (18.5 Wh). Assuming 85% usable energy and 3–5 W average draw gives about 3.1–5.2 hours of estimated reader runtime. Glasses battery life is separate.

## Files

`index.html` bundles the simulator code, styles, icons and fonts. No build step is required to host it. The two `.glb` files contain the updated models and animation clips. Keep them beside `index.html` so model downloads work. Retain `third-party-licenses.txt` when redistributing the site.

The product features and costs above are proposed design specifications. The website is a concept demonstration, rather than proof of completed hardware.
