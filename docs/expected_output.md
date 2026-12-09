## A. Clinicians in NPPES and in CMS Doctors and Clinicians

Source: Run 2026-12-04 by scripts/address-check.mjs. Read only; nothing in the directory changed. CMS release 2026-10-30.

| Figure | Count | Share of the clinicians in both |
|---|---|---|
| NPI-1 clinicians in our NPPES table | 7,566,389 | |
| In both NPPES and Doctors and Clinicians | 1,639,983 | 100% (21.7% of all NPPES clinicians) |
| Medicare address in the same ZIP as NPPES | 973,125 | 59.3% |
| Same state, every Medicare address in another ZIP | 528,011 | 32.2% |
| Different state (both classes below) | 138,847 | 8.5% |
| of which: no Medicare address in the NPPES state, and NPPES lists no secondary site there | 119,743 | 7.3% |
| of which: Medicare address in another state that NPPES lists as a secondary site | 19,104 | 1.2% |

## B. Medicare practice addresses outside the NPPES ZIP, in-state clinicians

- Clinicians: 528,011 (the "same state, another ZIP" class above).
- Medicare practice addresses for them outside their NPPES ZIP, as written to clinician_medicare_sites on 2026-12-04: 1,002,632.
- Clinicians shown at a Medicare address after that apply: 138,128 (115,640 with a pin).

## C. NPPES vs Medicare state, by specialty (all specialties in the report)

Shares are of the specialty's clinicians who are in the Medicare file. "Other state only" excludes the 1.2% whose other-state Medicare address NPPES also lists.

| Specialty | In Medicare | Confirmed ZIP | Other ZIP, same state | Other state only |
|---|---|---|---|---|
| Primary care / family doctor | 421,395 | 60.5% | 33.1% | 5.4% |
| Mental health & counseling | 219,411 | 51.3% | 41.2% | 6.7% |
| Hospital-based clinicians | 157,694 | 54.1% | 33.8% | 10.1% |
| Physician assistant | 137,603 | 60.1% | 32.7% | 6.1% |
| Physical & occupational therapy | 122,184 | 53.5% | 37.2% | 8.5% |
| Eye care | 55,358 | 69.0% | 25.4% | 5.1% |
| Imaging & lab | 51,170 | 56.3% | 29.3% | 11.6% |
| Women's health / OB-GYN | 45,530 | 62.1% | 29.9% | 6.4% |
| Urgent care & emergency | 44,793 | 39.2% | 39.6% | 18.8% |
| Chiropractic | 39,916 | 78.3% | 17.7% | 3.9% |
| Heart / cardiology | 34,110 | 72.4% | 20.3% | 5.7% |
| Orthopedics & sports injury | 29,326 | 71.5% | 21.5% | 5.7% |
| General surgery | 25,439 | 67.1% | 21.8% | 9.1% |
| Brain & nerves / neurology | 25,063 | 68.6% | 22.0% | 7.3% |
| Cancer care / oncology | 22,497 | 71.1% | 21.1% | 6.1% |
| Digestive / gastroenterology | 17,974 | 71.3% | 22.0% | 5.2% |
| Pediatrics (children) | 17,323 | 60.4% | 28.0% | 10.0% |
| Foot & ankle / podiatry | 16,049 | 69.5% | 24.9% | 5.2% |
| Skin / dermatology | 14,121 | 71.9% | 22.3% | 5.0% |
| Lung, breathing & sleep | 13,372 | 72.5% | 20.8% | 5.2% |
| (no specialty) | 10,856 | 20.9% | 44.9% | 32.8% |
| Kidney / nephrology | 10,448 | 74.8% | 20.1% | 4.3% |
| Urology | 10,196 | 67.8% | 24.2% | 6.4% |
| Ear, nose & throat | 9,837 | 71.8% | 20.4% | 6.7% |
| Hearing & audiology | 9,301 | 64.7% | 28.7% | 6.1% |
| Speech & language therapy | 8,593 | 36.4% | 46.8% | 16.3% |
| Care coordination & community health | 8,280 | 44.2% | 47.6% | 7.8% |
| Pain management | 7,614 | 68.1% | 26.3% | 4.5% |
| Infectious disease | 7,500 | 71.2% | 22.1% | 5.3% |
| Diabetes & hormones | 7,470 | 71.3% | 23.7% | 4.1% |
| Nutrition & dietitian | 6,964 | 49.7% | 35.8% | 13.8% |
| Other health services | 6,714 | 68.4% | 27.8% | 3.5% |
| Arthritis / rheumatology | 5,678 | 73.6% | 21.2% | 4.2% |
| Nursing (RN, LPN) | 4,657 | 49.5% | 42.3% | 7.5% |
| Plastic & reconstructive surgery | 4,560 | 71.1% | 20.9% | 6.6% |
| Allergy & immunology | 3,529 | 73.5% | 23.4% | 2.4% |
| Dental | 3,457 | 59.3% | 29.9% | 10.1% |
| Hospice & palliative care | 2,732 | 65.3% | 26.6% | 6.5% |
| Genetics & genetic counseling | 628 | 71.5% | 20.7% | 5.4% |

## C2. Different-state moves by specialty, share of all the specialty's clinicians

Moves are clinicians in either different-state class with one usable Medicare address (the apply of 2026-12-04). The denominator is every NPPES clinician in the specialty, enrolled in Medicare or not, so a specialty with few Medicare-enrolled clinicians (mental health) reads low partly because most of it cannot be checked.

| Specialty | Moves | Clinicians in the specialty | Share |
|---|---|---|---|
| Primary care / family doctor | 26,647 | 745,073 | 3.6% |
| Hospital-based clinicians | 18,977 | 223,879 | 8.5% |
| Mental health & counseling | 16,171 | 1,446,983 | 1.1% |
| Physical & occupational therapy | 11,023 | 599,711 | 1.8% |
| Physician assistant | 9,900 | 225,347 | 4.4% |
| Urgent care & emergency | 9,500 | 82,030 | 11.6% |
| Imaging & lab | 7,314 | 88,979 | 8.2% |
| (no specialty) | 3,717 | 301,747 | 1.2% |
| Women's health / OB-GYN | 3,619 | 117,114 | 3.1% |
| Eye care | 3,129 | 103,734 | 3.0% |
| General surgery | 2,823 | 49,177 | 5.7% |
| Heart / cardiology | 2,489 | 46,593 | 5.3% |
| Brain & nerves / neurology | 2,358 | 41,507 | 5.7% |
| Orthopedics & sports injury | 2,054 | 89,696 | 2.3% |
| Pediatrics (children) | 2,008 | 137,044 | 1.5% |
| Cancer care / oncology | 1,752 | 30,972 | 5.7% |
| Chiropractic | 1,590 | 104,660 | 1.5% |
| Speech & language therapy | 1,422 | 219,091 | 0.6% |
| Digestive / gastroenterology | 1,212 | 24,117 | 5.0% |
| Nutrition & dietitian | 999 | 79,829 | 1.3% |
| Foot & ankle / podiatry | 897 | 23,528 | 3.8% |
| Lung, breathing & sleep | 892 | 26,562 | 3.4% |
| Skin / dermatology | 822 | 19,198 | 4.3% |
| Urology | 813 | 15,282 | 5.3% |
| Ear, nose & throat | 773 | 15,083 | 5.1% |
| Care coordination & community health | 676 | 373,064 | 0.2% |
| Hearing & audiology | 614 | 35,909 | 1.7% |
| Kidney / nephrology | 528 | 13,774 | 3.8% |
| Infectious disease | 500 | 10,962 | 4.6% |
| Pain management | 425 | 10,621 | 4.0% |
| Nursing (RN, LPN) | 378 | 357,849 | 0.1% |
| Dental | 376 | 296,775 | 0.1% |
| Diabetes & hormones | 373 | 10,520 | 3.5% |
| Plastic & reconstructive surgery | 361 | 9,400 | 3.8% |
| Arthritis / rheumatology | 300 | 8,157 | 3.7% |
| Other health services | 251 | 103,557 | 0.2% |
| Hospice & palliative care | 219 | 4,335 | 5.1% |
| Allergy & immunology | 108 | 5,688 | 1.9% |
| Genetics & genetic counseling | 48 | 8,577 | 0.6% |
| Behavior therapy (ABA) | 44 | 735,103 | 0.0% |
| Home health & in-home care | 8 | 245,000 | 0.0% |
| Acupuncture, massage & naturopathy | 7 | 117,930 | 0.0% |
| Nursing & assisted living | 5 | 5,409 | 0.1% |
| Pharmacy | 4 | 346,001 | 0.0% |
| Medical equipment & supplies | 2 | 10,822 | 0.0% |

## D. Different-state clinicians with no 2024 provider-level billing record

- Clinicians moved to a Medicare address on 2026-11-20 (address_source = 'medicare'): 138,150
- Not found in Medicare Physician & Other Practitioners by Provider, data year 2024: 52,816 (38.2%)
- Source: Run 2026-11-25 by scripts/moved-billing.mjs (scripts/moved-billing.sh). Read only.

## E. Adults beyond the CMS Medicare Advantage time limit

Summed over 52 state-level reports (runs 2026-11-23 to 2026-11-25); ZIPs evaluated are those whose main county matched the 2026 HSD file.

| Specialty (CMS code) | ZIPs over the limit | ZIPs evaluated | Adults in ZIPs over the limit |
|---|---|---|---|
| Primary care / family doctor (S03) | 1,609 | 33,111 | 3,186,447 |
| Heart / cardiology (008) | 3,160 | 33,111 | 4,871,455 |
| Mental health & counseling: Psychiatry (029) | 1,029 | 33,111 | 1,070,614 |

ZIPs over the limit out of ZIPs evaluated, by HSD county type:

| County type | S03 | 008 | 029 |
|---|---|---|---|
| Large Metro | 107 / 3,990 | 85 / 3,990 | 69 / 3,990 |
| Metro | 1,091 / 12,043 | 1,174 / 12,043 | 220 / 12,043 |
| Micro | 223 / 6,684 | 487 / 6,684 | 165 / 6,684 |
| Rural | 95 / 7,290 | 480 / 7,290 | 175 / 7,290 |
| CEAC | 93 / 3,104 | 934 / 3,104 | 400 / 3,104 |

## F. Spearman rho, drive-time access vs the 10-mile count, across the 52 state-level reports

Focus ZIPs across the reports: 33,295. Each state's rho is over its focus ZIPs (a ZIP whose routing still looked implausible after re-anchoring is left out of that state's rho; the n below is the focus count, an upper bound by at most that many ZIPs).

| Specialty | States | Lowest | Highest | Median | ZIP-weighted mean |
|---|---|---|---|---|---|
| Primary care / family doctor | 52 | 0.32 (Hawaii) | 0.77 (Massachusetts) | 0.57 | 0.61 |
| Pediatrics (children) | 51 | 0.55 (New Mexico) | 0.86 (Massachusetts) | 0.74 | 0.76 |
| Women's health / OB-GYN | 52 | 0.06 (District of Columbia) | 0.84 (Nevada) | 0.71 | 0.68 |
| Mental health & counseling | 52 | 0.12 (District of Columbia) | 0.85 (Nevada) | 0.69 | 0.71 |
| Dental | 52 | 0.24 (District of Columbia) | 0.87 (Delaware) | 0.63 | 0.67 |
| Eye care | 52 | 0.27 (District of Columbia) | 0.76 (Massachusetts) | 0.64 | 0.66 |
| Chiropractic | 52 | -0.02 (District of Columbia) | 0.81 (Florida) | 0.65 | 0.65 |
| Physical & occupational therapy | 52 | 0.21 (District of Columbia) | 0.80 (Puerto Rico) | 0.66 | 0.67 |
| Orthopedics & sports injury | 52 | 0.11 (District of Columbia) | 0.91 (Alaska) | 0.70 | 0.65 |
| Heart / cardiology | 52 | -0.17 (Delaware) | 0.94 (Alaska) | 0.70 | 0.69 |
| Skin / dermatology | 52 | 0.10 (District of Columbia) | 0.92 (Alaska) | 0.73 | 0.73 |
| Allergy & immunology | 52 | 0.33 (District of Columbia) | 0.95 (Alaska) | 0.73 | 0.72 |
| Lung, breathing & sleep | 52 | 0.10 (Delaware) | 0.92 (Nevada) | 0.71 | 0.71 |
| Digestive / gastroenterology | 52 | 0.19 (Delaware) | 0.91 (Arizona) | 0.71 | 0.71 |
| Kidney / nephrology | 52 | -0.02 (Delaware) | 0.93 (Alaska) | 0.66 | 0.66 |
| Diabetes & hormones | 52 | -0.02 (Delaware) | 0.89 (Arizona) | 0.71 | 0.71 |
| Cancer care / oncology | 52 | 0.08 (Delaware) | 0.90 (Alaska) | 0.53 | 0.53 |
| Arthritis / rheumatology | 52 | 0.03 (Delaware) | 0.91 (Alaska) | 0.72 | 0.71 |
| Brain & nerves / neurology | 52 | 0.04 (Delaware) | 0.93 (Alaska) | 0.74 | 0.73 |
| Ear, nose & throat | 52 | 0.13 (District of Columbia) | 0.93 (Alaska) | 0.69 | 0.67 |
| Urology | 52 | -0.09 (District of Columbia) | 0.95 (Alaska) | 0.67 | 0.65 |
| Foot & ankle / podiatry | 52 | 0.18 (District of Columbia) | 0.93 (Alaska) | 0.69 | 0.68 |
| Pain management | 52 | -0.14 (Delaware) | 0.89 (Arizona) | 0.70 | 0.70 |
| Plastic & reconstructive surgery | 52 | 0.03 (District of Columbia) | 0.88 (Alaska) | 0.63 | 0.62 |
| Speech & language therapy | 52 | 0.28 (District of Columbia) | 0.85 (Alaska) | 0.69 | 0.71 |
| Nutrition & dietitian | 52 | 0.38 (District of Columbia) | 0.85 (Delaware) | 0.71 | 0.73 |
| Acupuncture, massage & naturopathy | 52 | 0.23 (Hawaii) | 0.85 (Illinois) | 0.75 | 0.76 |
| Urgent care & emergency | 52 | 0.24 (District of Columbia) | 0.85 (Delaware) | 0.59 | 0.61 |
| Imaging & lab | 52 | 0.14 (Delaware) | 0.85 (Nevada) | 0.69 | 0.68 |
| Pharmacy | 52 | 0.21 (District of Columbia) | 0.74 (Pennsylvania) | 0.56 | 0.59 |
| Home health & in-home care | 51 | 0.23 (West Virginia) | 0.89 (Nevada) | 0.68 | 0.69 |
| Nursing & assisted living | 52 | 0.06 (New Jersey) | 0.83 (Nevada) | 0.55 | 0.54 |
| Medical equipment & supplies | 52 | 0.25 (Delaware) | 0.87 (Nevada) | 0.68 | 0.67 |
| Hearing & audiology | 52 | -0.11 (Rhode Island) | 0.93 (Alaska) | 0.70 | 0.65 |
| Behavior therapy (ABA) | 52 | 0.56 (Wyoming) | 0.90 (Maryland) | 0.81 | 0.81 |
| Care coordination & community health | 51 | 0.35 (Hawaii) | 0.83 (Massachusetts) | 0.69 | 0.70 |
| General surgery | 52 | -0.07 (Delaware) | 0.92 (Alaska) | 0.65 | 0.63 |
| Infectious disease | 51 | 0.19 (Delaware) | 0.91 (Nevada) | 0.60 | 0.61 |
| Genetics & genetic counseling | 52 | 0.11 (District of Columbia) | 0.87 (Nevada) | 0.61 | 0.60 |
| Hospice & palliative care | 52 | 0.17 (Delaware) | 0.93 (Alaska) | 0.68 | 0.67 |

Negative state-by-specialty cells: 9. 95% interval: Fisher z with the Bonett and Wright (2000) standard error (scripts/lib/stats.mjs ciSpearman).

| State | Specialty | rho | ZIPs (n) | 95% CI |
|---|---|---|---|---|
| Delaware | Heart / cardiology | -0.17 | 66 | [-0.40, 0.08] |
| Delaware | Pain management | -0.14 | 66 | [-0.37, 0.11] |
| Rhode Island | Hearing & audiology | -0.11 | 81 | [-0.32, 0.11] |
| District of Columbia | Urology | -0.09 | 31 | [-0.43, 0.27] |
| Delaware | General surgery | -0.07 | 66 | [-0.31, 0.18] |
| District of Columbia | Chiropractic | -0.02 | 31 | [-0.37, 0.34] |
| Delaware | Kidney / nephrology | -0.02 | 66 | [-0.26, 0.22] |
| Delaware | Diabetes & hormones | -0.02 | 66 | [-0.26, 0.22] |
| District of Columbia | Pain management | -0.02 | 31 | [-0.37, 0.34] |

## F2. Spearman rho, drive-time access vs the 10-mile count, all ZIPs at once

Source: supabase/reference/access-national.md (Run 2026-11-25 by scripts/access-national.mjs (exports: scripts/access-national.sh). Read only.).

- Specialties: 40; ZIPs per specialty: 33,295
- Range: 0.60 (Cancer care / oncology; Urgent care & emergency; Pharmacy) to 0.86 (Behavior therapy (ABA), 95% CI [0.86, 0.86])

## F3. Public transit pilot (five metros)

Not stored and not part of any other figure. "Lowest agreement" is the lowest rank agreement between walking and walking-or-transit for the no-car group across the metro's specialties.

| Metro | Run | Adults in households with no vehicle | Specialties ranked | Lowest agreement, walking vs transit | Specialties under 0.90 |
|---|---|---|---|---|---|
| Boston | 2026-11-25 | 311,929 of 1,214,964 (25.7%) | 37 | 0.34 (Arthritis / rheumatology) | 6 |
| Chicago | 2026-11-25 | 574,008 of 2,392,678 (24.0%) | 40 | 0.92 (Genetics & genetic counseling) | 0 |
| New York City | 2026-11-25 | 3,765,675 of 7,155,234 (52.6%) | 40 | 0.90 (Skin / dermatology) | 0 |
| Philadelphia | 2026-11-25 | 421,194 of 2,190,668 (19.2%) | 40 | 0.70 (Genetics & genetic counseling) | 3 |
| Washington DC | 2026-11-25 | 219,261 of 986,248 (22.2%) | 40 | 0.92 (Infectious disease) | 0 |

## G. Outcome back-test: score vs HPSA on preventable hospital stays

Specialties tested: 33.

| Model | Result | County N |
|---|---|---|
| Unadjusted, paired bootstrap (500 resamples, seed 1): score ahead (whole 95% interval of the difference above 0) | 16 of 33 | 2,874 or 2,978 |
| Unadjusted: tied (interval includes 0) | 9 of 33 | 2,874 or 2,978 |
| Unadjusted: behind (whole interval below 0) | 8 of 33 | 2,874 or 2,978 |
| Unadjusted, point estimate only: score rho higher than HPSA rho | 21 of 33 | 2,874 or 2,978 |
| Adjusted (partial Spearman for county adults, income, share 65+), point estimate: score partial rho higher than HPSA partial rho | 31 of 33 | 2,871 or 2,975 |

No paired interval was computed for the adjusted comparison, so the adjusted line is a count of point estimates, not of significant differences.

Ahead: Primary care / family doctor; Mental health & counseling; Dental; Eye care; Chiropractic; Physical & occupational therapy; Orthopedics & sports injury; Diabetes & hormones; Brain & nerves / neurology; Urology; Foot & ankle / podiatry; Nutrition & dietitian; Acupuncture, massage & naturopathy; Pharmacy; Nursing & assisted living; Care coordination & community health.

Behind: Allergy & immunology; Cancer care / oncology; Arthritis / rheumatology; Ear, nose & throat; Urgent care & emergency; Imaging & lab; Hearing & audiology; Hospice & palliative care.

Adjusted, not higher: Allergy & immunology (0.00 vs 0.01); Urgent care & emergency (-0.14 vs 0.01).

