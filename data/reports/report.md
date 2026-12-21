# KCLS Room Monitor Report
*Generated: 2026-12-21 UTC*

## Dataset Summary
| Metric | Value |
|--------|-------|
| Total records | 87,989 |
| Date range | 2026-03-22 to 2027-01-17 |
| Libraries | bellevue, issaquah, kingsgate, redmond, sammamish, woodinville |
| Missing `created` (affects lead time) | 4,823 (5%) |

## Booking Volume by Day of Week
| Day | Bookings |
|-----|---------|
| Monday | 14,515 |
| Tuesday | 17,398 |
| Wednesday | 14,623 |
| Thursday | 6,252 |
| Friday | 14,369 |
| Saturday | 10,361 |
| Sunday | 10,471 |

## Booking Volume by Hour (All Libraries)
| Hour | Bookings |
|------|---------|
| 10am | 6,755 |
| 11am | 11,673 |
| 12pm | 11,577 |
| 1pm | 11,506 |
| 2pm | 11,282 |
| 3pm | 11,208 |
| 4pm | 11,651 |
| 5pm | 7,569 |
| 6pm | 3,125 |
| 7pm | 1,643 |

## Booking Lead Times
*How far in advance meeting rooms are reserved, inferred from first-seen date.*

> **Methodology:** `lead_days = booking_date − first_seen_date`. For bookings caught fresh (source=`grid_inferred`), first_seen ≈ creation date (accurate to ~12 hours). For the initial batch (source=`grid`), first_seen is a lower bound — true lead times may be longer.

| Library | Median days | p25 | p75 | p90 | % same-day | N (direct / lower-bound) |
|---------|------------|-----|-----|-----|------------|--------------------------|
| bellevue | 28.0 | 28.0 | 28.0 | 28.0 | 0.0% | 64522 (60820 / 3702) |
| issaquah | 28.0 | 8.0 | 28.0 | 28.0 | 15.6% | 546 (514 / 32) |
| kingsgate | 28.0 | 9.2 | 28.0 | 28.0 | 18.3% | 558 (529 / 29) |
| redmond | 28.0 | 28.0 | 28.0 | 28.0 | 1.0% | 14733 (13881 / 852) |
| sammamish | 7.0 | 7.0 | 7.0 | 7.0 | 1.7% | 7172 (6994 / 178) |
| woodinville | 28.0 | 6.0 | 28.0 | 28.0 | 19.0% | 458 (428 / 30) |

*87,989 bookings total — 83,166 fresh-caught (accurate), 4,823 initial batch (lower bounds). Accuracy improves as the dataset matures.*

## Day × Hour Heatmap (Booking Counts)
| Day | 10am | 11am | 12pm | 1pm | 2pm | 3pm | 4pm | 5pm | 6pm | 7pm |
|-----|----|----|----|----|----|----|----|----|----|----|
| Monday | 1922 | 1399 | 1602 | 2143 | 2098 | 2107 | 2161 | 1083 | 0 | 0 |
| Tuesday | 874 | 1856 | 2279 | 2077 | 2088 | 2059 | 1956 | 1704 | 1644 | 861 |
| Wednesday | 673 | 1763 | 1921 | 1602 | 1638 | 1601 | 1688 | 1474 | 1481 | 782 |
| Thursday | 1059 | 555 | 740 | 809 | 824 | 859 | 925 | 481 | 0 | 0 |
| Friday | 2227 | 1758 | 1837 | 1856 | 1881 | 1917 | 1893 | 1000 | 0 | 0 |
| Saturday | 0 | 2108 | 1584 | 1463 | 1391 | 1288 | 1539 | 988 | 0 | 0 |
| Sunday | 0 | 2234 | 1614 | 1556 | 1362 | 1377 | 1489 | 839 | 0 | 0 |

## Saturday Availability Windows
*Based on 42 Saturdays observed (2026-03-28 to 2027-01-16):*

### Redmond
**East Meeting Room 1**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 93% | ⚠️ Usually taken |
| 12pm | 93% | ⚠️ Usually taken |
| 1pm | 93% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 93% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 98% | ⚠️ Usually taken |

**East Meeting Room 2**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 93% | ⚠️ Usually taken |
| 12pm | 93% | ⚠️ Usually taken |
| 1pm | 93% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 93% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 98% | ⚠️ Usually taken |

**Conference Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 93% | ⚠️ Usually taken |
| 12pm | 93% | ⚠️ Usually taken |
| 1pm | 93% | ⚠️ Usually taken |
| 2pm | 98% | ⚠️ Usually taken |
| 3pm | 93% | ⚠️ Usually taken |
| 4pm | 98% | ⚠️ Usually taken |
| 5pm | 98% | ⚠️ Usually taken |

**Typical lead time at Redmond:** median 28.0 days, p90 28.0 days

### Sammamish
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 76% | ⚠️ Usually taken |
| 12pm | 69% | 🟡 Moderate demand |
| 1pm | 64% | 🟡 Moderate demand |
| 2pm | 38% | 🟡 Moderate demand |
| 3pm | 36% | 🟡 Moderate demand |
| 4pm | 76% | ⚠️ Usually taken |
| 5pm | 81% | ⚠️ Usually taken |

**Sunset Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 93% | ⚠️ Usually taken |
| 12pm | 93% | ⚠️ Usually taken |
| 1pm | 93% | ⚠️ Usually taken |
| 2pm | 93% | ⚠️ Usually taken |
| 3pm | 93% | ⚠️ Usually taken |
| 4pm | 93% | ⚠️ Usually taken |
| 5pm | 93% | ⚠️ Usually taken |

**Typical lead time at Sammamish:** median 7.0 days, p90 7.0 days

### Woodinville
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 62% | 🟡 Moderate demand |
| 12pm | 26% | ✅ Often available |
| 1pm | 24% | ✅ Often available |
| 2pm | 24% | ✅ Often available |
| 3pm | 29% | ✅ Often available |
| 4pm | 38% | 🟡 Moderate demand |
| 5pm | 79% | ⚠️ Usually taken |

**Typical lead time at Woodinville:** median 28.0 days, p90 28.0 days

### Kingsgate
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 67% | 🟡 Moderate demand |
| 12pm | 57% | 🟡 Moderate demand |
| 1pm | 19% | ✅ Often available |
| 2pm | 40% | 🟡 Moderate demand |
| 3pm | 45% | 🟡 Moderate demand |
| 4pm | 55% | 🟡 Moderate demand |
| 5pm | 81% | ⚠️ Usually taken |

**Typical lead time at Kingsgate:** median 28.0 days, p90 28.0 days

### Issaquah
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 69% | 🟡 Moderate demand |
| 12pm | 67% | 🟡 Moderate demand |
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
| bellevue | 64,522 |
| redmond | 14,733 |
| sammamish | 7,172 |
| kingsgate | 558 |
| issaquah | 546 |
| woodinville | 458 |

## Data Quality Notes
- Total records: 87,989
- Records missing `created` timestamp: 4,823
- Lead time coverage: 100% of records have lead time data (direct or inferred)
- Fresh-caught bookings (lead time accurate ±12h): 83,166
- Initial-batch bookings (lead time is lower bound — true lead may be longer): 4,823
- Data maturity: 95% fresh — grows toward 100% as initial batch ages out
