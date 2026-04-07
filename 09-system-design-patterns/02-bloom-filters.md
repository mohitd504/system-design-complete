# Bloom Filters

## What Is a Bloom Filter?

A Bloom filter is a **space-efficient probabilistic data structure** that is used to test whether an element is a member of a set. It can tell you:

- "**Definitely NOT in the set**" (100% accurate)
- "**Possibly in the set**" (with a small false positive rate)

It **never produces false negatives** but can produce **false positives**.

```
Bloom Filter answers:
  "Is user:123 in the set?"

  Answer: "NO"  → User is DEFINITELY not in the set (100% certain)
  Answer: "YES" → User is PROBABLY in the set (1% false positive rate)
```

---

## How It Works

A Bloom filter is a **bit array** of m bits, initially all 0. It uses k independent hash functions.

### Inserting an Element

Run the element through k hash functions. Set those k bits to 1.

```
Insert "alice@example.com":
  hash1("alice") = 3  → set bit 3 = 1
  hash2("alice") = 7  → set bit 7 = 1
  hash3("alice") = 12 → set bit 12 = 1

Bit array: 0 0 0 1 0 0 0 1 0 0 0 0 1 0 0 0
                 ^       ^           ^
                 3       7           12
```

### Checking Membership

Run the element through the same k hash functions. If ALL k bits are 1, the element is **probably** in the set. If ANY bit is 0, the element is **definitely NOT** in the set.

```
Check "bob@example.com":
  hash1("bob") = 3  → bit 3 = 1 ✓
  hash2("bob") = 5  → bit 5 = 0 ✗ ← DEFINITELY NOT IN SET

Check "carol@example.com":
  hash1("carol") = 3  → bit 3 = 1 ✓
  hash2("carol") = 7  → bit 7 = 1 ✓
  hash3("carol") = 12 → bit 12 = 1 ✓ → PROBABLY IN SET (but carol was never inserted!)
  → FALSE POSITIVE!
```

False positives occur when the bits set by DIFFERENT elements happen to cover the queried element's positions.

---

## False Positive Rate

The false positive rate depends on:
- **m** = number of bits
- **n** = number of elements inserted
- **k** = number of hash functions

Optimal k = (m/n) × ln(2)

Approximate false positive rate:
```
p ≈ (1 - e^(-kn/m))^k

Example:
  1 million elements, 10 MB filter (10M bits), k=7 hash functions:
  p ≈ 0.0082 (0.82% false positive rate)

  Memory for a hash set (pointer-based): ~50 bytes × 1M = 50 MB
  Memory for bloom filter: 10 MB (5x smaller)
```

---

## Bloom Filter Properties

| Property | Value |
|---------|-------|
| False negatives | ❌ Never (element always sets its bits) |
| False positives | ✅ Possible (at configurable rate) |
| Deletion | ❌ Not supported (standard) |
| Space efficiency | Very high (bits, not bytes) |
| Time complexity | O(k) per insert and lookup |

**Deletion is not supported** in standard bloom filters because clearing a bit might remove a bit set by another element. Use **Counting Bloom Filters** (store counts instead of bits) if deletion is needed.

---

## Real-World Use Cases

### 1. Web Crawlers — Avoiding Duplicate URLs
```
Crawled 10 billion URLs.
New URL arrives: "https://example.com/page"
Before fetching: Check bloom filter → "Probably already crawled" → Skip
If definitely not crawled → Fetch and add to bloom filter

Saves massive amounts of bandwidth.
(Google, Bing use this)
```

### 2. Databases — Reducing Disk Reads
Cassandra and LevelDB/RocksDB use bloom filters to avoid unnecessary disk reads.

```
Query: "Does user:999999 exist?"
Step 1: Check bloom filter (in memory)
  → "DEFINITELY NOT" → don't read disk ✅ (save 1 disk read)
  → "PROBABLY YES"   → read SSTable from disk

Result: 90%+ of "key not found" queries never touch disk.
```

### 3. Spam Detection
```
Is this email address in our known-spam list?
  → "DEFINITELY NOT spam" → allow
  → "PROBABLY spam" → quarantine or extra verification
```

### 4. Password Security
Checking if a password has been breached (HaveIBeenPwned style).

### 5. CDN / Cache
Check if a URL is cached before doing a cache lookup.

### 6. Database Joins
Before computing an expensive join, filter out rows that definitely don't have matching keys in the other table.

---

## Bloom Filter in Practice: Cassandra

```
Cassandra file system:
  data-0001.db (SSTable): contains rows with keys from X to Y
  data-0001.bloom: Bloom filter for all keys in data-0001.db

Query for key K:
  1. For each SSTable, check its bloom filter (in memory)
  2. If "DEFINITELY NOT" → skip this SSTable (save disk read)
  3. If "PROBABLY YES" → read SSTable from disk

With bloom filter: only ~1% of "not found" queries read disk
Without bloom filter: every "not found" query reads every SSTable
```

Cassandra's bloom filter typically uses 10 bits per element, giving ~1% false positive rate.

---

## Cuckoo Filter: A Modern Alternative

A more recent data structure that supports deletion and has better lookup performance:
- Supports deletion (unlike standard Bloom filter)
- ~20% less memory than Bloom filter for same false positive rate
- Better cache efficiency (fingerprints stored compactly)

```
Insert: compute fingerprint, try to place in two candidate buckets
Lookup: check two candidate buckets for fingerprint
Delete: find and remove the fingerprint
```

---

## Building a Bloom Filter

```python
import hashlib
import math

class BloomFilter:
    def __init__(self, capacity, error_rate=0.01):
        """
        capacity: expected number of elements
        error_rate: desired false positive rate (0.01 = 1%)
        """
        # Calculate optimal size and number of hash functions
        self.m = math.ceil(-capacity * math.log(error_rate) / (math.log(2) ** 2))
        self.k = round((self.m / capacity) * math.log(2))
        self.bits = bytearray(math.ceil(self.m / 8))

    def _hashes(self, item):
        """Generate k hash positions for item"""
        item = item.encode() if isinstance(item, str) else item
        for i in range(self.k):
            digest = hashlib.sha256(item + i.to_bytes(2, 'big')).hexdigest()
            yield int(digest, 16) % self.m

    def add(self, item):
        for pos in self._hashes(item):
            self.bits[pos // 8] |= 1 << (pos % 8)

    def __contains__(self, item):
        return all(
            self.bits[pos // 8] & (1 << (pos % 8))
            for pos in self._hashes(item)
        )

# Usage:
bf = BloomFilter(capacity=1_000_000, error_rate=0.01)

bf.add("user:alice")
bf.add("user:bob")
bf.add("user:carol")

print("user:alice" in bf)    # True (definitely added)
print("user:david" in bf)    # False (definitely not added... probably)
print("user:carol" in bf)    # True
```

---

## Key Takeaways

1. **Bloom filters answer "definitely not" or "probably yes"** — no false negatives, only false positives
2. **Space-efficient**: Represent millions of elements in kilobytes (uses bits, not bytes per element)
3. **Common use cases**: Duplicate URL detection, database disk-read avoidance, cache pre-check
4. **Tune the false positive rate** by adjusting m (bits) and k (hash functions)
5. **Standard bloom filters don't support deletion** — use Counting Bloom Filter or Cuckoo Filter if needed
