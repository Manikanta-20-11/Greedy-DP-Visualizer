# CCC Coding Skills - Algorithm Projects

This repository contains two web-based web applications developed for the Coding Skills (CCC) course. These projects practically demonstrate the application, strengths, and differences of the **Greedy Algorithm** and **Dynamic Programming (0/1 Knapsack)**.

Both projects are built strictly using **HTML, CSS, and Vanilla JavaScript**, with no external frameworks or backends, ensuring lightweight, lightning-fast performance.

---

## 🚀 Live Demos

*   **Project 1 (Greedy):** [Insert your GitHub Pages link to shopping-cart-optimizer here]
*   **Project 2 (Dynamic Programming):** [Insert your GitHub Pages link to study-scheduler here]

---

## 📁 Project 1: Smart Shopping Cart Optimizer
**Algorithm:** Greedy (Utility/Price Ratio Selection)

A tool designed to help users get the maximum value from a fixed shopping budget. 
*   **How it works:** The application calculates a value-ratio (Utility / Price) for a list of everyday items. The Greedy algorithm then sorts these items by their ratio in descending order and picks the "best bang for your buck" items sequentially until the budget runs out.
*   **Key Learning:** While incredibly fast $O(N \log N)$, the Greedy approach does not always guarantee the mathematically optimal combination, which is visually demonstrated in the app's UI.

## 📁 Project 2: Study Schedule Optimizer
**Algorithm:** Dynamic Programming - 0/1 Knapsack

A tool helping students pick the optimal set of subjects to study within a limited time constraint to maximize their exam marks.
*   **How it works:** This implements the classic 0/1 Knapsack problem. The DP algorithm builds a 2D matrix evaluating all possible combinations of study hours and marks. 
*   **Key Learning:** The application visually renders the full DP table and highlights the traceback path. It proves that while DP takes more computational time and space $O(N \times W)$, it guarantees the mathematically perfect optimal plan, often finding combinations the Greedy approach misses.

---

## 📊 Algorithm Comparison

| Property | Project 1 (Greedy) | Project 2 (Dynamic Programming) |
| :--- | :--- | :--- |
| **Problem Formulation** | Shopping within a budget limit | Studying within a time limit |
| **Approach** | Makes locally optimal choices at each step | Evaluates all combinations for global optimality |
| **Time Complexity** | $O(N \log N)$ | $O(N \times W)$ |
| **Space Complexity** | $O(N)$ | $O(N \times W)$ |
| **Result Guarantee** | Near-optimal (Fast approximation) | Always mathematically optimal |
| **Best Used When** | Speed is critical, approximation is acceptable | Exact optimal answer is strictly required |

---

## 📂 Repository Structure
```text
├── DP_Visualizer/
│   ├── index.html
│   ├── style.css
│   ├── dp.js
│   └── app.js
├── Greedy_Visualizer/
│   ├── index.html
│   ├── style.css
│   ├── data.js
│   ├── greedy.js
│   └── app.js
└── README.md

```
## 💻 How to Run Locally
Because these projects use pure Vanilla JavaScript, no Node.js or build steps are required.

Clone this repository to your local machine.

Navigate to either the shopping-cart-optimizer or study-scheduler directory.

Simply double-click the index.html file to open it directly in any modern web browser.

## 🌐 Deployment Note
This repository is designed to be deployed via GitHub Pages. To view the live sites, ensure GitHub Pages is enabled in your repository settings and pointing to the main branch.

## 👨‍💻 Author

B.T.V.Manikanta

@SRM University

## For Cloning

* **Github Clone Link: https://github.com/Manikanta-20-11/Greedy-DP-Visualizer.git**



***

