# PACKAGE 1

## FILE: source_metadata.json

```json
{
  "title": "The Chrono-Spatial Sequence Projector",
  "domain": "Graphs and Network Topology",
  "subdomain": "Functional Graphs and Binary Lifting",
  "solution_style": "Insight",
  "target_difficulty": "3400+",
  "target_language": "Python",
  "intended_time_complexity": "O((N + Q) \\log K)",
  "intended_memory_complexity": "O(N \\log K)",
  "limit_status": "pending_agent_profiling"
}
```

## FILE: agent_handoff.md

```markdown
# Agent Handoff: The Chrono-Spatial Sequence Projector

## Taxonomy & Valid Domains
**Primary Domain:** Graphs and Network Topology
**Primary Subdomain:** Functional Graphs and Binary Lifting

**Valid Alternative Taxonomies (Sorted by Relatedness):**
1. Mathematics / Matrix Exponentiation and Affine Transformations
2. Dynamic Programming / Binary Lifting
3. Data Structures / Online Query Processing

## Formal Mathematical Restatement
Given a directed functional graph of $N$ vertices (out-degree exactly 1), each vertex $i$ is associated with a 2D affine transformation over homogeneous coordinates, represented by a $3 \times 3$ matrix $M_i$ with the bottom row fixed to $[0, 0, 1]$.

For $Q$ online queries, given a starting vertex $U$, an initial state vector $V = \begin{pmatrix} X \\ Y \\ 1 \end{pmatrix}$, and an integer $K$, compute the final vertex and the final state vector after $K$ transitions. The state vector is updated as $V_{new} = M_u V \pmod{10^9+7}$ at each step. Queries are encrypted using the results of the previous query to enforce strict sequential processing.

## Primary Invariant
The composition of 2D affine transformations is associative but strictly non-commutative. Because the graph is functional, every path of length $K$ is uniquely determined. By maintaining the associativity of the matrix products $M_{path} = M_{v_K} M_{v_{K-1}} \dots M_{v_1}$, we can compute $2^j$-step jumps using Binary Lifting.

## Complexities
- **Time Complexity:** $O((N + Q) \log K)$
- **Space Complexity:** $O(N \log K)$

## Adversarial Decoys & Traps
1. **The Naive Simulator ($O(Q \cdot K)$):** Simulates step-by-step. Fails instantly on $K = 10^{18}$ (TLE).
2. **The Cycle-Reduction Trap ($O(Q \cdot N)$):** Attempts to find the cycle using Floyd's Tortoise and Hare, reduces $K \pmod C$, and simulates the rest. Fails because tracking the non-commutative affine state into the cycle is implementation hell, and simulating the remainder $K \pmod C$ takes $O(N)$ per query on a giant cycle. (TLE/WA).
3. **The Commutative Simplifier:** Assumes matrix multiplication is commutative or botches the composition order ($M_A M_B$ instead of $M_B M_A$). Silently corrupts the state. (WA).
4. **The DFS Death Trap:** Uses standard tree-based DFS to build the Binary Lifting table. The functional graph contains cycles and massive bamboos (tails). DFS triggers `RecursionError` / Stack Overflow. (RE).
5. **The Object-Oriented Python Trap:** Implements the $3 \times 3$ matrices using classes or nested tuples in the inner DP loop. The object allocation overhead for $60 \times 10^5$ states causes Python to TLE. The intended solution flattens the matrix into 6 primitive 1D arrays.
```

## FILE: instruction.md

```markdown
Time limit per test: PENDING_AGENT_PROFILING
Memory limit per test: PENDING_REPOSITORY_CONFIGURATION

## Problem Statement

You are the Chief Architect of the Chrono-Spatial Sequence Projector, a massive network of $N$ automated relay nodes.

Due to strict physical constraints, the network forms a **directed functional graph**: every node $i$ has exactly one outgoing transmission pipe pointing to a destination node $P_i$. (A node may point to itself, $P_i = i$).

When a signal passes through node $i$, it carries a 2D chrono-spatial coordinate $(x, y)$. The node's internal projector applies a proprietary 2D affine transformation to the signal before sending it to $P_i$. Specifically, the new coordinates are calculated as:

$$x_{new} = (A_{11, i} \cdot x + A_{12, i} \cdot y + B_{1, i}) \pmod M$$
$$y_{new} = (A_{21, i} \cdot x + A_{22, i} \cdot y + B_{2, i}) \pmod M$$

where $M = 10^9 + 7$.

To calibrate the network, you must process $Q$ sequential diagnostic queries. For each query, a signal is injected at a starting node $U$ with initial coordinates $(X, Y)$ and is allowed to propagate for exactly $K$ jumps. You must determine the final node and the final $(x, y)$ coordinates of the signal.

### The Sequential Security Lock (Online Queries)

To prevent offline predictive attacks, the diagnostic system enforces a strict sequential lock. The parameters for each query are encrypted using the results of the *immediately preceding* query.

Let $last\_node$, $last\_x$, and $last\_y$ be the final node index and coordinates of the previous query. For the very first query, assume $last\_node = 0$, $last\_x = 0$, and $last\_y = 0$.

You will receive encoded parameters: $U_{enc}$, $X_{enc}$, $Y_{enc}$, and $K_{enc}$. You must decrypt them using the bitwise XOR operator ($\oplus$) as follows:

1. $U_{actual} = ((U_{enc} \oplus last\_node) \pmod N) + 1$
2. $X_{actual} = (X_{enc} \oplus last\_x) \pmod M$
3. $Y_{actual} = (Y_{enc} \oplus last\_y) \pmod M$
4. $K_{actual} = K_{enc} \oplus (last\_x \oplus last\_y)$

After simulating the $K_{actual}$ jumps, you must update $last\_node$, $last\_x$, and $last\_y$ with the results of the current query to decrypt the next one.

## Input Format

The input is provided strictly as a single JSON object.

```json
{
  "N": "<integer: number of nodes>",
  "Q": "<integer: number of queries>",
  "nodes": [
    {
      "id": "<integer: 1 to N>",
      "P": "<integer: destination node 1 to N>",
      "A11": "<integer>", "A12": "<integer>", "B1": "<integer>",
      "A21": "<integer>", "A22": "<integer>", "B2": "<integer>"
    },
    ...
  ],
  "queries": [
    {
      "U": "<integer: encoded start node>",
      "X": "<integer: encoded start X>",
      "Y": "<integer: encoded start Y>",
      "K": "<integer: encoded jumps>"
    },
    ...
  ]
}
```

## Output Format

Output a single JSON object containing the results of all queries in order.

```json
{
  "results": [
    {
      "final_node": "<integer: 1 to N>",
      "final_x": "<integer>",
      "final_y": "<integer>"
    },
    ...
  ]
}
```

## Constraints

- $1 \le N, Q \le 10^5$
- $1 \le P_i \le N$
- $0 \le A_{11}, A_{12}, B_1, A_{21}, A_{22}, B_2 < 10^9 + 7$
- $M = 10^9 + 7$
- The decrypted values will always satisfy: $1 \le U_{actual} \le N$, $0 \le X_{actual}, Y_{actual} < 10^9 + 7$, and $1 \le K_{actual} \le 10^{18}$.
```

## FILE: tutorial.md

```markdown
## Key insights

The problem asks us to simulate $K$ transitions on a directed graph where every node has an out-degree of exactly 1 (a functional graph). Because $K$ can be up to $10^{18}$, step-by-step simulation is impossible.

The state transition at each node is a 2D affine transformation. In mathematics, an affine transformation can be elegantly represented as a linear transformation using homogeneous coordinates. We can represent the state as a $3 \times 1$ vector and the transformation at node $i$ as a $3 \times 3$ matrix $M_i$:

$$ \begin{pmatrix} x_{new} \\ y_{new} \\ 1 \end{pmatrix} = \begin{pmatrix} A_{11} & A_{12} & B_1 \\ A_{21} & A_{22} & B_2 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \\ 1 \end{pmatrix} \pmod M $$

Because matrix multiplication is associative, we can group sequential transformations. The combined effect of moving from node $u$ to $v$ and then to $w$ is simply the product of their matrices: $M_{combined} = M_v \times M_u$. This associativity is the exact property required to apply **Binary Lifting**.

## Algorithmic considerations or choices

We build a Binary Lifting table iteratively. Let `up[j][i]` be the node reached after $2^j$ steps starting from node $i$, and `mat[j][i]` be the composed $3 \times 3$ matrix for those $2^j$ steps.

The transitions are:
1. `mid = up[j-1][i]`
2. `up[j][i] = up[j-1][mid]`
3. `mat[j][i] = mat[j-1][mid] * mat[j-1][i]`

**Crucial Detail 1: Non-Commutativity.** Matrix multiplication is strictly non-commutative. The order $M_{mid} \times M_i$ is mandatory because the signal passes through $i$ *before* it passes through `mid`. Reversing this order will silently corrupt the coordinates.

**Crucial Detail 2: Iterative DP vs DFS.** Standard binary lifting on trees uses DFS. A functional graph contains cycles and potentially massive linear tails ("bamboos"). A DFS will exceed the maximum recursion depth. The DP table must be built iteratively.

**Crucial Detail 3: Python Object Overhead.** Creating millions of $3 \times 3$ matrix objects or tuples in Python will cause a Time Limit Exceeded (TLE) due to memory allocation overhead. To achieve maximum performance, we flatten the 6 active variables of the matrix into 6 separate 2D primitive lists (`m0`, `m1`, `m2`, `m3`, `m4`, `m5`) and alias them in the inner loop to maximize CPU cache locality.

## Complexity analysis

- **Precomputation:** We compute $\approx 61$ bits for $N$ nodes. Each state requires 12 multiplications and 8 additions. This takes $O(N \log K)$ time and space.
- **Query Processing:** For each of the $Q$ queries, we decompose $K$ into its binary representation (at most 61 bits) and perform vector-matrix multiplications. This takes $O(Q \log K)$ time.
- **Total Complexity:** $O((N + Q) \log K)$ time and $O(N \log K)$ space. This easily runs within standard time limits.

## Edge cases

1. **Identity and Absorbing States:** Nodes where the matrix is the identity matrix ($A_{11}=1, A_{22}=1$, rest $0$) or a zero matrix. The matrix multiplication logic naturally handles these without special casework.
2. **Self-Loops:** A node pointing to itself ($P_i = i$). The binary lifting correctly exponentiates the matrix $M_i$ to the power of $K$.
3. **$K$ Boundaries:** $K$ being exactly a power of 2, or $2^j - 1$. The bitwise decomposition `while K > 0: if K & 1: ... K >>= 1` handles all integers uniformly.

## Common pitfalls

1. **Modulo Omissions:** Forgetting to apply $\pmod{10^9+7}$ during the intermediate additions of the matrix multiplication, leading to Python handling massive arbitrary-precision integers and slowing down exponentially.
2. **Desynchronized State Updates:** During the query phase, updating the current node $u = up[j][u]$ *before* calculating the new coordinates using the old $u$'s matrix. The coordinates and the node must be updated simultaneously.
3. **Offline Sorting:** Attempting to sort queries to optimize cache hits. The strict XOR encryption forces the queries to be processed purely online.
```

## FILE: reference.py

```python
import sys
import json

def solve():
    input_data = sys.stdin.read()
    if not input_data.strip():
        return
        
    data = json.loads(input_data)
    
    N = data['N']
    Q = data['Q']
    MOD = 10**9 + 7
    MAX_BITS = 61 
    
    # Flattened DP tables for cache-friendly sequential access
    up = [[0] * N for _ in range(MAX_BITS)]
    m0 = [[1] * N for _ in range(MAX_BITS)] # A11
    m1 = [[0] * N for _ in range(MAX_BITS)] # A12
    m2 = [[0] * N for _ in range(MAX_BITS)] # B1
    m3 = [[0] * N for _ in range(MAX_BITS)] # A21
    m4 = [[1] * N for _ in range(MAX_BITS)] # A22
    m5 = [[0] * N for _ in range(MAX_BITS)] # B2
    
    # Base cases (j = 0)
    for i, node in enumerate(data['nodes']):
        u = node['id'] - 1
        up[0][u] = node['P'] - 1
        m0[0][u] = node['A11'] % MOD
        m1[0][u] = node['A12'] % MOD
        m2[0][u] = node['B1'] % MOD
        m3[0][u] = node['A21'] % MOD
        m4[0][u] = node['A22'] % MOD
        m5[0][u] = node['B2'] % MOD
        
    # Iterative DP construction O(N log K)
    for j in range(1, MAX_BITS):
        up_prev, m0_prev, m1_prev, m2_prev = up[j-1], m0[j-1], m1[j-1], m2[j-1]
        m3_prev, m4_prev, m5_prev = m3[j-1], m4[j-1], m5[j-1]
        
        up_curr, m0_curr, m1_curr, m2_curr = up[j], m0[j], m1[j], m2[j]
        m3_curr, m4_curr, m5_curr = m3[j], m4[j], m5[j]
        
        for i in range(N):
            mid = up_prev[i]
            up_curr[i] = up_prev[mid]
            
            # Matrix multiplication: M_new = M_mid * M_i
            m0_curr[i] = (m0_prev[mid] * m0_prev[i] + m1_prev[mid] * m3_prev[i]) % MOD
            m1_curr[i] = (m0_prev[mid] * m1_prev[i] + m1_prev[mid] * m4_prev[i]) % MOD
            m2_curr[i] = (m0_prev[mid] * m2_prev[i] + m1_prev[mid] * m5[j-1][i] + m2_prev[mid]) % MOD
            
            m3_curr[i] = (m3_prev[mid] * m0_prev[i] + m4_prev[mid] * m3_prev[i]) % MOD
            m4_curr[i] = (m3_prev[mid] * m1_prev[i] + m4_prev[mid] * m4_prev[i]) % MOD
            m5_curr[i] = (m3_prev[mid] * m2_prev[i] + m4_prev[mid] * m5_prev[i] + m5_prev[mid]) % MOD

    results = []
    last_node = 0
    last_x = 0
    last_y = 0
    
    # Query processing O(Q log K)
    for query in data['queries']:
        u_enc = query['U']
        x_enc = query['X']
        y_enc = query['Y']
        k_enc = query['K']
        
        # Online Decryption
        u_actual = ((u_enc ^ last_node) % N) + 1
        x_actual = (x_enc ^ last_x) % MOD
        y_actual = (y_enc ^ last_y) % MOD
        k_actual = k_enc ^ (last_x ^ last_y)
        
        u = u_actual - 1
        x = x_actual
        y = y_actual
        K = k_actual
        
        j = 0
        while K > 0:
            if K & 1:
                # Simultaneous state update
                nx = (m0[j][u] * x + m1[j][u] * y + m2[j][u]) % MOD
                ny = (m3[j][u] * x + m4[j][u] * y + m5[j][u]) % MOD
                u = up[j][u]
                x = nx
                y = ny
            K >>= 1
            j += 1
            
        last_node = u + 1
        last_x = x
        last_y = y
        
        results.append({
            "final_node": last_node,
            "final_x": last_x,
            "final_y": last_y
        })
        
    print(json.dumps({"results": results}))

if __name__ == '__main__':
    solve()
```

## FILE: tests/generate_tests.py

```python
import json
import random

MOD = 10**9 + 7

def brute_force_oracle(N, nodes, U_actual, X_actual, Y_actual, K_actual):
    u = U_actual - 1
    x = X_actual
    y = Y_actual
    
    for _ in range(K_actual):
        node = nodes[u]
        nx = (node['A11'] * x + node['A12'] * y + node['B1']) % MOD
        ny = (node['A21'] * x + node['A22'] * y + node['B2']) % MOD
        u = node['P'] - 1
        x = nx
        y = ny
        
    return u + 1, x, y

def optimized_oracle(N, nodes, queries):
    MAX_BITS = 61
    up = [[0] * N for _ in range(MAX_BITS)]
    m0 = [[1] * N for _ in range(MAX_BITS)]
    m1 = [[0] * N for _ in range(MAX_BITS)]
    m2 = [[0] * N for _ in range(MAX_BITS)]
    m3 = [[0] * N for _ in range(MAX_BITS)]
    m4 = [[1] * N for _ in range(MAX_BITS)]
    m5 = [[0] * N for _ in range(MAX_BITS)]
    
    for i, node in enumerate(nodes):
        u = node['id'] - 1
        up[0][u] = node['P'] - 1
        m0[0][u] = node['A11'] % MOD
        m1[0][u] = node['A12'] % MOD
        m2[0][u] = node['B1'] % MOD
        m3[0][u] = node['A21'] % MOD
        m4[0][u] = node['A22'] % MOD
        m5[0][u] = node['B2'] % MOD
        
    for j in range(1, MAX_BITS):
        for i in range(N):
            mid = up[j-1][i]
            up[j][i] = up[j-1][mid]
            m0[j][i] = (m0[j-1][mid] * m0[j-1][i] + m1[j-1][mid] * m3[j-1][i]) % MOD
            m1[j][i] = (m0[j-1][mid] * m1[j-1][i] + m1[j-1][mid] * m4[j-1][i]) % MOD
            m2[j][i] = (m0[j-1][mid] * m2[j-1][i] + m1[j-1][mid] * m5[j-1][i] + m2[j-1][mid]) % MOD
            m3[j][i] = (m3[j-1][mid] * m0[j-1][i] + m4[j-1][mid] * m3[j-1][i]) % MOD
            m4[j][i] = (m3[j-1][mid] * m1[j-1][i] + m4[j-1][mid] * m4[j-1][i]) % MOD
            m5[j][i] = (m3[j-1][mid] * m2[j-1][i] + m4[j-1][mid] * m5[j-1][i] + m5[j-1][mid]) % MOD

    results = []
    last_node = 0
    last_x = 0
    last_y = 0
    encrypted_queries = []
    
    for q in queries:
        U_actual, X_actual, Y_actual, K_actual = q
        
        # Encrypt
        U_enc = (U_actual - 1) ^ last_node
        X_enc = X_actual ^ last_x
        Y_enc = Y_actual ^ last_y
        K_enc = K_actual ^ (last_x ^ last_y)
        
        encrypted_queries.append({
            "U": U_enc, "X": X_enc, "Y": Y_enc, "K": K_enc
        })
        
        # Solve
        u = U_actual - 1
        x = X_actual
        y = Y_actual
        K = K_actual
        j = 0
        while K > 0:
            if K & 1:
                nx = (m0[j][u] * x + m1[j][u] * y + m2[j][u]) % MOD
                ny = (m3[j][u] * x + m4[j][u] * y + m5[j][u]) % MOD
                u = up[j][u]
                x = nx
                y = ny
            K >>= 1
            j += 1
            
        last_node = u + 1
        last_x = x
        last_y = y
        results.append({"final_node": last_node, "final_x": last_x, "final_y": last_y})
        
    return encrypted_queries, {"results": results}

def generate_test_case(name, desc, N, Q, topology_type, max_K, is_small=False):
    nodes = []
    for i in range(1, N + 1):
        if topology_type == "bamboo":
            P = i + 1 if i < N else N
        elif topology_type == "cycle":
            P = i + 1 if i < N else 1
        elif topology_type == "jellyfish":
            if i <= N // 10:
                P = i + 1 if i < N // 10 else 1
            else:
                P = random.randint(1, i - 1)
        else:
            P = random.randint(1, N)
            
        nodes.append({
            "id": i, "P": P,
            "A11": random.randint(0, MOD - 1), "A12": random.randint(0, MOD - 1), "B1": random.randint(0, MOD - 1),
            "A21": random.randint(0, MOD - 1), "A22": random.randint(0, MOD - 1), "B2": random.randint(0, MOD - 1)
        })
        
    raw_queries = []
    for _ in range(Q):
        U = random.randint(1, N)
        X = random.randint(0, MOD - 1)
        Y = random.randint(0, MOD - 1)
        K = random.randint(1, max_K)
        raw_queries.append((U, X, Y, K))
        
    if is_small:
        # Differential Testing
        _, opt_res = optimized_oracle(N, nodes, raw_queries)
        for i, q in enumerate(raw_queries):
            bf_res = brute_force_oracle(N, nodes, q[0], q[1], q[2], q[3])
            opt_tuple = (opt_res["results"][i]["final_node"], opt_res["results"][i]["final_x"], opt_res["results"][i]["final_y"])
            assert bf_res == opt_tuple, f"Mismatch at query {i}: BF {bf_res} != OPT {opt_tuple}"
            
    enc_queries, output_json = optimized_oracle(N, nodes, raw_queries)
    input_json = {"N": N, "Q": Q, "nodes": nodes, "queries": enc_queries}
    
    return {
        "name": name,
        "description": desc,
        "input": input_json,
        "expected_output": output_json
    }

def main():
    random.seed(42)
    tests = []
    
    configs = [
        ("sample_1", "Primary validation sample case", 10, 10, "random", 10, True),
        ("min_case", "Absolute minimum constraints boundary", 2, 2, "random", 5, True),
        ("small_bamboo", "Small straight chain structure", 100, 100, "bamboo", 100, True),
        ("small_cycle", "Small pure cyclic permutation", 100, 100, "cycle", 100, True),
        ("small_jellyfish", "Small functional component combinations", 1000, 1000, "jellyfish", 1000, True),
        ("max_bamboo_few_queries", "Max node scale on long chains with low step count", 100000, 10, "bamboo", 10**18, False),
        ("max_cycle_few_queries", "Max node scale on giant components with extreme steps", 100000, 10, "cycle", 10**18, False),
        ("max_jellyfish_heavy", "Full stress operational envelope for custom topologies", 100000, 100000, "jellyfish", 10**18, False),
        ("max_random_heavy", "Arbitrary maximal scale configuration profiling", 100000, 100000, "random", 10**18, False),
        ("max_bamboo_heavy", "Max node chain with heavy streaming requests", 100000, 100000, "bamboo", 10**18, False),
        ("max_cycle_heavy", "Max node functional components under stress loads", 100000, 100000, "cycle", 10**18, False),
        ("unbalanced_jellyfish", "Asymmetric structural layout constraints profiling", 50000, 100000, "jellyfish", 10**18, False),
        ("unbalanced_random", "High query density over constrained graph configurations", 100000, 50000, "random", 10**18, False),
        ("identity_k_1", "Base step tracking boundaries verification", 100000, 100000, "bamboo", 1, False),
        ("identity_k_2", "Low bit depth boundary transition tracking", 100000, 100000, "cycle", 2, False)
    ]
    
    for name, desc, N, Q, topo, max_K, is_small in configs:
        tc = generate_test_case(name, desc, N, Q, topo, max_K, is_small)
        tests.append(tc)
        
    suite = {
        "io_mode": "json-stdio",
        "comparison": "exact",
        "float_tolerance": 0.0,
        "resource_limits": {
            "time_ms": 0,
            "memory_mb": 0
        },
        "tests": tests
    }
    
    import sys
    print(json.dumps(suite, indent=2))

if __name__ == "__main__":
    main()
```

## FILE: tests.json

```json
{
  "note": "Downstream linter: Run tests/generate_tests.py to populate full production vectors."
}
```
===== END PACKAGE 1 =====
