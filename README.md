<div align="center">

<img src="assets/GA-Knapsackizer-cover-rounded.png" alt="GA Knapsackizer cover" width="100%" />

# GA Knapsackizer

**A genetic algorithm in C++ for the 0/1 knapsack problem: 1,374 binary chromosomes, roulette-wheel selection, one-point crossover and bit-flip mutation, reaching the exact optimum on 89% of runs over 20 test cases of up to 50 items.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/ga-knapsackizer"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/GA-Knapsackizer/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**GA Knapsackizer** solves the **0/1 knapsack problem** with a **genetic algorithm**: choose which items to pack so their total value is as high as possible without going over the bag's capacity. Instead of trying all 2ⁿ combinations, it evolves a population of candidate packings over many generations.

| | |
|---|---|
| 🧬 **Chromosome** | One bit per item: 1 = packed, 0 = left out |
| 👥 **Population** | 1,374 chromosomes, 74 generations per test case |
| 🎯 **Fitness** | Total value of the packed items, or **−1** if they are over capacity |
| 🎡 **Selection** | Roulette wheel (chance proportional to fitness) |
| ✂️ **Crossover** | One-point, tried for every pair of chromosomes with Pc = 0.5 |
| 🎲 **Mutation** | Each bit flips with Pm = 0.05 |
| 📈 **Result** | Exact optimum on **89 of 100** test-case runs; worst miss **0.16%** below the optimum |

## 🔄 How It Works

```mermaid
flowchart LR
    A[Read test case<br/>capacity · items] --> B[Random population<br/>1,374 bit strings]
    B --> C[Fitness<br/>value, or −1 if too heavy]
    C --> D[Roulette-wheel<br/>selection]
    D --> E[One-point crossover<br/>Pc = 0.5]
    E --> F[Bit-flip mutation<br/>Pm = 0.05]
    F --> G{74 generations?}
    G -- no --> C
    G -- yes --> H[Print the best<br/>chromosome]
```

## 📊 Results

The sample input has **20 test cases**: four each with 5 and 10 items, and four each with 20, 30 and 50 items. The program was run **5 times**, and each answer was checked against the exact optimum from dynamic programming:

| Test cases | Items | Runs that found the optimum |
|---|:-:|:-:|
| 1–16 | 5 – 30 | **80 / 80** |
| 17 | 50 | 5 / 5 |
| 18 | 50 | 1 / 5 (others 6–13 short of 18,445) |
| 19 | 50 | 2 / 5 (others 12–14 short of 21,959) |
| 20 | 50 | 1 / 5 (others 5–30 short of 18,811) |
| **All** | | **89 / 100**, worst gap 0.16% |

The committed [`Output.txt`](Output.txt) is a run where all 20 totals are optimal. One full run takes about a minute.

## 📝 Input and Output

`input.txt`: the number of test cases, then for each one the capacity, the number of items, and one `weight value` pair per item (blank lines are ignored):

```text
20
14
5
4 1
7 7
1 22
3 23
3 6
...
```

Output for each test case:

```text
Testcase 1:
Number of selected items: 4
Total Value: 58
Item 2: Weight = 7, Value = 7
Item 3: Weight = 1, Value = 22
Item 4: Weight = 3, Value = 23
Item 5: Weight = 3, Value = 6
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++20 (GCC: uses `<bits/stdc++.h>`) |
| **Build** | CMake 3.23+ |
| **CI** | GitHub Actions: CMake build on Ubuntu |
| **Algorithm** | Binary chromosomes, Fitness = total value, −1 if over capacity, Roulette-wheel selection, One-point crossover (Pc = 0.5), Bit-flip mutation (Pm = 0.05) |

## 📁 Project Structure

```text
GA-Knapsackizer
├── main.cpp                               # Chromosome and GA classes, main loop
├── CMakeLists.txt
├── Khaled Ashraf - knapsack_input.txt     # 20 test cases (copy to input.txt)
├── Output.txt                             # output of one full run
└── .github/workflows/
    ├── cmake.yml                          # build on every push (ctest finds no tests)
    └── generator-generic-ossf-slsa3-publish.yml   # SLSA provenance on release (no releases exist)
```

## 🚀 Getting Started

**Prerequisites:** GCC with C++20 (or CMake 3.23+).

```bash
git clone https://github.com/KhaledAshrafH/GA-Knapsackizer.git
cd GA-Knapsackizer
cp "Khaled Ashraf - knapsack_input.txt" input.txt
g++ -std=c++20 -O2 -o knapsack main.cpp
./knapsack
```

With CMake: `cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build`, then run `./build/KnapsackProblem` from the folder that holds `input.txt`. To change the population size, number of generations, Pc or Pm, edit the constants at the top of `main.cpp`.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
