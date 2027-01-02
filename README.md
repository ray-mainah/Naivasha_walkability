# Walkable access to services in Naivasha, Kenya

**Almost half of Naivasha's street junctions (283 of 583, 49%) have no mapped school, hospital, market or bank within an 800 m walk.** Measured in a straight line, it looks like only 16%. Straight-line distance makes the town seem far more walkable than its streets allow.

![Map of services within an 800 m walk in Naivasha](images/naivasha_walkability.png)

## Problem

Which parts of Naivasha can reach everyday services on foot, and how much does the answer depend on measuring distance along real streets?

## Results

![Straight-line and network scores side by side](images/distance_comparison.png)

| Method | Services | Mean score | Junctions with none |
|---|---|---|---|
| Straight line, points only (first version's method) | 6 | 1.49 | 62% |
| Straight line, all services | 13 | 3.16 | 16% |
| Network, points only | 6 | 0.85 | 72% |
| **Network, all services** | **13** | **1.62** | **49%** |

- With network distance, 68% of junctions score lower, and 189 drop to zero.
- 23% of junctions are within an 800 m walk of a mapped school, 18% of a hospital and 25% of a market.
- All 3 schools and both hospitals are mapped as polygons. The first version kept only points, so it counted four banks and two markets, and no schools or hospitals. Its map labelled them "Health facilities".

## Data

Streets, services and the town boundary come from **OpenStreetMap**, downloaded on 1 January 2027 and saved in `data/`. © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright).

## Method

1. Download the walking network and services (schools, hospitals, clinics, pharmacies, markets, banks) for Naivasha with OSMnx. No clinics or pharmacies were mapped.
2. Replace each polygon with a point inside it.
3. Join each service to its nearest junction, 23 to 72 m away.
4. For each junction, count the services within 800 m along the network, including the distance in step 3.
5. Repeat with straight-line distance and compare.

Coordinates are in WGS 84 / UTM zone 37S (EPSG:32737).

## How to run

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook naivasha_walkability.ipynb
```

The notebook uses the saved data. Delete the files in `data/` to download the latest OpenStreetMap data, which will change the results.

## Limitations

- Results depend on what is mapped. Three schools for the whole town suggests that OpenStreetMap is missing some.
- Services and streets outside the town boundary are not counted, so junctions near the edge may score too low.
- Large sites are reduced to one point inside them, not their entrance.
- Scores count junctions, not people, and ignore pavements, crossings, slope and safety.
- The comparison reruns the first version's method on current data, so its numbers differ slightly from the original map.

## Licence

The code is under the [MIT License](LICENSE). It does not cover third-party data: the OpenStreetMap data in `data/`, and data derived from it, stay under the Open Database License.
