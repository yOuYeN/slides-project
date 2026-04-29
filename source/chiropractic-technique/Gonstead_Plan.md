---
marp: true
size: 16:9
theme: default
paginate: true
style: |
  section {
    background-color: #F4EFE8;
    color: #3D3830;
    font-family: -apple-system, 'Helvetica Neue', 'Arial', 'PingFang TC', 'Microsoft JhengHei', sans-serif;
    padding: 0;
    font-size: 18px;
  }

  /* ── Morandi palette variables ── */
  /* Misty Blue  #8BA0B4  →  text: white */
  /* Sage Green  #8AAA8A  →  text: white */
  /* Muted Tan   #C4A882  →  text: #3D3830 */
  /* Dusty Rose  #C4A4A8  →  text: white */
  /* Lavender    #A098B8  →  text: white */
  /* Background  #F4EFE8 */
  /* Box light   #E8E2D8 */
  /* Box mid     #C8C0B4  →  text: #3D3830 */
  /* Text dark   #3D3830 */

  h1 {
    font-size: 2em;
    font-weight: 700;
    color: #FFFFFF;
    margin: 0;
    line-height: 1.2;
  }
  h2 {
    font-size: 1.4em;
    font-weight: 600;
    color: #3D3830;
    margin: 0 0 0.4em 0;
  }
  h3 {
    font-size: 1.1em;
    font-weight: 600;
    color: #8BA0B4;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin: 0 0 0.3em 0;
  }
  p { margin: 0.3em 0; line-height: 1.5; }
  ul { margin: 0.2em 0; padding-left: 1.2em; }
  li { margin: 0.25em 0; line-height: 1.45; }
  strong { color: #8BA0B4; }
  em { color: #8AAA8A; font-style: normal; font-weight: 600; }

  /* Header bar — applied via class */
  section.title {
    background-color: #8BA0B4;
    justify-content: center;
    align-items: flex-start;
    padding: 60px 80px;
  }
  section.title h1 { font-size: 2.6em; color: #FFFFFF; }
  section.title .subtitle { color: #E8E2D8; font-size: 1em; margin-top: 0.5em; }
  section.title .tag {
    display: inline-block;
    background: #C4A882;
    color: #3D3830;
    padding: 4px 14px;
    border-radius: 20px;
    font-size: 0.85em;
    font-weight: 600;
    margin-bottom: 1em;
  }

  .hbar {
    background: #8BA0B4;
    color: #FFFFFF;
    padding: 16px 40px;
    font-size: 1.5em;
    font-weight: 700;
    margin: 0 0 20px 0;
  }

  /* colored box system */
  .box-blue  { background:#8BA0B4; color:#fff;    padding:14px 18px; border-radius:6px; }
  .box-sage  { background:#8AAA8A; color:#fff;    padding:14px 18px; border-radius:6px; }
  .box-tan   { background:#C4A882; color:#3D3830; padding:14px 18px; border-radius:6px; }
  .box-rose  { background:#C4A4A8; color:#fff;    padding:14px 18px; border-radius:6px; }
  .box-lav   { background:#A098B8; color:#fff;    padding:14px 18px; border-radius:6px; }
  .box-light { background:#E8E2D8; color:#3D3830; padding:14px 18px; border-radius:6px; }
  .box-mid   { background:#C8C0B4; color:#3D3830; padding:14px 18px; border-radius:6px; }

  .label {
    font-size: 0.75em;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    margin-bottom: 4px;
  }

  .fig-caption {
    font-size: 0.72em;
    color: #8BA0B4;
    font-style: italic;
    text-align: center;
    margin-top: 4px;
  }

  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; }
  .grid4 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }

  .content-area { padding: 0 40px 30px 40px; }

  .pill {
    display: inline-block;
    background: #C4A882;
    color: #3D3830;
    padding: 2px 10px;
    border-radius: 12px;
    font-size: 0.78em;
    font-weight: 600;
  }

---

<!-- _class: title -->

<div class="tag">Chapter 2</div>

# Joint Anatomy and<br>Basic Biomechanics

<div class="subtitle">Chiropractic Technique: Principles and Procedures</div>
<div class="subtitle" style="margin-top:2em; color:#C4A882; font-weight:600;">1-hour lecture · Chiropractic Technique Workshop</div>

---

<div class="hbar">Chapter Overview</div>
<div class="content-area">
<div class="grid2">
<div>

### Part 1 — Mechanics Basics
<div class="box-light">

- Fundamental Concepts & Terms
  - Mechanics / Biomechanics
  - Kinematics vs Kinetics
- **Lever Systems** — 1st / 2nd / 3rd class
- **Body Planes** of Reference
- **Axes of Movement**
- **6 Degrees of Freedom**

</div>
</div>
<div>

### Part 2 — Joints & Forces
<div class="box-light">

- Synovial Joint Anatomy
  - Articular Cartilage & Fibrocartilage
  - Ligamentous Elements
  - Synovial Fluid & Neurology
- **Mechanical Forces** on Tissue
  - Tension / Compression / Shear / Torque
- **Connective Tissue** Properties
- **Models of Spine Function**

</div>
</div>
</div>
</div>

---

<div class="hbar">What Is Biomechanics?</div>
<div class="content-area">
<div style="display:grid; grid-template-columns:200px 1fr; gap:10px; align-items:center;">

<div class="box-blue" style="text-align:center; padding:20px 10px;">
<div class="label" style="color:#E8E2D8;">Mechanics</div>
</div>
<div class="box-light">Study of forces and their effects on objects</div>

<div class="box-sage" style="text-align:center; padding:20px 10px;">
<div class="label" style="color:#E8E2D8;">Biomechanics</div>
</div>
<div class="box-light">Application of mechanical laws to living structures — skeleton, muscles, joints</div>

<div class="box-lav" style="text-align:center; padding:20px 10px;">
<div class="label" style="color:#E8E2D8;">Kinematics</div>
</div>
<div class="box-light">Geometry of motion: displacement, velocity, acceleration <em>(forces not considered)</em></div>

<div class="box-tan" style="text-align:center; padding:20px 10px;">
<div class="label">Kinetics</div>
</div>
<div class="box-light">Relationship between force systems and changes in body motion</div>

</div>

<div class="box-blue" style="margin-top:16px; font-size:0.88em;">
💡 <strong>Clinical Relevance:</strong> Forces have vector characteristics — both <em>direction</em> and <em>magnitude</em> affect the acceleration of the adjusted segment.
</div>
</div>

---

<div class="hbar">Lever Systems</div>
<div class="content-area">
<div class="grid2">
<div>

<div class="box-blue" style="margin-bottom:10px;">
<div class="label" style="color:#E8E2D8;">1st Class — Axis between force & resistance</div>
</div>
<div class="box-light" style="margin-bottom:14px;">

- e.g. Forearm extension via triceps at elbow
- Longer lever arm → **less force required**
- Axis always between force and resistance

</div>

<div class="box-sage" style="margin-bottom:10px;">
<div class="label" style="color:#E8E2D8;">2nd Class — Resistance between axis & force</div>
</div>
<div class="box-light" style="margin-bottom:14px;">

- e.g. Opening mouth against resistance
- Virtually **absent** in the body

</div>

<div class="box-rose" style="margin-bottom:10px;">
<div class="label" style="color:#E8E2D8;">3rd Class — Force between axis & resistance ★ Most common</div>
</div>
<div class="box-light">

- e.g. Elbow flexion via biceps
- Muscle inserts near joint → ↑ speed, ↓ force

</div>
</div>
<div style="text-align:center;">

<!-- INSERT: Fig. 2-1 — Lever system showing A/F/R components and 3 classes -->
<div class="box-mid" style="height:280px; display:flex; align-items:center; justify-content:center;">
[Fig. 2-1 — Lever Classes]
</div>
<div class="fig-caption">Fig. 2-1 · Lever system: Axis (A), Force (F), Resistance (R) — classes B, C, D</div>

</div>
</div>
</div>

---

<div class="hbar">Body Planes of Reference</div>
<div class="content-area">
<div class="grid2">
<div>
<div class="grid3" style="grid-template-columns:1fr; gap:10px;">

<div>
<div class="box-blue" style="padding:10px 14px;">
<div class="label" style="color:#E8E2D8;">Sagittal Plane</div>
</div>
<div class="box-light" style="border-radius:0 0 6px 6px; padding:10px 14px;">
Vertical, anterior–posterior<br>
Midsagittal = divides body L / R<br>
<em>Axis: X → Flexion / Extension</em>
</div>
</div>

<div>
<div class="box-sage" style="padding:10px 14px;">
<div class="label" style="color:#E8E2D8;">Coronal Plane (Frontal)</div>
</div>
<div class="box-light" style="border-radius:0 0 6px 6px; padding:10px 14px;">
Vertical, side-to-side<br>
Divides anterior / posterior<br>
<em>Axis: Z → Abduction / Lateral flexion</em>
</div>
</div>

<div>
<div class="box-tan" style="padding:10px 14px;">
<div class="label">Transverse Plane</div>
</div>
<div class="box-light" style="border-radius:0 0 6px 6px; padding:10px 14px;">
Horizontal<br>
Divides upper / lower<br>
<em>Axis: Y → Medial / Lateral rotation</em>
</div>
</div>

</div>
</div>
<div style="text-align:center; padding-top:10px;">

<!-- INSERT: Fig. 2-2 — Midsagittal, Coronal, Transverse planes (A/B/C) -->
<div class="box-mid" style="height:300px; display:flex; align-items:center; justify-content:center;">
[Fig. 2-2 — Body Planes A/B/C]
</div>
<div class="fig-caption">Fig. 2-2 · A Midsagittal, B Coronal, C Transverse plane</div>

</div>
</div>
</div>

---

<div class="hbar">Axes of Movement & 6 Degrees of Freedom</div>
<div class="content-area">
<div class="grid2">
<div>

<div class="box-light" style="margin-bottom:12px;">

| Axis | Plane | Motion |
|------|-------|--------|
| **X** | Sagittal | Flexion / Extension |
| **Y** | Transverse | Axial Rotation |
| **Z** | Coronal | Lateral Flexion |

</div>

<div class="box-sage" style="margin-bottom:10px;">
<strong>6 Degrees of Freedom</strong>
</div>
<div class="box-light" style="margin-bottom:12px;">

Each axis allows **Rotation + Translation**<br>
3 axes × 2 motions = **6 DOF**

</div>

<div class="box-blue">
<em>Curvilinear motion</em> = rotation + translation combined<br>
→ Most common motion in spinal joints<br>
→ Adjustments target specific DOF combinations
</div>

</div>
<div style="text-align:center;">

<!-- INSERT: Fig. 2-3 — 3D coordinate system X/Y/Z with rotation & translation -->
<div class="box-mid" style="height:280px; display:flex; align-items:center; justify-content:center;">
[Fig. 2-3 — 3D Coordinate System]
</div>
<div class="fig-caption">Fig. 2-3 · Three-dimensional coordinate system, 6 DOF</div>

</div>
</div>
</div>

---

<div class="hbar">Synovial Joint — Components</div>
<div class="content-area">
<div class="grid2">
<div>

<div class="grid3" style="grid-template-columns:1fr; gap:10px;">

<div class="box-blue" style="padding:10px 16px;">
<div class="label" style="color:#E8E2D8; margin-bottom:4px;">Bony Elements</div>
Subchondral bone: load distribution<br>
Trabecular bone: energy absorption
</div>

<div class="box-sage" style="padding:10px 16px;">
<div class="label" style="color:#E8E2D8; margin-bottom:4px;">Articular Cartilage</div>
Hyaline cartilage — low friction, load distribution<br>
<em>Avascular</em> → nutrition via synovial fluid diffusion
</div>

<div class="box-lav" style="padding:10px 16px;">
<div class="label" style="color:#E8E2D8; margin-bottom:4px;">Fibrocartilage</div>
Menisci / labra — distributes load, deepens socket<br>
Shock absorption
</div>

<div class="box-tan" style="padding:10px 16px;">
<div class="label" style="margin-bottom:4px;">Ligamentous Elements</div>
Restrain excessive motion<br>
Contribute to joint <em>proprioception</em>
</div>

</div>

</div>
<div style="text-align:center;">

<!-- INSERT: Fig. 2-9 — Cervical motion segment / synovial joint anatomy -->
<div class="box-mid" style="height:300px; display:flex; align-items:center; justify-content:center;">
[Fig. 2-9 — Joint Anatomy]
</div>
<div class="fig-caption">Fig. 2-9 · Lateral view of a cervical motion segment</div>

</div>
</div>
</div>

---

<div class="hbar">Synovial Fluid & Articular Neurology</div>
<div class="content-area">
<div class="grid2">

<div>
<div class="box-sage" style="margin-bottom:8px; padding:10px 16px;">
<div class="label" style="color:#E8E2D8;">Synovial Fluid</div>
</div>
<div class="box-light">

- Viscous, plasma-derived fluid
- **Functions:**
  - Lubrication (weeping mechanism)
  - Nutrient delivery to avascular cartilage
  - Metabolic waste removal
- Viscosity ↓ with movement
  - → Warm up **before** manipulation

</div>
</div>

<div>
<div class="box-lav" style="margin-bottom:8px; padding:10px 16px;">
<div class="label" style="color:#E8E2D8;">Articular Neurology — 4 Receptor Types</div>
</div>
<div class="box-light">

| Type | Receptor | Function |
|------|----------|----------|
| **I** | Ruffini endings | Static position sense |
| **II** | Pacinian corpuscles | Dynamic motion |
| **III** | Golgi tendon-like | End-range limit |
| **IV** | Free nerve endings | Pain / nociception |

<div class="box-blue" style="margin-top:10px; font-size:0.88em;">
Manipulation activates mechanoreceptors → **pain inhibition** + reflex muscle relaxation
</div>

</div>
</div>

</div>
</div>

---

<div class="hbar">Mechanical Forces on Connective Tissue</div>
<div class="content-area">

<div style="display:grid; grid-template-columns:160px 1fr; gap:10px; align-items:center;">

<div class="box-blue" style="text-align:center; padding:20px 8px;">
<div class="label" style="color:#E8E2D8;">Tension</div>
</div>
<div class="box-light">Pulling force — elongates tissue<br>Exceeded → micro-tears, sprains, ligament failure</div>

<div class="box-sage" style="text-align:center; padding:20px 8px;">
<div class="label" style="color:#E8E2D8;">Compression</div>
</div>
<div class="box-light">Perpendicular squeezing force<br>Exceeded → disc herniation, endplate fracture</div>

<div class="box-lav" style="text-align:center; padding:20px 8px;">
<div class="label" style="color:#E8E2D8;">Shear</div>
</div>
<div class="box-light">Parallel forces in opposite directions<br><em>Most damaging</em> to intervertebral discs</div>

<div class="box-rose" style="text-align:center; padding:20px 8px;">
<div class="label" style="color:#E8E2D8;">Torque</div>
</div>
<div class="box-light">Rotational (twisting) force<br>Combines with other vectors during spinal manipulation</div>

</div>

<div class="box-blue" style="margin-top:14px; font-size:0.86em;">
**Newton's 3rd Law:** Every manipulative force generates an equal and opposite reaction — operator body mechanics directly affect patient safety.
</div>
</div>

---

<div class="hbar">Newton's Laws — Clinical Application</div>
<div class="content-area">

<div style="display:grid; grid-template-columns:160px 1fr; gap:10px; align-items:center;">

<div class="box-blue" style="text-align:center; padding:24px 8px;">
<div class="label" style="color:#E8E2D8;">1st Law</div>
<div style="color:#E8E2D8; font-size:0.82em;">Inertia</div>
</div>
<div class="box-light">
A joint at rest stays at rest.<br>
→ <em>Pre-load (positioning)</em> must overcome inertia before the thrust.
</div>

<div class="box-sage" style="text-align:center; padding:24px 8px;">
<div class="label" style="color:#E8E2D8;">2nd Law</div>
<div style="color:#E8E2D8; font-size:0.82em;">F = ma</div>
</div>
<div class="box-light">
Force = Mass × Acceleration<br>
→ Faster thrust (↑ acceleration) = same manipulative effect with <em>less force</em>.
</div>

<div class="box-rose" style="text-align:center; padding:24px 8px;">
<div class="label" style="color:#E8E2D8;">3rd Law</div>
<div style="color:#E8E2D8; font-size:0.82em;">Reaction</div>
</div>
<div class="box-light">
Equal and opposite reaction.<br>
→ Patient and operator both absorb the force; <em>operator posture is critical</em>.
</div>

</div>
</div>

---

<div class="hbar">Properties of Connective Tissue</div>
<div class="content-area">
<div class="grid4">

<div>
<div class="box-sage" style="padding:10px 14px; margin-bottom:6px;">
<div class="label" style="color:#E8E2D8;">Muscle</div>
</div>
<div class="box-light" style="padding:10px 14px;">
Viscoelastic — sustained stretch triggers reflex contraction<br><br>
Spasm cycle can be interrupted by manipulation
</div>
</div>

<div>
<div class="box-blue" style="padding:10px 14px; margin-bottom:6px;">
<div class="label" style="color:#E8E2D8;">Ligaments</div>
</div>
<div class="box-light" style="padding:10px 14px;">
Dense regular CT<br>
<em>Creep:</em> slow deformation under constant load<br>
<em>Hysteresis:</em> energy lost between loading / unloading
</div>
</div>

<div>
<div class="box-lav" style="padding:10px 14px; margin-bottom:6px;">
<div class="label" style="color:#E8E2D8;">Facet Joints</div>
</div>
<div class="box-light" style="padding:10px 14px;">
Paired synovial joints — guide & limit spinal motion<br><br>
Capacity for pain generation (Type IV nociceptors)
</div>
</div>

<div>
<div class="box-tan" style="padding:10px 14px; margin-bottom:6px;">
<div class="label">Intervertebral Discs</div>
</div>
<div class="box-light" style="padding:10px 14px;">
Nucleus pulposus + Annulus fibrosus<br>
Handles compressive & shear loads<br>
Vulnerable to <em>combined flexion + rotation</em>
</div>
</div>

</div>
</div>

---

<div class="hbar">Models of Spine Function</div>
<div class="content-area">
<div class="grid3">

<div>
<div class="box-blue" style="padding:12px 16px; margin-bottom:8px;">
<div class="label" style="color:#E8E2D8;">Passive Subsystem</div>
</div>
<div class="box-light">
Bony vertebrae, discs, ligaments<br>
Provides structural support & motion limits<br><br>
Failure: fracture, disc herniation, ligament tear
</div>
</div>

<div>
<div class="box-sage" style="padding:12px 16px; margin-bottom:8px;">
<div class="label" style="color:#E8E2D8;">Active Subsystem</div>
</div>
<div class="box-light">
Muscles and tendons<br>
Generate and control forces<br><br>
Failure: muscle imbalance, guarding, spasm
</div>
</div>

<div>
<div class="box-lav" style="padding:12px 16px; margin-bottom:8px;">
<div class="label" style="color:#E8E2D8;">Neural Control</div>
</div>
<div class="box-light">
Nervous system coordinates both subsystems<br>
Integrates proprioceptive feedback<br><br>
Failure: poor motor control, delayed reflexes
</div>
</div>

</div>

<div class="box-tan" style="margin-top:14px; font-size:0.9em;">
**Clinical Implication:** Spinal dysfunction = coordination failure across all 3 subsystems. Chiropractic adjustment addresses all three simultaneously — joint mobilization (passive) · neurophysiological reflex (neural) · reflex muscle relaxation (active).
</div>
</div>

---

<div class="hbar">Chapter 2 — Key Takeaways</div>
<div class="content-area">

<div style="display:grid; grid-template-columns:140px 1fr; gap:10px; align-items:center;">

<div class="box-blue" style="text-align:center; padding:12px 8px;">
<div class="label" style="color:#E8E2D8;">Force Vectors</div>
</div>
<div class="box-light">Direction and magnitude both matter — understanding vectors is prerequisite for safe technique.</div>

<div class="box-sage" style="text-align:center; padding:12px 8px;">
<div class="label" style="color:#E8E2D8;">6 DOF</div>
</div>
<div class="box-light">Every spinal joint has 6 degrees of freedom; adjustments target specific rotation/translation combinations.</div>

<div class="box-lav" style="text-align:center; padding:12px 8px;">
<div class="label" style="color:#E8E2D8;">Avascular<br>Cartilage</div>
</div>
<div class="box-light">Articular cartilage has no blood supply — movement drives nutrition via synovial fluid diffusion.</div>

<div class="box-rose" style="text-align:center; padding:12px 8px;">
<div class="label" style="color:#E8E2D8;">Neurophysiology</div>
</div>
<div class="box-light">4 receptor types mediate position, pain, and reflex; manipulation modulates all of them.</div>

<div class="box-tan" style="text-align:center; padding:12px 8px;">
<div class="label">Viscoelasticity</div>
</div>
<div class="box-light">Creep and hysteresis explain why positioning, pre-load, and warm-up affect adjustment outcomes.</div>

<div class="box-blue" style="text-align:center; padding:12px 8px;">
<div class="label" style="color:#E8E2D8;">3-Subsystem<br>Model</div>
</div>
<div class="box-light">Spinal dysfunction = coordination failure across passive + active + neural subsystems.</div>

</div>
</div>
