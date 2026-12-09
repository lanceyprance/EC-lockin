# Questions asked (per topic)

The bits that were confusing, with the short answer. Re-read this before the exam.

How to add one:

**Q: the question, in my words**

The short answer.

📍 Notes: link to the notes section

---

## Topic 1 — Current, voltage and power

(none yet)

---

## Topic 2 — Circuit elements and Kirchhoff's laws

(none yet)

---

## Topic 3 — Series, parallel, voltage and current division

(none yet)

---

## Topic 4 — Superposition, Thévenin and Norton

(none yet)

---

## Topic 5 — Node voltage analysis

(none yet)

---

## Topic 6 — Controlled sources and amplifier models

(none yet)

---

## Topic 7 — Operational amplifiers

**Q: Do we only ever work with op amps that have negative feedback?**

For the exam, yes: every op-amp circuit in the 10 past papers and the homeworks has negative feedback, so always use the two rules (no input current, v+ = v−). Check: follow the output back. If it reaches the − input (through R, C or a plain wire), it's negative feedback. If it only reaches the + input or nothing, it's a comparator that saturates at ±Esat (Topic 18, never examined). The Sallen–Key filter has a capacitor back to the + side, but its output is also wired to the − input, so the rules still apply.

📍 Notes: [Topic 7 §1 and §5](notes/07-op-amps.md)

---

## Topic 8 — Capacitors and inductors

(none yet)

---

## Topic 9 — First-order transients

(none yet)

---

## Topic 10 — Sinusoids, complex numbers and phasors

(none yet)

---

## Topic 11 — Impedance and phasor analysis

(none yet)

---

## Topic 12 — AC power and maximum power transfer

(none yet)

---

## Topic 13 — The ideal transformer and resonance

(none yet)

---

## Topic 14 — Transfer functions and frequency response

(none yet)

---

## Topic 15 — Op-amp filters

(none yet)

---

## Topic 16 — Nonlinear circuits and the diode

(none yet)

---

## Topic 17 — Rectifiers, clippers, clampers and peak detectors

(none yet)

---

## Topic 18 — Other nonlinear elements

(none yet)

---

## Slips found in the course material

These aren't questions you asked. They're mistakes in the slides or papers worth knowing about.

- **Lecture 22 notes** are headed "Lecture 23". The content is Lecture 22 (transformer and resonance).
- **Lecture 8 notes** are marked "not updated". Where they differ from the Lecture 8 slides (revision 3), trust the slides.
- **Final 2025 Q1e:** the official answer calls 8.6 V the "peak-peak value of V56". With no load the capacitor holds a steady 8.6 V, so it's really the peak (dc) value. 📍 [Topic 17](notes/17-rectifiers-clippers.md)
- **Final 2024 Q3(c):** no number is given for the turns ratio N1:N2. Resit 2025 Q3 uses 10:1. 📍 [Topic 13](notes/13-transformer-resonance.md)
- **Final 2023 Q2(c), (d):** no component values are given. Answer with formulas. 📍 [Topic 15](notes/15-op-amp-filters.md)
- **Final 2024 Q1e:** the question says VA = 4.5 V but the answer box says 5 V. Either way e3 = 5 V. 📍 [Topic 16](notes/16-diodes.md)
- **Resit 2022 Q1a:** the question asks for the power in RL, the answer box says Rs. Both are 125 μW (matched). 📍 [Topic 13](notes/13-transformer-resonance.md)
- **Final 2024 Q1b:** the arrow for I points against the real current, so as drawn I is negative. 📍 [Topic 9](notes/09-transients.md)
