# mcrs-popularityBias

This repository provides the datasets used in the study on **popularity bias in multi-criteria recommender systems (MCRS)**.  
The datasets are organized to support reproducibility and further research in recommendation systems, particularly those focusing on multi-criteria ratings and popularity bias analysis.

---

## 📊 Datasets

This study utilizes two widely adopted multi-criteria datasets in the recommender systems literature:

- **Yahoo! Movies (YM)**
- **TripAdvisor (TA)**

Both datasets contain multi-criteria user evaluations as well as overall ratings.

---

### 🎬 Yahoo! Movies Dataset (YM)

The Yahoo! Movies dataset provides user ratings for movies based on **four criteria**:

- Acting  
- Story  
- Direction  
- Visuals  

In addition to individual criteria, users also provide an **overall rating** for each movie.

Two subsets of the Yahoo! Movies dataset are used in this repository:

#### 🔹 YM10
- Minimum of **10 ratings** per user and per item  
- Number of users: **1,827**  
- Number of items: **1,471**

#### 🔹 YM20
- Minimum of **20 ratings** per user and per item  
- Number of users: **429**  
- Number of items: **491**

The original Yahoo! Movies ratings are converted to a **1–5 rating scale**.  
The conversion is applied as follows:

- {13, 12, 11} → 5 stars  
- {10, 9, 8} → 4 stars  
- Remaining values → 1–3 stars accordingly

---

### 🏨 TripAdvisor Dataset (TA)

The TripAdvisor dataset consists of multi-criteria hotel reviews where each user has rated at least **three hotels**.

The dataset includes evaluations based on the following criteria:

- Value  
- Rooms  
- Location  
- Cleanliness  
- Entrance  
- Service  
- Operation  

In addition to these criteria, an **overall rating** on a 1–5 scale is provided.

Dataset statistics:

- Number of users: **1,346**  
- Number of items (hotels): **1,289**  
- Total ratings: **4,798**
