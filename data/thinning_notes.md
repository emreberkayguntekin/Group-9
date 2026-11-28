<h1 align="center">Thinning</h1>

Thinning removes boundary pixels from a binary foreground set A, layer by layer, until only a thin, line-like (ideally one pixel wide) shape remains. It is built on the hit-or-miss transform and applied with a sequence of structuring elements.

**1. Definition Using the Hit-or-Miss Transform**

*Single Structuring Element*

The thinning of a set A of foreground pixels by a structuring element B is denoted A ⊗ B. It removes from A the pixels that the hit-or-miss transform (HMT) of A by B detects.

```text
A ⊗ B = A − (A ⊛ B)
      = A ∩ (A ⊛ B)ᶜ
```

Here, ⊛ denotes the hit-or-miss transform, − denotes set difference, ∩ denotes intersection, and ᶜ denotes complement. The second line follows from the definition of set difference (Eq. 2-40): A − C = A ∩ Cᶜ.

*Interpretation:* Every pixel of A where B finds a match (a "hit") is deleted. Pixels without a match stay in A.

**2. Sequence of Structuring Elements**

A single B thins A in only one direction, so a more useful and symmetric thinning uses a *sequence* of structuring elements (Eq. 9-24).

```text
{B} = {B¹, B², B³, …, Bⁿ}
```

Thinning A by the sequence {B} applies the elements one after another, each working on the result of the previous one (Eq. 9-25).

```text
A ⊗ {B} = ( … ( (A ⊗ B¹) ⊗ B² ) … ) ⊗ Bⁿ
```

**3. Procedure**

1. Thin A by one pass with B¹.
2. Thin the result by one pass with B².
3. Continue in the same way until the result has been thinned by one pass with Bⁿ.
4. This completes one *full pass* through all structuring elements.
5. Repeat the entire process until no further changes occur after one complete pass through all structuring elements (convergence).

Each individual thinning step is computed with Eq. (9-23), A ⊗ Bⁱ = A − (A ⊛ Bⁱ).

**4. Standard Set of Structuring Elements (Figure 9.23)**

The textbook uses a set of structuring elements for routine thinning, shown in Fig. 9.23(a). Each element is the previous one rotated clockwise by 45°.

```text
Bⁱ = Bⁱ⁻¹ rotated clockwise by 45°
```

Rotating the elements makes the process treat all directions, so the thinned result is not biased towards one side.

*Worked Example (Figure 9.23)*

| Step | Result |
|---|---|
| Fig. 9.23(a) | Set of structuring elements B¹, …, Bⁿ |
| Fig. 9.23(b) | Set A to be thinned |
| Fig. 9.23(c) | A₁ = A ⊗ B¹, thinning A with one pass of B¹ |
| Next panel | A₂ = A₁ ⊗ B², thinning A₁ with B² |
| Remaining panels | Passes with the remaining structuring elements |
| Fig. 9.23(l) | Final thinned result |
| Fig. 9.23(m) | Thinned set converted to m-connectivity |

- No changes occurred from A₇ to A₈ or from A₉ to A₁₁.
- Convergence was achieved after the second pass of B⁶.

*Note:* The screenshot labels the result of A₁ ⊗ B² as "Fig. 9.23(c)" again and refers to "Figs. 9.21(e) through (k)". These look like typos in the text, probably 9.23(d) and Figs. 9.23(e)–(k). Check the book before citing panel letters.

**5. Conversion to m-Connectivity**

The thinned set can still contain places where two pixels connect to a pixel through both a 4-path and an 8-path (multiple paths). Converting the result to *m-connectivity* (mixed connectivity, see Section 2.5 and Problem 9.29) removes these redundant paths. The result is a clean path with a single connection between neighboring pixels.

**6. Practical Remark**

As in the earlier sections, the image containing A is assumed to be padded to accommodate all excursions of B, and the result is cropped afterwards. Only A is shown in the figures for simplicity.

**7. Summary**

| Concept | Expression / Idea |
|---|---|
| Thinning (one SE) | A ⊗ B = A − (A ⊛ B) = A ∩ (A ⊛ B)ᶜ |
| SE sequence | {B} = {B¹, B², …, Bⁿ} |
| Thinning by sequence | A ⊗ {B} = (…((A ⊗ B¹) ⊗ B²)…) ⊗ Bⁿ |
| SE rotation | Bⁱ = Bⁱ⁻¹ rotated clockwise by 45° |
| Stopping rule | Stop when a full pass through all Bⁱ causes no change |
| Post-processing | Convert to m-connectivity to remove multiple paths |

*Reference* — Gonzalez and Woods, *Digital Image Processing*, Figure 9.23 and Equations (9-23)–(9-25).
