# 🧠 Memory Hierarchy Simulator

### Cache ⚡ → RAM 💾 → Secondary Memory (Disk) 🗄️

An interactive, browser-based simulator that shows how a CPU fetches data through the **memory hierarchy**: Cache, RAM and Secondary Memory. Watch every hit, miss, page fault and eviction happen live! 🚀

🔗 **Live Demo:** `https://akhil7167.github.io/memory-hierarchy-simulator/`

---

## 📖 About the Project

Modern computers use a hierarchy of memories: small and fast at the top, big and slow at the bottom. This project simulates that whole journey for every memory access, and measures how well the hierarchy performs.

```
        🖥️ CPU
         │
         ▼
   ⚡ CACHE (8 lines)      → 1 cycle
         │  miss
         ▼
   💾 RAM (16 frames)      → 100 cycles
         │  page fault
         ▼
   🗄️ DISK (64 blocks)     → 100,000 cycles
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎯 **Read / Write access** | Enter any address from 0 to 255 and perform a read or write |
| 🗺️ **Cache mapping** | Direct, 2-way, 4-way and Fully Associative |
| 🔄 **Replacement policies** | LRU (Least Recently Used) and FIFO (First In First Out) |
| 💥 **Page faults** | Missing blocks are loaded from disk into RAM |
| ✍️ **Write-back policy** | Dirty blocks are written back Cache → RAM → Disk on eviction |
| 🟢 **Valid and Dirty bits** | Shown live for every cache line |
| 📊 **Live statistics** | Cache hit rate, RAM hits, page faults, disk write-backs, AMAT |
| 🤖 **Auto-run patterns** | Sequential, Loop, Random and Thrashing access patterns |
| 📝 **Step-by-step log** | Every access explained: HIT, MISS, PAGE FAULT, eviction, cycles |

---

## 🕹️ How to Use

1. 🔢 Type an **address** (0–255) and click **Read** or **Write**.
2. ⚙️ Choose the **mapping** type and **replacement policy**.
3. 👀 Watch the **Cache**, **RAM** and **Disk** panels update.
4. 📜 Read the **Access log** to see exactly what happened.
5. ▶️ Try the **auto-run patterns** to see the memory behave under different workloads.

---

## 🔍 How It Works

1. **Address → Block:** every block holds 4 words, so `block = address / 4`.
2. **Cache lookup:** the block maps to a set (`block % number_of_sets`) and the lines of that set are checked. ✅ Hit means data is returned in 1 cycle.
3. **Cache miss:** RAM is checked next. 📗 A RAM hit loads the block into the cache.
4. **Page fault:** if RAM misses too, 💥 the block is brought from disk into a RAM frame (evicting a victim if RAM is full).
5. **Eviction:** the victim is chosen by LRU or FIFO. If it is dirty, it is written back to the next level first.

### ⏱️ Average Memory Access Time (AMAT)

```
AMAT = Total cycles spent / Total number of accesses
```

---

## 🧪 Try These Experiments

- 🔁 **Loop pattern** → very high cache hit rate (*temporal locality*).
- ➡️ **Sequential pattern** → one miss, then hits inside each block (*spatial locality*).
- 🎲 **Random pattern** → low hit rate and more page faults.
- 💣 **Thrashing pattern** → blocks fight for the same cache set, so hit rate collapses.
- 🔀 Switch **Direct → Fully Associative** and compare the hit rate!

---

## 🛠️ Tech Stack

- 🌐 HTML5
- 🎨 CSS3 (light and dark mode supported 🌗)
- ⚙️ Vanilla JavaScript (no libraries, no installation needed)

---

## 📁 Project Structure

```
📦 memory-hierarchy-simulator
 ┣ 📄 index.html   → the complete simulator
 ┗ 📄 README.md    → project documentation
```

---

## ▶️ Run Locally

```bash
git clone https://github.com/akhil7167/memory-hierarchy-simulator.git
cd memory-hierarchy-simulator
```

Then simply open `index.html` in any browser. 🎉

---

## 🔮 Future Improvements

- 🔹 Multi-level cache (L1, L2, L3)
- 🔹 More policies: LFU and Random
- 🔹 Configurable cache, RAM and block sizes
- 🔹 Virtual memory with page table and TLB
- 🔹 Export results as CSV or chart

---

## 👨‍💻 Author

**Akhil**
🎓 Uttaranchal University, B.Tech CSE
🐙 GitHub: [@akhil7167](https://github.com/akhil7167)

---

⭐ If you like this project, don't forget to give it a **star**! ⭐
