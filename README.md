# AirCents ✈️💰

**AirCents** is a Python-based network routing engine designed to answer a critical question for budget-conscious travelers: *How can we algorithmically determine the absolute cheapest flight path between any two domestic US airports?* 

By prioritizing fare minimization over travel time, AirCents treats the US flight infrastructure as a directed weighted graph, proving that indirect routing can yield significant financial savings.

This project was developed as the Final Project for **ENEB 355: Algorithms in Python** (Spring 2026) at the University of Maryland.

## ✨ Features
* **Graph-Based Routing:** Uses a directed graph where nodes are airports, edges are direct flights, and weights are strict financial ticket costs.
* **O(log n) Data Verification:** Integrates a self-balancing Red-Black Binary Search Tree (BST) to instantly verify origin and destination IATA airport codes before heavy routing begins.
* **O((V+E) log V) Pathfinding:** Implements Dijkstra’s Algorithm using Python's `heapq` as a min-priority queue to continuously extract the cheapest cumulative fare.
* **Interactive Geographic Visualization:** Leverages hardcoded GPS coordinates and Plotly to render the optimal flight path and surrounding network density over an Albers USA projection map.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Data Processing:** `pandas`
* **Graph Theory:** `networkx`
* **Visualization:** `plotly`
* **Dataset:** 2023 US Department of Transportation Flight Routes and Fares (via Kaggle)

## 🚀 Setup and Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/AirCents.git
   cd AirCents
   ```
2. Install the required dependencies:
   ```bash
   pip install pandas networkx plotly
   ```
3. Download the dataset from Kaggle and place the CSV in the project root folder.
4. Run the Jupyter Notebook or Python script to launch the AirCents routing engine.

## 📊 Example Output
**Query:** Boston (BOS) -> Dallas (DFW)
* **Direct Flight:** Bypassed due to premium pricing.
* **AirCents Optimal Route:** BOS -> MDW (Chicago) -> DFW
* **Total Fare:** $223.00

*The engine automatically generates a Plotly map displaying the highlighted neon cyan path against the faded grey background of all available domestic routes.*

## 🔮 Future Work
* **Heuristic A* Search:** Transition from a single-variable weight (dollar cost) to a composite heuristic that balances financial savings with layover duration.
* **Dynamic Pricing:** Integrate live or date-sensitive flight APIs to account for seasonal and daily price fluctuations.
* **Global Expansion:** Incorporate international flight routes.

## 👨‍💻 Author
**Nima Sichani**  
Electrical and Computer Engineering  
University of Maryland, College Park
