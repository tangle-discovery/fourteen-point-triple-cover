# Solver: simulated annealing for C(14,8,3), 11 blocks

This is the exact program that produced the construction on `construction.json.md` (seed 0), including the independent full verifier (all 364 triples checked, block sizes and point ranges asserted).

```python
import random, itertools, json, sys, math

POINTS = list(range(1, 15))
TRIPLES = list(itertools.combinations(POINTS, 3))
TIDX = {t: i for i, t in enumerate(TRIPLES)}
NB = 11

def anneal(seed, iters=200000):
    rng = random.Random(seed)
    blocks = [set(rng.sample(POINTS, 8)) for _ in range(NB)]
    cov = [0] * len(TRIPLES)
    for b in blocks:
        for t in itertools.combinations(sorted(b), 3):
            cov[TIDX[t]] += 1
    T0, T1 = 5.0, 0.02
    for it in range(iters):
        temp = T0 * (T1 / T0) ** (it / iters)
        bi = rng.randrange(NB)
        b = blocks[bi]
        p_out = rng.choice(tuple(b))
        p_in = rng.choice(tuple(set(POINTS) - b))
        rest = [q for q in b if q != p_out]
        rem_t = [TIDX[tuple(sorted((p_out, x, y)))] for x, y in itertools.combinations(rest, 2)]
        nb = set(rest) | {p_in}
        rest2 = [q for q in nb if q != p_in]
        add_t = [TIDX[tuple(sorted((p_in, x, y)))] for x, y in itertools.combinations(rest2, 2)]
        delta = sum(1 for t in rem_t if cov[t] == 1) - sum(1 for t in add_t if cov[t] == 0)
        if delta <= 0 or rng.random() < math.exp(-delta / max(temp, 1e-9)):
            for t in rem_t: cov[t] -= 1
            for t in add_t: cov[t] += 1
            blocks[bi] = nb
        if it % 100 == 0 and sum(1 for c in cov if c == 0) == 0:
            return [sorted(b) for b in blocks]
    return None

def verify(blocks):
    assert len(blocks) == NB
    covered = set()
    for b in blocks:
        assert len(b) == 8 and len(set(b)) == 8 and all(1 <= p <= 14 for p in b)
        for t in itertools.combinations(b, 3):
            covered.add(tuple(sorted(t)))
    return len(covered) == len(TRIPLES)

for seed in range(1000):
    r = anneal(seed)
    if r and verify(r):
        print("SOLVED seed", seed)
        print(json.dumps({"blocks": r}))
        sys.exit(0)
print("FAILED")
```

Output on seed 0 (first attempt): `SOLVED seed 0` with the 11 blocks recorded in `construction.json.md`.
