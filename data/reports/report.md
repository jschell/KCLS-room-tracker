# KCLS Room Monitor Report
*Generated: 2026-12-18 UTC*

## Dataset Summary
| Metric | Value |
|--------|-------|
| Total records | 87,465 |
| Date range | 2026-03-22 to 2027-01-15 |
| Libraries | bellevue, issaquah, kingsgate, redmond, sammamish, woodinville |
| Missing `created` (affects lead time) | 4,823 (6%) |

## Booking Volume by Day of Week
| Day | Bookings |
|-----|---------|
| Monday | 14,482 |
| Tuesday | 17,397 |
| Wednesday | 14,623 |
| Thursday | 6,252 |
| Friday | 14,369 |
| Saturday | 10,129 |
| Sunday | 10,213 |

## Booking Volume by Hour (All Libraries)
| Hour | Bookings |
|------|---------|
| 10am | 6,750 |
| 11am | 11,556 |
| 12pm | 11,483 |
| 1pm | 11,442 |
| 2pm | 11,234 |
| 3pm | 11,146 |
| 4pm | 11,570 |
| 5pm | 7,516 |
| 6pm | 3,125 |
| 7pm | 1,643 |

## Booking Lead Times
*How far in advance meeting rooms are reserved, inferred from first-seen date.*

> **Methodology:** `lead_days = booking_date − first_seen_date`. For bookings caught fresh (source=`grid_inferred`), first_seen ≈ creation date (accurate to ~12 hours). For the initial batch (source=`grid`), first_seen is a lower bound — true lead times may be longer.

| Library | Median days | p25 | p75 | p90 | % same-day | N (direct / lower-bound) |
|---------|------------|-----|-----|-----|------------|--------------------------|
| bellevue | 28.0 | 28.0 | 28.0 | 28.0 | 0.0% | 64162 (60460 / 3702) |
| issaquah | 28.0 | 7.8 | 28.0 | 28.0 | 15.7% | 540 (508 / 32) |
| kingsgate | 28.0 | 9.0 | 28.0 | 28.0 | 18.4% | 555 (526 / 29) |
| redmond | 28.0 | 28.0 | 28.0 | 28.0 | 1.0% | 14664 (13812 / 852) |
| sammamish | 7.0 | 7.0 | 7.0 | 7.0 | 1.6% | 7088 (6910 / 178) |
| woodinville | 28.0 | 6.0 | 28.0 | 28.0 | 19.1% | 456 (426 / 30) |

*87,465 bookings total — 82,642 fresh-caught (accurate), 4,823 initial batch (lower bounds). Accuracy improves as the dataset matures.*

## Day × Hour Heatmap (Booking Counts)
| Day | 10am | 11am | 12pm | 1pm | 2pm | 3pm | 4pm | 5pm | 6pm | 7pm |
|-----|----|----|----|----|----|----|----|----|----|----|
| Monday | 1917 | 1395 | 1598 | 2139 | 2094 | 2102 | 2156 | 1081 | 0 | 0 |
| Tuesday | 874 | 1856 | 2279 | 2077 | 2088 | 2059 | 1956 | 1703 | 1644 | 861 |
| Wednesday | 673 | 1763 | 1921 | 1602 | 1638 | 1601 | 1688 | 1474 | 1481 | 782 |
| Thursday | 1059 | 555 | 740 | 809 | 824 | 859 | 925 | 481 | 0 | 0 |
| Friday | 2227 | 1758 | 1837 | 1856 | 1881 | 1917 | 1893 | 1000 | 0 | 0 |
| Saturday | 0 | 2056 | 1544 | 1423 | 1367 | 1267 | 1509 | 963 | 0 | 0 |
| Sunday | 0 | 2173 | 1564 | 1536 | 1342 | 1341 | 1443 | 814 | 0 | 0 |

## Saturday Availability Windows
*Based on 41 Saturdays observed (2026-03-28 to 2027-01-09):*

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
| 12pm | 71% | ⚠️ Usually taken |
| 1pm | 66% | 🟡 Moderate demand |
| 2pm | 39% | 🟡 Moderate demand |
| 3pm | 37% | 🟡 Moderate demand |
| 4pm | 76% | ⚠️ Usually taken |
| 5pm | 80% | ⚠️ Usually taken |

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
| 11am | 61% | 🟡 Moderate demand |
| 12pm | 27% | ✅ Often available |
| 1pm | 24% | ✅ Often available |
| 2pm | 24% | ✅ Often available |
| 3pm | 29% | ✅ Often available |
| 4pm | 39% | 🟡 Moderate demand |
| 5pm | 80% | ⚠️ Usually taken |

**Typical lead time at Woodinville:** median 28.0 days, p90 28.0 days

### Kingsgate
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 68% | 🟡 Moderate demand |
| 12pm | 59% | 🟡 Moderate demand |
| 1pm | 20% | ✅ Often available |
| 2pm | 41% | 🟡 Moderate demand |
| 3pm | 46% | 🟡 Moderate demand |
| 4pm | 54% | 🟡 Moderate demand |
| 5pm | 80% | ⚠️ Usually taken |

**Typical lead time at Kingsgate:** median 28.0 days, p90 28.0 days

### Issaquah
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 68% | 🟡 Moderate demand |
| 12pm | 66% | 🟡 Moderate demand |
| 1pm | 54% | 🟡 Moderate demand |
| 2pm | 44% | 🟡 Moderate demand |
| 3pm | 44% | 🟡 Moderate demand |
| 4pm | 56% | 🟡 Moderate demand |
| 5pm | 59% | 🟡 Moderate demand |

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
| bellevue | 64,162 |
| redmond | 14,664 |
| sammamish | 7,088 |
| kingsgate | 555 |
| issaquah | 540 |
| woodinville | 456 |

## Data Quality Notes
- Total records: 87,465
- Records missing `created` timestamp: 4,823
- Lead time coverage: 100% of records have lead time data (direct or inferred)
- Fresh-caught bookings (lead time accurate ±12h): 82,642
- Initial-batch bookings (lead time is lower bound — true lead may be longer): 4,823
- Data maturity: 94% fresh — grows toward 100% as initial batch ages out
