# KCLS Room Monitor Report
*Generated: 2026-12-12 UTC*

## Dataset Summary
| Metric | Value |
|--------|-------|
| Total records | 85,291 |
| Date range | 2026-03-22 to 2027-01-08 |
| Libraries | bellevue, issaquah, kingsgate, redmond, sammamish, woodinville |
| Missing `created` (affects lead time) | 4,823 (6%) |

## Booking Volume by Day of Week
| Day | Bookings |
|-----|---------|
| Monday | 14,122 |
| Tuesday | 16,933 |
| Wednesday | 14,201 |
| Thursday | 6,107 |
| Friday | 14,003 |
| Saturday | 9,904 |
| Sunday | 10,021 |

## Booking Volume by Hour (All Libraries)
| Hour | Bookings |
|------|---------|
| 10am | 6,504 |
| 11am | 11,262 |
| 12pm | 11,211 |
| 1pm | 11,187 |
| 2pm | 10,952 |
| 3pm | 10,886 |
| 4pm | 11,300 |
| 5pm | 7,334 |
| 6pm | 3,049 |
| 7pm | 1,606 |

## Booking Lead Times
*How far in advance meeting rooms are reserved, inferred from first-seen date.*

> **Methodology:** `lead_days = booking_date − first_seen_date`. For bookings caught fresh (source=`grid_inferred`), first_seen ≈ creation date (accurate to ~12 hours). For the initial batch (source=`grid`), first_seen is a lower bound — true lead times may be longer.

| Library | Median days | p25 | p75 | p90 | % same-day | N (direct / lower-bound) |
|---------|------------|-----|-----|-----|------------|--------------------------|
| bellevue | 28.0 | 28.0 | 28.0 | 28.0 | 0.0% | 62547 (58845 / 3702) |
| issaquah | 28.0 | 8.0 | 28.0 | 28.0 | 15.3% | 522 (490 / 32) |
| kingsgate | 28.0 | 9.0 | 28.0 | 28.0 | 18.2% | 539 (510 / 29) |
| redmond | 28.0 | 28.0 | 28.0 | 28.0 | 1.0% | 14328 (13476 / 852) |
| sammamish | 7.0 | 7.0 | 7.0 | 7.0 | 1.6% | 6911 (6733 / 178) |
| woodinville | 28.0 | 6.0 | 28.0 | 28.0 | 19.4% | 444 (414 / 30) |

*85,291 bookings total — 80,468 fresh-caught (accurate), 4,823 initial batch (lower bounds). Accuracy improves as the dataset matures.*

## Day × Hour Heatmap (Booking Counts)
| Day | 10am | 11am | 12pm | 1pm | 2pm | 3pm | 4pm | 5pm | 6pm | 7pm |
|-----|----|----|----|----|----|----|----|----|----|----|
| Monday | 1868 | 1359 | 1554 | 2089 | 2041 | 2052 | 2106 | 1053 | 0 | 0 |
| Tuesday | 805 | 1805 | 2232 | 2032 | 2036 | 2008 | 1908 | 1663 | 1603 | 841 |
| Wednesday | 617 | 1716 | 1875 | 1558 | 1587 | 1557 | 1642 | 1438 | 1446 | 765 |
| Thursday | 1038 | 545 | 726 | 789 | 800 | 836 | 903 | 470 | 0 | 0 |
| Friday | 2176 | 1717 | 1792 | 1809 | 1829 | 1865 | 1841 | 974 | 0 | 0 |
| Saturday | 0 | 1996 | 1500 | 1403 | 1337 | 1247 | 1479 | 942 | 0 | 0 |
| Sunday | 0 | 2124 | 1532 | 1507 | 1322 | 1321 | 1421 | 794 | 0 | 0 |

## Saturday Availability Windows
*Based on 40 Saturdays observed (2026-03-28 to 2027-01-02):*

### Redmond
**East Meeting Room 1**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 92% | ⚠️ Usually taken |
| 12pm | 92% | ⚠️ Usually taken |
| 1pm | 92% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 92% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 98% | ⚠️ Usually taken |

**East Meeting Room 2**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 92% | ⚠️ Usually taken |
| 12pm | 92% | ⚠️ Usually taken |
| 1pm | 92% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 92% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 98% | ⚠️ Usually taken |

**Conference Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 92% | ⚠️ Usually taken |
| 12pm | 92% | ⚠️ Usually taken |
| 1pm | 92% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 92% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 98% | ⚠️ Usually taken |

**Typical lead time at Redmond:** median 28.0 days, p90 28.0 days

### Sammamish
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 75% | ⚠️ Usually taken |
| 12pm | 70% | 🟡 Moderate demand |
| 1pm | 65% | 🟡 Moderate demand |
| 2pm | 40% | 🟡 Moderate demand |
| 3pm | 38% | 🟡 Moderate demand |
| 4pm | 75% | ⚠️ Usually taken |
| 5pm | 80% | ⚠️ Usually taken |

**Sunset Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 92% | ⚠️ Usually taken |
| 12pm | 92% | ⚠️ Usually taken |
| 1pm | 92% | ⚠️ Usually taken |
| 2pm | 92% | ⚠️ Usually taken |
| 3pm | 92% | ⚠️ Usually taken |
| 4pm | 92% | ⚠️ Usually taken |
| 5pm | 92% | ⚠️ Usually taken |

**Typical lead time at Sammamish:** median 7.0 days, p90 7.0 days

### Woodinville
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 60% | 🟡 Moderate demand |
| 12pm | 28% | ✅ Often available |
| 1pm | 25% | ✅ Often available |
| 2pm | 25% | ✅ Often available |
| 3pm | 30% | 🟡 Moderate demand |
| 4pm | 40% | 🟡 Moderate demand |
| 5pm | 80% | ⚠️ Usually taken |

**Typical lead time at Woodinville:** median 28.0 days, p90 28.0 days

### Kingsgate
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 70% | 🟡 Moderate demand |
| 12pm | 60% | 🟡 Moderate demand |
| 1pm | 20% | ✅ Often available |
| 2pm | 42% | 🟡 Moderate demand |
| 3pm | 48% | 🟡 Moderate demand |
| 4pm | 55% | 🟡 Moderate demand |
| 5pm | 82% | ⚠️ Usually taken |

**Typical lead time at Kingsgate:** median 28.0 days, p90 28.0 days

### Issaquah
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 68% | 🟡 Moderate demand |
| 12pm | 68% | 🟡 Moderate demand |
| 1pm | 55% | 🟡 Moderate demand |
| 2pm | 45% | 🟡 Moderate demand |
| 3pm | 45% | 🟡 Moderate demand |
| 4pm | 57% | 🟡 Moderate demand |
| 5pm | 60% | 🟡 Moderate demand |

**Typical lead time at Issaquah:** median 28.0 days, p90 28.0 days

### Bellevue
**Meeting Room 1**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 100% | ⚠️ Usually taken |
| 12pm | 100% | ⚠️ Usually taken |
| 1pm | 100% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 98% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 100% | ⚠️ Usually taken |

**Meeting Room 2**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 100% | ⚠️ Usually taken |
| 12pm | 100% | ⚠️ Usually taken |
| 1pm | 100% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 98% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 100% | ⚠️ Usually taken |

**Meeting Room 3**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 100% | ⚠️ Usually taken |
| 12pm | 100% | ⚠️ Usually taken |
| 1pm | 100% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 98% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 100% | ⚠️ Usually taken |

**Meeting Room 4**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 100% | ⚠️ Usually taken |
| 12pm | 100% | ⚠️ Usually taken |
| 1pm | 100% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 98% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 100% | ⚠️ Usually taken |

**Meeting Room 5**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 100% | ⚠️ Usually taken |
| 12pm | 100% | ⚠️ Usually taken |
| 1pm | 100% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 98% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 100% | ⚠️ Usually taken |

**Typical lead time at Bellevue:** median 28.0 days, p90 28.0 days


## Booking Frequency by Library
| Library | Bookings |
|---------|---------|
| bellevue | 62,547 |
| redmond | 14,328 |
| sammamish | 6,911 |
| kingsgate | 539 |
| issaquah | 522 |
| woodinville | 444 |

## Data Quality Notes
- Total records: 85,291
- Records missing `created` timestamp: 4,823
- Lead time coverage: 100% of records have lead time data (direct or inferred)
- Fresh-caught bookings (lead time accurate ±12h): 80,468
- Initial-batch bookings (lead time is lower bound — true lead may be longer): 4,823
- Data maturity: 94% fresh — grows toward 100% as initial batch ages out
