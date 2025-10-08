# Advanced DSA Notes – Amortized Analysis

---

## Lecture 1.1: Amortized vs Asymptotic Time Complexity
**Link:** [Video](https://www.youtube.com/watch?v=WIabUqbOFP0&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=3)  

### Key Idea
- **Asymptotic Analysis:** Worst-case, Big-O bound, often too loose.  
- **Amortized Analysis:** Average cost per operation over a sequence, gives tighter bound.  

### Example: Shop Items
- Shop has 500 items costing ₹1 each and 1 item costing ₹500.  
- **Asymptotic estimate:** `(501 × 500) = 250,500`  
- **Actual (amortized) cost:** `(500 × 1) + (1 × 500) = 1,000`  

👉 Asymptotic bound is misleading here, while amortized gives a realistic picture.

---

## Lecture 1.2: Aggregate Method
**Link:** [Video](https://www.youtube.com/watch?v=WIabUqbOFP0&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=4)  

### Formula
\[
\text{Amortized Cost} = \frac{\text{Total Cost of All Operations}}{\text{Number of Operations}}
\]

### Example: Dynamic Vector Insertions
When capacity doubles, insertion costs spike. Otherwise, cost = 1.  

#### Compact Cost Table (1–16 insertions)
| i=1 | i=2 | i=3 | i=4 | i=5 | i=6 | i=7 | i=8 |
|-----|-----|-----|-----|-----|-----|-----|-----|
| 1   | 2   | 3   | 1   | 5   | 1   | 1   | 1   |

| i=9 | i=10 | i=11 | i=12 | i=13 | i=14 | i=15 | i=16 |
|-----|------|------|------|------|------|------|------|
| 9   | 1    | 1    | 1    | 1    | 1    | 1    | 1    |

### Rule
- If *i* is a power of 2 → Cost = *i*  
- Otherwise → Cost = 1  

**Conclusion:** Amortized insertion cost = O(1).

---

## Lecture 1.3: Accounting Method
**Link:** [Video](https://www.youtube.com/watch?v=WIabUqbOFP0&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=5)  

### Definition
- Assign a fixed **amortized cost** per operation.  
- Surplus (credit) from cheap operations pays for costly operations later.  
- Must ensure balance never goes negative.  

### Example: Vector Insertions  
Let amortized cost per operation = **4**. Would also work for cost = **3**

#### Compact Credit Table
| i=1 | i=2 | i=3 | i=4 | i=5 | i=6 | i=7 | i=8 |
|-----|-----|-----|-----|-----|-----|-----|-----|
| +3  | +2  | +1  | +3  | -1  | +3  | +3  | +3  |

| i=9 | i=10 | i=11 | i=12 | i=13 | i=14 | i=15 | i=16 |
|-----|------|------|------|------|------|------|------|
| -5  | +3   | +3   | +3   | +3   | +3   | +3   | +3   |

Balance always stays ≥ 0 → valid accounting scheme.  

**Conclusion:** Amortized cost per insertion = O(1).

---

## Lecture 1.4: Potential Method
**Link:** [Video](https://www.youtube.com/watch?v=WIabUqbOFP0&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=6)  

### Formula
\[
C_i^{\hat{}} = C_i + \Phi(D_i) - \Phi(D_{i-1})
\]  
where Φ(D) is the potential of the data structure.  

### Example: Stack with Potential Φ(D) = Number of elements
- **Multipop:**  
  - Actual cost = K  
  - ΔΦ = (N − K) − N = −K  
  - Amortized cost = K − K = 0  

- **Pop:**  
  - Actual cost = 1  
  - ΔΦ = (N − 1) − N = −1  
  - Amortized cost = 1 − 1 = 0  

- **Push:**  
  - Actual cost = 1  
  - ΔΦ = (N + 1) − N = +1  
  - Amortized cost = 1 + 1 = 2  

### Observations
- Potential represents “stored work”.  
- Expensive operations (multipop, pop) become free in amortized terms.  
- Push has amortized cost = 2.  

**Conclusion:** Stack operations are O(1) amortized using the potential method.  

---
