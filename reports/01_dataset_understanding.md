# Dataset Understanding Report

**Project:** Graph-Enhanced ETA Prediction for Logistics Networks
**Phase:** 1 — Data Understanding
**Dataset:** `delivery_data.csv` (Delhivery logistics data)

---

## 1. What is this dataset?

This is operational data from Delhivery, India's largest integrated logistics
provider. Delhivery runs a **hub-and-spoke** network: a shipment travels from a
source facility, through one or more intermediate hubs, to its destination. Each
hop along that journey is called a **segment**.

- **Size:** 144,867 rows × 24 columns.
- **Granularity:** This is **segment-level** data, *not* trip-level. A single
  trip (identified by `trip_uuid`) is spread across **multiple rows** — one row
  per segment of the journey. This is the single most important structural fact
  about the dataset, and it shapes everything downstream (how the graph is built,
  how features are aggregated, and what we predict).

The core business problem: Delhivery's routing engine (OSRM) *predicts* delivery
time assuming clean traffic and shortest paths, but **actual** delivery time often
deviates. The dataset lets us measure that gap and find which facilities and
corridors cause it.

### How a trip breaks into segments

```mermaid
graph LR
    S["Source<br/>(source_center)"] -->|segment 1| A["Hub A"]
    A -->|segment 2| B["Hub B"]
    B -->|segment 3| D["Destination<br/>(destination_center)"]
```

Each arrow above is **one row** in the data. The same `trip_uuid` appears on every
row of the same journey.

---

## 2. Column groups

The 24 columns cluster into a few logical families.

### Identifiers — "which trip, which facility"
| Column | Meaning |
|---|---|
| `data` | Marks whether the row belongs to a training or test split (pre-split by the data publisher). |
| `trip_uuid` | Unique ID for a whole trip (shared across its segment rows). |
| `route_schedule_uuid` | ID of the scheduled route. |
| `source_center` | Facility code where the segment starts → **graph node**. |
| `destination_center` | Facility code where the segment ends → **graph node**. |

### Human-readable names
| Column | Meaning |
|---|---|
| `source_name` | Readable name of the source facility (has missing values). |
| `destination_name` | Readable name of the destination facility (has missing values). |

### Route & time information
| Column | Meaning |
|---|---|
| `route_type` | Carting vs FTL — drives the route-type decision task. |
| `trip_creation_time` | When the trip was created. |
| `od_start_time` / `od_end_time` | Origin-destination window start/end. |
| `cutoff_timestamp` | Cutoff (deadline) timestamp for the segment. |

### The core: actual vs predicted (the heart of the project)
| Column | Meaning |
|---|---|
| `actual_time` | How long the segment **really** took → **ML target**. |
| `osrm_time` | What the OSRM engine **predicted**. |
| `actual_distance_to_destination` | Real distance remaining. |
| `osrm_distance` | OSRM-estimated distance. |
| `factor` | The ratio of actual to predicted (the delay multiplier). |
| `start_scan_to_end_scan` | Elapsed time from first facility scan to last scan. |
| `is_cutoff` | Boolean flag relating to the cutoff window. |
| `cutoff_factor` | Numeric measure tied to the cutoff. |

### Segment-level versions of the core metrics
`segment_actual_time`, `segment_osrm_time`, `segment_osrm_distance`,
`segment_factor` — the per-hop versions of the metrics above.

### How the data becomes a graph

```mermaid
graph LR
    N1(["source_center<br/>= node"]) -->|"corridor = edge<br/>weight = actual/osrm delay"| N2(["destination_center<br/>= node"])
```

Facilities become **nodes**, the corridor between two facilities becomes an
**edge**, and the actual-vs-OSRM delay ratio becomes the **edge weight**.

---

## 3. Data quality issues found

### Issue 1 — All timestamps stored as text
`trip_creation_time`, `od_start_time`, `od_end_time`, and `cutoff_timestamp`
are stored as `str` (plain text), not as datetime objects. A date-as-text cannot
be used for date math — we can't compute durations (end − start) or extract parts
like hour-of-day or weekday. **Fix in Phase 2:** convert these to real datetime
types, which unlocks duration features and time-based features (peak hours,
weekday/weekend) needed later.

### Issue 2 — Missing values, only in the name columns
Only two columns have missing data:

| Column | Missing count | % of rows |
|---|---|---|
| `source_name` | 293 | ~0.20% |
| `destination_name` | 261 | ~0.18% |

Important: the corresponding **ID-code columns** (`source_center`,
`destination_center`) are fully populated. So even where a *name* is blank, the
facility's *identity* is never lost — the graph's node identity is safe.

<!-- CHART PLACEHOLDER 1 -->
<!-- In your notebook, plot missing values per column and save it:
       plt.savefig("figures/missing_values.png")
     Then embed it here: -->
![Missing values per column](figures/missing_values.png)

---

## 4. Route type distribution

The dataset is split between two route types, with FTL the clear majority:

| Route type | Count | Share |
|---|---|---|
| FTL | 99,660 | ~68.8% |
| Carting | 45,207 | ~31.2% |

This imbalance matters for the FTL-vs-Carting decision framework (any model must
account for the fact that FTL examples outnumber Carting ~2:1).

<!-- CHART PLACEHOLDER 2 -->
<!-- In your notebook, plot route_type counts and save it:
       df['route_type'].value_counts().plot(kind='bar')
       plt.savefig("figures/route_type_counts.png")
     Then embed it here: -->
![Route type counts](figures/route_type_counts.png)

---

## 5. Connection to the project goal

| Project need | Columns that serve it |
|---|---|
| Graph nodes (facilities) | `source_center`, `destination_center` |
| Graph edges (corridors) | source → destination pairs |
| Edge weights (delay) | `actual_time` vs `osrm_time`, `factor` |
| ML prediction target | `actual_time` |
| FTL vs Carting framework | `route_type` |
| Time-based features | the timestamp columns (after datetime conversion) |

---

## 6. Summary

- 144,867 segment-level rows describing hops in Delhivery's hub-and-spoke network.
- The actual-vs-OSRM time gap is the problem we exist to solve.
- Facilities → nodes, corridors → edges, delay ratio → edge weight.
- Two cleaning jobs identified for Phase 2: convert text timestamps to datetime,
  and decide how to handle the ~0.2% missing facility names.

*Next phase: data cleaning, starting with datetime conversion.*
