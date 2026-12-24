# Bonus Mission: Call the Next Meeting (22 Feb – 2 Mar 2025)

## 1. Network Pattern & Cadence
- **Confirmed Network Taxis:** `9` and `339`
- **Primary Covert Meeting Signature:** Every **2 days** at **03:00 (Paris local time)** in **La Defense**, characterized by near-zero distance driven (`< 1.0 km`), extended stationary stops (`20–36 min`), and minimal crowd size (`n_stopped_in_zone_hr = 2`).
- **Next Projected Meeting After Test Period:** **2025-03-04 at 03:00 in La Defense**.

## 2. Test-Period Meeting Table & Evidence (22 Feb – 2 Mar)

| Date | Hour | Zone | Taxis Involved | Evidence (Stop Duration, Distance & Crowd) | Status | Key `row_id`(s) (`to_predict == 1`) |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **2025-02-22** | 03:00 | La Defense | `339` *(+ `9`)* | Taxi `339`: `km_driven = 0.75 km`, `longest_stop = 36.1 min`; matches exact 2-day 03:00 La Defense cadence | Cadence Match (`to_predict`) | `27166` |
| **2025-02-24** | 03:00 | La Defense | `339`, `9` | Both stopped simultaneously (`20.5 min` & `20.2 min`), only **2** stopped taxis in zone | Confirmed Both Observed | — |
| **2025-02-24** | 05:00 | Le Marais | `339`, `9` | Both stopped simultaneously (`20.4 min` & `22.6 min`), crowd size `5` *(secondary meet)* | Confirmed Both Observed | `30165` |
| **2025-02-26** | 03:00 | La Defense | `339`, `9` | Both stopped simultaneously (`22.1 min` & `23.2 min`), only **2** stopped taxis in zone | Confirmed Both Observed | — |
| **2025-02-28** | 03:00 | La Defense | `9` *(+ `339`)* | Taxi `9`: `km_driven = 0.99 km`, `longest_stop = 28.6 min`; matches exact 2-day 03:00 La Defense cadence | Cadence Match (`to_predict`) | `26893` |
| **2025-03-02** | 03:00 | La Defense | `339`, `9` | Taxi `339` at La Defense (`0.61 km`, `22.4 min` stop); Taxi `9` transits at `02:00` (`29.19 km` from Saint-Germain into `03:00`) | Cadence Match (`to_predict`) | `28576` *(meeting)*, `29581` *(02:00 approach)* |

## 3. Summary of Target `row_id`s & Model Predictions

| `row_id` | `taxi_id` | Timestamp | Zone | `km_driven` | `longest_stop_min` | Predicted `next_hour_km` | Role |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **27166** | `339` | 2025-02-22 03:00 | La Defense | 0.75 | 36.1 | 9.42 | 03:00 La Defense Meeting |
| **30165** | `339` | 2025-02-24 05:00 | Le Marais | 9.78 | 20.4 | 9.05 | 05:00 Le Marais Secondary Meeting |
| **26893** | `9` | 2025-02-28 03:00 | La Defense | 0.99 | 28.6 | 11.20 | 03:00 La Defense Meeting |
| **29581** | `9` | 2025-03-02 02:00 | Saint-Germain | 29.19 | 5.8 | 10.98 | Pre-Meeting Transit (`02:00 -> 03:00`) |
| **28576** | `339` | 2025-03-02 03:00 | La Defense | 0.61 | 22.4 | 10.46 | 03:00 La Defense Meeting |

# Bonus Mission: Call the Next Meeting

## 1. Where to Be, and When
- **Target Location:** **La Defense**
- **Target Date & Time:** **2025-03-04 at 03:00 (Paris local time)**
- **Suspects:** **Taxi `9`** and **Taxi `339`**
- **Rationale:** Across both the training and test periods, Taxis `9` and `339` meet on a strict **every-2-days cadence** at **03:00 in La Defense**, characterized by near-zero distance driven (`0.30–0.99 km`), prolonged stationary stops (`20.2–36.1 min`), and minimal crowd size. Following the March 2 meeting, the next rendezvous falls on **March 4 at 03:00 in La Defense**.

---

## 2. All Network Meetings in the Test Period (22 February – 2 March 2025)

| Date | Hour | Zone | Taxi IDs Involved | Evidence |
| :--- | :---: | :--- | :--- | :--- |
| **2025-02-22** | 03:00 | La Defense | `339` *(+ `9`)* | Taxi `339` (`row_id 27166`) is in La Defense at `03:00` with `km_driven = 0.75 km` and `longest_stop_min = 36.1 min`, matching the exact 2-day covert signature. |
| **2025-02-24** | 03:00 | La Defense | `339`, `9` | Both taxis observed simultaneously in La Defense (`row_id 28495` & `29348`): Taxi `339` (`0.30 km`, `20.5 min` stop) and Taxi `9` (`0.79 km`, `20.2 min` stop); only **2** stopped taxis in the zone. |
| **2025-02-26** | 03:00 | La Defense | `339`, `9` | Both taxis observed simultaneously in La Defense (`row_id 31525` & `27403`): Taxi `339` (`0.84 km`, `22.1 min` stop) and Taxi `9` (`0.75 km`, `23.2 min` stop); only **2** stopped taxis in the zone. |
| **2025-02-28** | 03:00 | La Defense | `9` *(+ `339`)* | Taxi `9` (`row_id 26893`) is in La Defense at `03:00` with `km_driven = 0.99 km` and `longest_stop_min = 28.6 min`, matching the exact 2-day covert signature. |
| **2025-03-02** | 03:00 | La Defense | `339`, `9` | Taxi `339` (`row_id 28576`) is stationary in La Defense at `03:00` (`0.61 km`, `22.4 min` stop), while Taxi `9` (`row_id 29581`) drives `29.19 km` from Saint-Germain during the `02:00` hour heading into the `03:00` window. |

*(Note: Taxi `317` stopped in La Defense at `03:00` on `2025-02-23` with `5.18 km` and a `12.2 min` stop; this is ruled out as routine off-cadence activity rather than part of the covert pair.)*

---

## 3. `to_predict = 1` Rows Whose Next Hour Is a Network Meeting

| `row_id` | `taxi_id` | Current Timestamp | Next Hour (Meeting) | Current Zone | Current `km_driven` | Predicted `next_hour_km` | Why |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| **29581** | `9` | 2025-03-02 02:00:00 | **2025-03-02 03:00:00** *(La Defense)* | Saint-Germain | 29.19 km | **10.98 km** | The ensemble predicts `10.98 km`—a sharp drop from Taxi `9`'s `29.19 km` transit hour at `02:00`—because the model combines the `next_hr_is_net_meeting_hr` covert-network indicator, typical late-night `03:00` demand decay, and shift fatigue. Because the `02:00` momentum (`29.19 km`, `5.8 min` stop) is high, the general-purpose ensemble hedges at `10.98 km`, though an active 20–30 minute stationary meeting in La Defense could pull the true distance even lower (toward `< 1 km`). |
