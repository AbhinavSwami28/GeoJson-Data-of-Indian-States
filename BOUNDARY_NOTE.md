# Important: Incorrect Jammu & Kashmir Boundaries

The current `Indian_States` GeoJSON file contains **incorrect boundaries** for Jammu and Kashmir:

1. **PoK (Pakistan-occupied Kashmir)** and **Gilgit-Baltistan** are missing from J&K
2. **Aksai Chin** is missing (illegally occupied by China, but legally part of India)
3. **Ladakh** is not separated as a Union Territory (post-2019 reorganization)
4. **Siachen Glacier** extent is incomplete

## Per India's Official Map

As per the **Survey of India** and the **Government of India**, the full extent of J&K includes:
- Latitude: 32.3°N to 37.1°N
- Longitude: 72.5°E to 80.3°E

The current data only covers up to ~35.5°N, missing the northern territories.

## Corrected Version

A corrected GeoJSON with proper boundaries is available at:
**https://github.com/AbhinavSwami28/india-official-geojson**

Using data from [india-in-data/kashmir](https://github.com/india-in-data/kashmir) which includes PoK, Siachen, and Aksai Chin.

## Legal Note

Displaying an incorrect map of India is an offence under Indian law. Maps must conform to Survey of India boundaries.
