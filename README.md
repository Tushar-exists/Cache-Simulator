<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
    <img src="assets/readme/hero-light.svg" alt="Cache Simulator: see why a memory access hits or misses" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-16181d?style=flat-square" alt="C++">
</p>

<p align="center">Sends a million memory accesses through a simulated cache, then tells you what hit and why the rest missed.</p>

| Choose | Options |
|---|---|
| **Mapping** | Direct, set associative (2, 4, 8 or 16 ways), fully associative |
| **Replacement** | LRU, LFU, FIFO or random, for fully associative |
| **Block size** | 4 to 128 bytes |
| **Cache size** | 1 to 64 KB |

It reports hits, and compulsory, capacity and conflict misses.

<details>
<summary><b>Run it locally</b></summary>

<br>

It asks for each setting when it starts.

```bash
git clone https://github.com/Tushar-exists/Cache-Simulator.git
cd Cache-Simulator
g++ -O2 cache.cpp -o cache
./cache
```

</details>

---

<p align="center"><sub>Built by <a href="https://github.com/Tushar-exists">Tushar Kumar Bhushan</a></sub></p>
