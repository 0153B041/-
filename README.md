# 期末作業
# 從古典神話到現代觀星的星空圖鑑 (From Classical Mythology to Modern Stargazing)

## About Me
I am a freshman learning how Python (`pandas` and `matplotlib`) can be used to explore astronomical datasets, connecting my high school independent study on classical constellation mythology and night-sky photography with quantitative data analysis.

## My Question
1. **Mythology & Seasonal Stargazing:** How do Greco-Roman constellation myths (specifically the **Cassiopeia Family** in the autumn sky) correspond to modern observable star data such as apparent magnitude and distance?
2. **Stargazing & Myth-Busting:** How can we combine star-chart data with real-world observation to identify constellations under light pollution and debunk common astronomical rumors like the **"Seven-Planet Alignment (七星連珠)"**?

---

## Classical Mythology: The Cassiopeia Family (仙后座家族神話)
In Greek mythology, the autumn constellations form an interconnected royal drama across the northern and equatorial sky:
* **Cassiopeia (仙后座 — The Queen) & Cepheus (仙王座 — The King):** Queen Cassiopeia of Ethiopia boasted that she and her daughter were more beautiful than the sea nymphs (Nereids), angering the sea god Poseidon.
* **Cetus (鯨魚座 — The Sea Monster) & Andromeda (仙女座 — The Princess):** Poseidon sent the sea monster Cetus to ravage the kingdom. To save her people, Princess Andromeda was chained to a coastal rock as a sacrifice.
* **Perseus (英仙座 — The Hero) & Pegasus (飛馬座 — The Winged Horse):** Having just slain the Gorgon Medusa, the hero Perseus arrived on the winged horse Pegasus (whose stars form the famous **Autumn Square / 秋季四邊形**), turned Cetus to stone using Medusa's head, and rescued Andromeda.
![Cassiopeia Family Star Map](images/cassiopeia_star_map.jpg)

---

## My Datasets
Two practice datasets created in `data/` for learning Python data analysis:
1. **`data/cassiopeia_family.csv`**: Contains the 6 constellations of the Cassiopeia family, their mythological roles, brightest stars, apparent magnitudes, distances (light-years), and peak viewing months.
2. **`data/planetary_alignment_20250228.csv`**: Contains the ecliptic longitudes, apparent magnitudes, and naked-eye visibility of the 7 planets on the night of February 28, 2025.

## Python Tools
* Python 3
* `pandas`
* `matplotlib`

---

## Results

### Figure 1. Cassiopeia Family: Distance vs. Apparent Magnitude
![Cassiopeia Family Scatter Plot](images/figure1_cassiopeia_stars.png)

In this dataset, the brightest stars of the Cassiopeia family have an average apparent magnitude of **2.17** (with Perseus's *Mirfak* being the brightest at 1.79 and Pegasus's *Enif* being the farthest at 670 light-years). Even when photographing the night sky with basic equipment under urban light pollution, these 2nd-magnitude stars remain bright enough to trace the iconic "W" shape of Cassiopeia and the Autumn Square after basic color adjustment.

### Figure 2. Myth-Busting the 2025/02/28 "Seven-Planet Alignment" (破解七星連珠謠言)
![Planetary Spread Plot](images/figure2_planetary_spread.png)

Viral social media posts claimed a rare "Seven-Planet Alignment (七星連珠)" would appear on February 28, 2025. However, astronomical data proves otherwise:
* **Wide Angular Span (~108°):** From Saturn (354°) in the west to Mars (102°) in the east, the planets span nearly **108°** (close to 120°) across the sky—far wider than the traditional definition of a planetary conjunction (within 30°).
* **Naked-Eye Visibility:** Uranus (mag 5.8) and Neptune (mag 7.8) are too faint to see without a telescope, leaving only five planets visible to the naked eye across a wide arc.

---

## Code I Can Explain

### 1. Read a CSV file
```python
cas = pd.read_csv("cassiopeia_family.csv")
