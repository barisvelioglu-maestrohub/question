# 🧪 XHub Challenge: Capture What Matters

## 📖 The Situation

We need you to build a small, **reliable data capture system** called **XHub**.
It will run in factories where machines constantly produce readings.

There are **two types of machines**:

1. **Pushy Machines** – Send their readings to XHub automatically and frequently.
2. **Quiet Machines** – Stay silent until XHub **polls** them for data.

The factory wants **only valuable data** — not noise.

### Filtering Rules

* **Duplicates**: If a machine sends the **exact same value again**, ignore it.
* **Small changes**: If the difference from the previous value is below a configured **threshold**, ignore it.
* **Meaningful changes**: If the difference meets/exceeds the threshold, **capture it**.

## ⚙️ The Requirements

### Core Functions

1. **Ingest data**

   * Receive data from Pushy Machines.
   * Poll Quiet Machines at a configurable interval.

2. **Filter data**

   * Apply duplicate and small-change filtering before saving.

3. **Store data**

   * The storage backend (Local file OR Remote database) must be **configurable** via a config file.
   * Ensure **no duplication** in storage.
   * Ensure **no data loss** — if saving fails, the data should be retried until it succeeds.

4. **Reliability**

   * Must handle unexpected failures (e.g., temporary DB outage).
   * Log events for debugging.

### Non-Functional

* Written in any language you are comfortable with.
* Self-contained and runnable without complex setup.
* Clear separation between:

  * **Data ingestion**
  * **Filtering**
  * **Storage**
* Easy to extend with new storage backends.

## 📐 System Overview

```text
                     +--------------------+
                     |   Pushy Machine    |
                     |  (Sends readings)  |
                     +---------+----------+
                               |
                               v
                            +------+
                            |      |
                            | XHub |
                            |      |
                            +------+
                               ^
                               |
      +----------------+       |
      | Quiet Machine  |-------+
      | (Must be polled)      
      +----------------+

                         +---------------------+
                         |    Config File      |
                         |  (Storage backend)  |
                         +---------------------+

                         +---------------------+
                         |   Storage Output    |
                         | File OR Database    |
                         +---------------------+
```

## 🎯 Your Task

1. **Implement XHub**:

   * Accept incoming readings from Pushy Machines.
   * Poll Quiet Machines on schedule.
   * Apply filtering (duplicate check + threshold filtering).
   * Store only meaningful changes in the configured backend.

2. **Simulate machines**:

   * One Pushy Machine sending random readings at random intervals.
   * One Quiet Machine that responds with random readings when polled.

3. **Demonstrate reliability**:

   * Show that duplicate/small changes are ignored.
   * Show that important changes are captured and saved.
   * Show that failed saves are retried until successful.

## ✅ Deliverables

* Working application (single binary, script, or containerized).
* Instructions to run locally (README).
* Example output/logs showing:

  * Pushy + Quiet Machine simulations.
  * Filtering in action.
  * Storage in chosen backend.
* Clear, maintainable code.

