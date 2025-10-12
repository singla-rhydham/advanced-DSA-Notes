# Lecture 2.1: Optimal Binary Search Tree (OBST)
**Link:** [Video](https://www.youtube.com/watch?v=9rkYRjonAG4&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=6)

---

## 1) BST — Quick Recap
- **BST rule:** left < node < right.
- **OBST:** a BST arrangement that **minimizes the expected search cost** (weighted by probabilities).

---

## 2) Internal vs External (Extended) Nodes
- **Internal nodes:** real nodes actually present
- **External nodes:** null leaves between/around keys
- **NOTE:** number of external nodes = internal nodes + 1.

### Example: BST with 3 keys and extended (external) nodes

```
           (a2)
          /   \
      (a1)   (a3)
      /  \   /  \
    e0   e1 e2  e3
```
- Internal nodes → a₁, a₂, a₃  
- External nodes → e₀–e₃ (null children after each real node)

---

## 3 ) Probabilities
- \(p_i\): probability of **successful** search for key \(a_i\)  
- \(q_i\): probability of **unsuccessful** search reaching external node \(e_i\)  
- For \(n\) keys → \(n+1\) external probabilities  

**Illustrative values (from board example):**

| Keys \(a_i\) | a₁ | a₂ | a₃ |
|---|---:|---:|---:|
| \(p_i\) | 0.3 | 0.1 | 0.1 |

| External \(e_i\) | e₀ | e₁ | e₂ | e₃ |
|---|---:|---:|---:|---:|
| \(q_i\) | 0.1 | 0.1 | 0.1 | 0.1 |

---

## 4 ) Total Expected Cost (Successful + Unsuccessful)

$$
\text{Total Cost} =
\sum_{i=1}^{n} p_i\,\mathrm{level}(a_i)
+ \sum_{i=0}^{n} q_i\,(\mathrm{level}(e_i)-1)
$$

- `level(aᵢ)` = comparisons to reach aᵢ  
- `level(eᵢ) − 1` = comparisons before the null edge to eᵢ  

---

## 5 ) How many BSTs for a key set?

For \(n\) ordered keys, the number of distinct BST shapes is the **Catalan number**

$$
C_n = \frac{1}{n+1}\binom{2n}{n}
\quad\Rightarrow\quad
C_3 = \frac{1}{4}\binom{6}{3} = 5
$$

---

## 6 ) All 5 BST shapes for 3 keys (a₁ < a₂ < a₃)

**Right-skewed**
```
a1
  \
   a2
    \
     a3
```

**Balanced tree**
```
   a2
  /  \
 a1  a3
```
**Left-skewed**
```
    a3
   /
  a2
 /
a1
```

**Another balanced tree**
```
    a1
      \
       a3
      /
     a2

```

**Last balanced tree**
```
    a3
   /
 a2
   \
    a1
```

> For each shape, evaluate the **Total Cost** and choose the minimum.  
> That tree is the **Optimal Binary Search Tree**.

---

## 7 ) Why we need Dynamic Programming next
- The number of BSTs grows **exponentially** (Catalan sequence).  
- Brute force is infeasible for large n.  
- Hence we’ll use **Dynamic Programming** to compute OBST efficiently (covered in Lecture 2.2).

---

## 8 ) Key Takeaways
| Item | Meaning |
|---|---|
| \(p_i\) | Probability of successful search for \(a_i\) |
| \(q_i\) | Probability of unsuccessful search at \(e_i\) |
| External nodes | \(n+1\) of them for \(n\) keys |
| Total cost | Σ pᵢ·level(aᵢ) + Σ qᵢ·(level(eᵢ -1)) |
| OBST | BST that minimizes expected total cost |

---
---

# Lecture 2.2 — Dynamic Programming Approach for OBST
**Link:** [Video](https://www.youtube.com/watch?v=JCrEjmvlFJM&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=7)

---

## 1) Why Dynamic Programming?

When constructing an Optimal Binary Search Tree (OBST),  
we must find the tree arrangement that yields **minimum expected cost**.  
But as the number of keys grows, the number of possible BSTs grows **exponentially** (Catalan sequence).  

Instead of recalculating the cost for every possible subtree again and again,  
we can reuse solutions to **smaller subtrees** — this is the essence of **Dynamic Programming (DP)**.

**DP principles used here:**
- **Optimal substructure:** Cost of a larger BST depends on the optimal cost of its left and right subtrees.
- **Overlapping subproblems:** The same subtree costs (e.g., \(C(2,3)\)) appear multiple times in different parent calls.

Hence, OBST can be solved efficiently using DP.

---

## 2) Defining the DP State

We define:

$$
C(i, j) = \text{minimum cost of the Optimal BST formed from keys } a_{i+1} \text{ to } a_j
$$

- \(i, j\) → indices marking the range of keys under consideration.  
- \(C(i, j)\) → contains [ j - i ] number of nodes from node numbered (i+1) to j
- \(C(i, j)\) is **0** if there are **no keys** in that range (i.e., \(j = i\)).  

---

## 3) Recurrence Relation

For a given range \([i+1, j]\),  
we can choose each key \(k\) (where \(i < k <= j\)) as the **root**,  
then recursively compute the left and right subtree costs.

The recurrence is:

$$
C(i, j) = 
\min_{i < k \le j} 
\big[
   C(i, k-1) + C(k, j)
\big]
+ W(i, j)
$$

where:
- \(C(i, k-1)\) → cost of left subtree (keys before \(k\))
- \(C(k, j)\) → cost of right subtree (keys after \(k\))
- \(W(i, j)\) → total weight (sum of all probabilities between \(i+1\) and \(j\))

---

## 4) Weight Function \(W(i,j)\)

The **weight function** represents the **total probability mass** of all keys and external nodes between indices \(i\) and \(j\):

$$
W(i, j) = \sum_{k=i+1}^{j} p_k + \sum_{k=i}^{j} q_k
$$

This can also be built iteratively:

$$
W(i, j) = W(i, j-1) + p_j + q_j
$$

That means, for every range expansion,  
we just add the current \(p_j\) and \(q_j\) to the previous total.

---

## 5) Base Conditions

| Case | Meaning | Value |
|------|----------|-------|
| \(C(i, i)\) | No internal nodes (empty tree) | 0 |
| \(W(i, i)\) | Only one external node \(q_i\) | \(q_i\) |

For instance:
- \(C(0,0)=0\)
- \(C(3,3)=0\)

---

## 6) Example: Computing \(C(0,3)\)

To compute total cost for all three keys:

$$
C(0,3) = \min_{0 < k \le 3} 
\big[
   C(0, k-1) + C(k, 3)
\big]
+ W(0,3)
$$

Breakdown (as seen on board):

1. **For k = 1**
   $$
   C(0,3) = C(0,0) + C(1,3) + W(0,3)
   $$

2. **For k = 2**
   $$
   C(0,3) = C(0,1) + C(2,3) + W(0,3)
   $$

3. **For k = 3**
   $$
   C(0,3) = C(0,2) + C(3,3) + W(0,3)
   $$

Then take the **minimum** of all the above.

---

### Sub-computations

From the board:
```
C(1,3) = min {
    C(1,1) + C(2,3),
    C(1,2) + C(3,3)
} + W(1,3)

and

C(2,3) = min {
    C(2,2) + C(3,3)
} + W(2,3)
```
 
 
Since \(C(1,1) = 0\) and \(C(3,3) = 0\), we reuse previously computed smaller results  
(like \(C(2,3)\)) when evaluating larger ones (like \(C(1,3)\) or \(C(0,3)\)).

This shows **overlapping subproblems**:  
\(C(2,3)\) is needed multiple times.

---

## 7) Final Observation

- Every range \((i,j)\) reuses smaller subproblems → **overlap**  
- Each optimal subtree builds upon previous optimal solutions → **optimal substructure**  

Hence, we apply **Dynamic Programming** to fill a table of \(C(i,j)\) values iteratively.

**Final recurrence summary:**

$$
\begin{aligned}
C(i,i) &= 0 \\
C(i,j) &= \min_{i<k\le j} [\,C(i,k-1)+C(k,j)\,] + W(i,j) \\
W(i,j) &= W(i,j-1) + p_j + q_j
\end{aligned}
$$

---

# Lecture 2.3 — Solving Optimal BST Using Dynamic Programming (Example & Algorithm)
**Link:** [Video](https://www.youtube.com/watch?v=67Y_Ww_-Jaw&list=PLv9sD0fPjvSHqIOLTIvHJWjkdH0IdzmXT&index=8)

---
![DP Table for OBST](./images/Lecture2.3_OBST_DP_Example.png)

---
## 1) Overview
In this lecture we **implement the DP formulation** of OBST on a concrete example  
containing **4 keys** (`20 40 60 80`) and their corresponding probabilities.

A full DP table is built that stores, for every range (i ,j):

| Symbol | Meaning |
|---------|----------|
| **W[i][j]** | total weight of probabilities in that range |
| **C[i][j]** | minimum cost of the OBST formed from keys i + 1 … j |
| **R[i][j]** | index of the chosen **root** that gave the minimum cost |

---

## 2) Step 1 — Initialize
For each i = 0…n:

- **Base weights:** `W[i][i] = q[i]`  
- **Base costs:**  `C[i][i] = 0`  
- **Roots:**       `R[i][i] = 0` (there is no node in an empty tree)

These correspond to the first diagonal (`j − i = 0`) of the DP table.

---

## 3) Step 2 — Compute Weights
Iteratively expand the range using  

$$
W(i,j)=W(i,j-1)+p_j+q_j
$$

and fill all possible W₀₁, W₁₂, W₂₃, W₃₄, …  
These are straightforward as all pᵢ and qᵢ are known.

---

## 4) Step 3 — Compute Costs & Roots

For every range (i,j) where j − i ≥ 1:

$$
C(i,j)=\min_{i<k\le j}
\Big[
C(i,k-1)+C(k,j)
\Big]+W(i,j)
$$

and  

$$
R(i,j)=k_{\text{that minimized }C(i,j)}
$$

- **Case j − i = 1:** Only one key → that key is the root.  
  `C(i,j)=W(i,j)`  
- **Case j − i = 2:** Two keys → evaluate both as root, pick the smaller cost.  
- **Continue** increasing (j − i) until the full range (0,n).

Each row in the DP table corresponds to one additional node in the subtree.

### Scaling Note
To avoid fractions, the video multiplied all probabilities by 16.  
Hence every computed cost must finally be **divided by 16**.

Example:  `C(0,4)=32 ⇒ Actual Cost = 32 / 16 = 2`

---

## 5) Step 4 — Reconstruct the Tree

Once the DP table is filled:

1. **Start from** `R[0][n]` → the overall root.  
2. For that root k, split the range into left (i,k−1) and right (k,n).  
3. Recursively repeat using their respective R values until all subranges collapse.

Example reconstruction (from board):
```
R[0,4] = 2 → root = key2 (40)
left → R[0,1] = 1 → key1 (20)
right → R[2,4] = 3 → key3 (60)
right → R[3,4] = 4 → key4 (80)
```
```
**Final OBST structure**

    40
   /  \
 20    60
         \
          80
```

---


##  6) Key Reminders
| Symbol | Meaning |
|---------|----------|
| \(p_i\) | successful-search probability of key i |
| \(q_i\) | unsuccessful-search probability before key i |
| \(W[i][j]\) | cumulative probability mass for (i,j) |
| \(C[i][j]\) | minimal cost for range (i,j) |
| \(R[i][j]\) | index of root producing minimal cost |
| Final OBST | built recursively using R table |

