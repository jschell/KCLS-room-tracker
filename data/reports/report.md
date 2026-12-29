# KCLS Room Monitor Report
*Generated: 2026-12-29 UTC*

## Dataset Summary
| Metric | Value |
|--------|-------|
| Total records | 90,615 |
| Date range | 2026-03-22 to 2027-01-26 |
| Libraries | bellevue, issaquah, kingsgate, redmond, sammamish, woodinville |
| Missing `created` (affects lead time) | 4,823 (5%) |

## Booking Volume by Day of Week
| Day | Bookings |
|-----|---------|
| Monday | 14,859 |
| Tuesday | 18,307 |
| Wednesday | 15,036 |
| Thursday | 6,402 |
| Friday | 14,704 |
| Saturday | 10,648 |
| Sunday | 10,659 |

## Booking Volume by Hour (All Libraries)
| Hour | Bookings |
|------|---------|
| 10am | 7,069 |
| 11am | 12,004 |
| 12pm | 11,889 |
| 1pm | 11,809 |
| 2pm | 11,598 |
| 3pm | 11,522 |
| 4pm | 11,966 |
| 5pm | 7,802 |
| 6pm | 3,247 |
| 7pm | 1,709 |

## Booking Lead Times
*How far in advance meeting rooms are reserved, inferred from first-seen date.*

> **Methodology:** `lead_days = booking_date − first_seen_date`. For bookings caught fresh (source=`grid_inferred`), first_seen ≈ creation date (accurate to ~12 hours). For the initial batch (source=`grid`), first_seen is a lower bound — true lead times may be longer.

| Library | Median days | p25 | p75 | p90 | % same-day | N (direct / lower-bound) |
|---------|------------|-----|-----|-----|------------|--------------------------|
| bellevue | 28.0 | 28.0 | 28.0 | 28.0 | 0.0% | 66427 (62725 / 3702) |
| issaquah | 28.0 | 8.0 | 28.0 | 28.0 | 15.7% | 561 (529 / 32) |
| kingsgate | 28.0 | 10.0 | 28.0 | 28.0 | 18.1% | 570 (541 / 29) |
| redmond | 28.0 | 28.0 | 28.0 | 28.0 | 1.0% | 15180 (14328 / 852) |
| sammamish | 7.0 | 7.0 | 7.0 | 7.0 | 1.6% | 7406 (7228 / 178) |
| woodinville | 28.0 | 6.0 | 28.0 | 28.0 | 18.9% | 471 (441 / 30) |

*90,615 bookings total — 85,792 fresh-caught (accurate), 4,823 initial batch (lower bounds). Accuracy improves as the dataset matures.*

## Day × Hour Heatmap (Booking Counts)
| Day | 10am | 11am | 12pm | 1pm | 2pm | 3pm | 4pm | 5pm | 6pm | 7pm |
|-----|----|----|----|----|----|----|----|----|----|----|
| Monday | 1971 | 1435 | 1644 | 2194 | 2144 | 2153 | 2207 | 1111 | 0 | 0 |
| Tuesday | 1012 | 1968 | 2381 | 2167 | 2178 | 2152 | 2043 | 1780 | 1723 | 903 |
| Wednesday | 724 | 1797 | 1957 | 1641 | 1685 | 1645 | 1733 | 1524 | 1524 | 806 |
| Thursday | 1084 | 564 | 750 | 825 | 850 | 885 | 951 | 493 | 0 | 0 |
| Friday | 2278 | 1798 | 1878 | 1899 | 1933 | 1960 | 1937 | 1021 | 0 | 0 |
| Saturday | 0 | 2164 | 1630 | 1506 | 1432 | 1325 | 1578 | 1013 | 0 | 0 |
| Sunday | 0 | 2278 | 1649 | 1577 | 1376 | 1402 | 1517 | 860 | 0 | 0 |

## Saturday Availability Windows
*Based on 43 Saturdays observed (2026-03-28 to 2027-01-23):*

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
| 11am | 74% | ⚠️ Usually taken |
| 12pm | 67% | 🟡 Moderate demand |
| 1pm | 63% | 🟡 Moderate demand |
| 2pm | 40% | 🟡 Moderate demand |
| 3pm | 37% | 🟡 Moderate demand |
| 4pm | 77% | ⚠️ Usually taken |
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
| 11am | 60% | 🟡 Moderate demand |
| 12pm | 26% | ✅ Often available |
| 1pm | 23% | ✅ Often available |
| 2pm | 23% | ✅ Often available |
| 3pm | 28% | ✅ Often available |
| 4pm | 37% | 🟡 Moderate demand |
| 5pm | 77% | ⚠️ Usually taken |

**Typical lead time at Woodinville:** median 28.0 days, p90 28.0 days

### Kingsgate
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 67% | 🟡 Moderate demand |
| 12pm | 58% | 🟡 Moderate demand |
| 1pm | 21% | ✅ Often available |
| 2pm | 42% | 🟡 Moderate demand |
| 3pm | 44% | 🟡 Moderate demand |
| 4pm | 53% | 🟡 Moderate demand |
| 5pm | 79% | ⚠️ Usually taken |

**Typical lead time at Kingsgate:** median 28.0 days, p90 28.0 days

### Issaquah
**Meeting Room**

| Hour | Booking rate | Status |
|------|-------------|--------|
| 11am | 67% | 🟡 Moderate demand |
| 12pm | 65% | 🟡 Moderate demand |
| 1pm | 53% | 🟡 Moderate demand |
| 2pm | 44% | 🟡 Moderate demand |
| 3pm | 44% | 🟡 Moderate demand |
| 4pm | 56% | 🟡 Moderate demand |
| 5pm | 58% | 🟡 Moderate demand |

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
| bellevue | 66,427 |
| redmond | 15,180 |
| sammamish | 7,406 |
| kingsgate | 570 |
| issaquah | 561 |
| woodinville | 471 |

## Data Quality Notes
- Total records: 90,615
- Records missing `created` timestamp: 4,823
- Lead time coverage: 100% of records have lead time data (direct or inferred)
- Fresh-caught bookings (lead time accurate ±12h): 85,792
- Initial-batch bookings (lead time is lower bound — true lead may be longer): 4,823
- Data maturity: 95% fresh — grows toward 100% as initial batch ages out
