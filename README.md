# 🥖 Bridge Rush — Paris

A polished, single-file **marketing mini-game mockup** in the style of the viral "bridge runner" hyper-casual games — built for a TimeLeft-style *dinners-with-strangers* brand.

**The hook:** drag to steer your little squad of Parisians across a Seine bridge at dusk. They auto-throw baguettes at gloomy "lonely" figures; every one you defeat fills the **Connexions** bar. Run through **multiplier gates** (`×3`, `+12`, avoid the red ones), grab **weapon power-ups** (Espresso ⚡, Vin 🍷, Canon 🥖), survive two **boss waves** — and when the bar hits 100% you win a **15% OFF coupon**. No hard fail: the run is always winnable, so the reward is always reachable.

## ▶️ How to run
Just **double-click `index.html`** (or open it in any modern browser). No build step, no install. It needs an internet connection the first time to load Three.js from a CDN.

- Desktop: drag with the mouse.
- Mobile/tablet: drag with your finger.

## 🎨 Rebranding it (all in one place)
Open `index.html` and edit the `CONFIG` block near the top of the `<script>`:

```js
const CONFIG = {
  brand:        "Tablée Paris",   // your brand name (shown on start + coupon)
  discount:     "-15",            // the big number on the coupon
  couponDesc:   "sur votre premier dîner Tablée",
  couponCode:   "PARIS15",        // the promo code players claim
  targetConnections: 90,          // higher = longer game
  maxSquad:     60,
  startSquad:   3,
};
```

That's everything you need for a client demo. Difficulty (enemy speed, spawn rate, gate values, weapon stats) lives just below in clearly-labelled sections.

## 🧩 Tech
- **Three.js (r128)** — real 3D Pont Alexandre III–style bridge: ornate stone balustrade with gilded cap, green-and-gold candelabra lampposts, gilded winged pylons, tricolore flags. Flanked by Haussmann buildings (zinc mansard roofs, iron balconies, chimney pots), plane trees, colonnes Morris and Wallace fountains, with a bateau-mouche on the Seine and a monument skyline (Eiffel Tower, Arc de Triomphe, Sacré-Cœur, Notre-Dame) at dusk.
- Pure HTML/CSS/JS, **zero dependencies to install**, ~one file.
- Tiny built-in WebAudio sound effects (mute button top-right).

> "Tablée Paris", `PARIS15`, and the visuals are placeholders for a mockup — swap them for the real brand before shipping.
