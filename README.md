# 從古典神話到現代觀星的星空圖鑑 (From Classical Mythology to Modern Stargazing)

## About Me
I am a freshman learning how Python (`pandas`, `matplotlib`, and `skyfield`) can be used to explore astronomical datasets, connecting my high school independent study on classical constellation mythology and night-sky photography with quantitative data analysis.

## My Question
1. **Mythology & Seasonal Stargazing:** How do Greco-Roman constellation myths (specifically the **Cassiopeia Family** in the autumn sky) correspond to modern observable star data such as apparent magnitude and distance?
2. **Stargazing & Myth-Busting:** How can we combine star-chart data and ephemeris calculations with real-world observation to identify constellations under light pollution and debunk common astronomical rumors like the **"Seven-Planet Alignment (七星連珠)"**?

---

## Classical Mythology: The Cassiopeia Family (仙后座家族神話)
In Greek mythology, the autumn constellations form an interconnected royal drama across the northern and equatorial sky:
* **Cassiopeia (仙后座 — The Queen) & Cepheus (仙王座 — The King):** Queen Cassiopeia of Ethiopia boasted that she and her daughter were more beautiful than the sea nymphs (Nereids), angering the sea god Poseidon.
* **Cetus (鯨魚座 — The Sea Monster) & Andromeda (仙女座 — The Princess):** Poseidon sent the sea monster Cetus to ravage the kingdom. To save her people, Princess Andromeda was chained to a coastal rock as a sacrifice.
* **Perseus (英仙座 — The Hero) & Pegasus (飛馬座 — The Winged Horse):** Having just slain the Gorgon Medusa, the hero Perseus arrived on the winged horse Pegasus (whose stars form the famous **Autumn Square / 秋季四邊形**), turned Cetus to stone using Medusa's head, and rescued Andromeda.

![Cassiopeia Family Star Map](images/cassiopeia_star_map.jpg)

---

## My Datasets
Two practice datasets created in `data/` for learning Python data analysis, plus dynamic ephemeris calculations via `skyfield`:
1. **`data/cassiopeia_family.csv`**: Contains the 6 constellations of the Cassiopeia family, their mythological roles, brightest stars, apparent magnitudes, distances (light-years), and peak viewing months.
2. **`data/planetary_alignment_20250228.csv`**: Contains the ecliptic longitudes, apparent magnitudes, and naked-eye visibility of the 7 planets on the night of February 28, 2025.

## Python Tools
* Python 3
* `pandas`
* `matplotlib`
* `skyfield` (JPL `de421.bsp` ephemeris for computing planetary positions on any given date)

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

### Interactive Extension: Query Any Date's Solar System Ecliptic Positions
Using `skyfield` and JPL's `de421.bsp` ephemeris in the Colab notebook, users can enter any date (e.g., `2008-06-23`, `2025-02-28`, or `2040-09-09`) to automatically compute the geocentric ecliptic longitudes of all seven major planets, calculate their minimum angular span, and generate a polar star-chart distribution plot.

---

## Code I Can Explain

### 1. Read a CSV file
```python
cas = pd.read_csv("cassiopeia_family.csv")
```
This reads the Cassiopeia family dataset from a CSV file and stores it in a `pandas` DataFrame named `cas`.

### 2. Calculate summary statistics and angular span
```python
mean_mag = round(cas["Magnitude"].mean(), 2)
angular_span = (360 - 354) + 102
```
`cas["Magnitude"].mean()` computes the average apparent magnitude of the family's brightest stars (`2.17`), while `(360 - 354) + 102` calculates the true angular separation (`108°`) across the 0°/360° ecliptic boundary between Saturn and Mars.

### 3. Make a scatter plot with inverted Y-axis
```python
plt.scatter(cas["Distance_ly"], cas["Magnitude"], s=95, color="navy")
plt.gca().invert_yaxis()
```
This plots stellar distance on the x-axis against apparent magnitude on the y-axis, and inverts the y-axis so brighter stars (lower magnitude numbers) appear higher on the chart.

### 4. Compute planetary ecliptic longitude for any input date
```python
astrometric = earth.at(t).observe(eph[body_key])
lat, lon, distance = astrometric.ecliptic_latlon()
```
Using `skyfield`, this observes each planet from Earth at the user-entered UTC date `t` and extracts its geocentric ecliptic longitude (`lon.degrees % 360`) to plot on a polar chart.
![2040 Five-Planet Alignment: Planetary Ecliptic Longitude Distribution](images/star_chart_20400909.png)

---

## How I Used GenAI
I used GenAI to help structure my high school independent study notes into clean CSV datasets, troubleshoot why `matplotlib` displayed missing-glyph warnings for Chinese characters, verify how to invert the y-axis for astronomical magnitude plots, and build an interactive `skyfield` ephemeris query cell for arbitrary dates. I reviewed and ran every block of code myself to make sure I can explain its logic clearly.

## What I Learned
I learned how to translate qualitative astronomical observations and classical mythology into structured CSV datasets, compute summary statistics in `pandas`, create clear visualizations in `matplotlib`, use `skyfield` ephemeris data to query planetary positions for any date, and organize a reproducible GitHub repository.

## Notebook
* [Open the Jupyter notebook](notebook/期末報告.ipynb)

## My Colab Notebook
The submitted notebook is available here:
* [Open My Colab Notebook](https://colab.research.google.com/drive/1CYgExa-WWL0igpmkZJr3u7exEyar-edt?usp=sharing)

*(Note: Ensure Google Drive sharing is set to **Anyone with the link → Viewer**.)*

## Project Demonstration Video
* `video/project_demo.mp4` — Screen recording walking through the GitHub README, running the Colab notebook (including testing the custom date planetary calculator), explaining both figures, and explaining the code blocks.