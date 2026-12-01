[zhang-suen-thinning.md](https://github.com/user-attachments/files/35703839/zhang-suen-thinning.md)
# Zhang–Suen Thinning Algorithm

T. Y. Zhang and C. Y. Suen’s 1984 paper *A Fast Parallel Algorithm for Thinning Digital Patterns* addresses a problem in character recognition. A thick stroke contains many pixels that describe its width, while its endpoints, branches, and connections describe its shape. The algorithm peels pixels from the boundary of a binary pattern to obtain a one-pixel-wide skeleton.

## 1. How the algorithm evaluates a pixel

A foreground pixel has value 1 and a background pixel has value 0. To decide whether to remove a foreground pixel P₁, the algorithm examines its eight neighbors in a 3 × 3 window (Figure 1).

| Northwest | North | Northeast |
|:---:|:---:|:---:|
| P₉ | P₂ | P₃ |
| P₈ | **P₁** | P₄ |
| P₇ | P₆ | P₅ |

Two measurements are used in both deletion steps.

- **B(P₁)** counts foreground neighbors. A candidate must satisfy **2 ≤ B(P₁) ≤ 6**. For example, a stroke endpoint with only one neighbor is retained.
- **A(P₁)** counts transitions from 0 to 1 when visiting P₂ through P₉ clockwise and returning to P₂. A candidate must satisfy **A(P₁) = 1**, meaning that its foreground neighbors form one continuous run around the ring.

**Example from Figure 2.** The neighbors contain two separate runs of foreground pixels, so A(P₁) = 2. Removing the center could disconnect the two groups. The algorithm therefore keeps it.

## 2. Why each iteration has two steps

Each step applies the two tests above and its own directional conditions. Since pixel values are binary, a product is zero when at least one of its factors is zero.

| Step | Both additional conditions must hold | Boundary pixels targeted |
|---|---|---|
| 1 | P₂ × P₄ × P₆ = 0 and P₄ × P₆ × P₈ = 0 | South or east edges and northwest corners |
| 2 | P₂ × P₄ × P₈ = 0 and P₂ × P₆ × P₈ = 0 | North or west edges and southeast corners |

Within each step, the algorithm first marks **all** qualifying pixels using the same image, then deletes them together. This is what makes the thinning rule parallel. Step 2 uses the image produced by Step 1. Alternating directions lets the algorithm recheck the remaining connections before thinning the opposite side. The process stops when neither step removes a pixel in a full iteration.

## 3. The letter H and the experimental results

Figure 4 illustrates the method on a thick capital **H**. As the outer pixels are removed, the two vertical strokes become thinner and the horizontal stroke still connects them. This crossbar shows why connectivity matters in character recognition. Losing it would turn one character into two separate strokes.

Table I reports that the algorithm was **1.5 to 2.3 times faster** than the earlier two-step and four-step methods used for comparison. The authors report that the resulting skeletons look similar. The speed range describes the tested patterns and implementations.

*Reference* — T. Y. Zhang and C. Y. Suen, “A Fast Parallel Algorithm for Thinning Digital Patterns,” *Communications of the ACM*, 27(3), 236–239, March 1984.
