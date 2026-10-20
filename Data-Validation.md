## Overall look at Faculty Data counts


<img width="1590" height="1083" alt="63007eaf-6eca-41e0-9db1-8d752e93a749" src="https://github.com/user-attachments/assets/2df6e34c-e643-4eb3-b413-b6a73e314b9d" />

<img width="1497" height="990" alt="e8c6e9fe-a918-4826-b318-2ca90a019622" src="https://github.com/user-attachments/assets/95b83044-2ec7-420d-ad72-33fa135fd77c" />


<img width="1590" height="1083" alt="073818c0-4132-414e-9887-18245b8785e0" src="https://github.com/user-attachments/assets/d9c5c200-e311-495d-9f67-239f501c5cd9" />

<img width="1586" height="1083" alt="3667b0d8-dffe-4be8-8282-1176f1c0be12" src="https://github.com/user-attachments/assets/b3baa43a-c6f7-40a6-a81d-ff6d8d89c78c" />

## Granular Look at Two Departments

### CSU Channel Islands CS Department

┌────────────────────┬────────────────────────┐
│        name        │   list_table_status    │
│      varchar       │        varchar         │
├────────────────────┼────────────────────────┤
│ Brian Thoms        │ In both list and table │
│ Christopher Onzol  │ In both list and table │
│ Eric Gentry        │ In both list and table │
│ Jason Isaacs       │ In both list and table │
│ John Dempsey       │ In both list and table │
│ Kevin Scrivnor     │ In both list and table │
│ Kira Minkova       │ In both list and table │
│ Kurt Zierhut       │ In both list and table │
│ Puneet Sharma      │ In both list and table │
│ Richard Wasniowski │ In both list and table │
│ Richard Zins       │ In both list and table │
│ Sami Al-Salman     │ In both list and table │
│ Scott Feister      │ In both list and table │
│ Andrea Skinner     │ In list, not in table  │
│ Bahareh Abbasi     │ In list, not in table  │
│ Marc Aten          │ In list, not in table  │
│ Michael Soltys     │ In list, not in table  │
│ Reza Abdolee       │ In list, not in table  │
│ Ronald Rieger      │ In list, not in table  │
│ Vedang Chauhan     │ In list, not in table  │
│ Vida Vakilian      │ In list, not in table  │
│ Ramon Flores       │ In table, not in list  │
│ Scarlet Relle      │ In table, not in list  │
└────────────────────┴────────────────────────┘
  23 rows                           2 columns

### CSU Bakersfield Anthropology Department

## Data Quality Issues

### Duplicate Names

┌────────────────────────────────┬────────────────────┬──────────────────────┬────────────────┐
│           university           │ duplicate_category │ unique_faculty_names │ joined_records │
│            varchar             │      varchar       │        int64         │     int128     │
├────────────────────────────────┼────────────────────┼──────────────────────┼────────────────┤
│ CSU Bakersfield                │ Double-counted     │                   86 │            172 │
│ CSU Bakersfield                │ Triple-counted     │                   34 │            102 │
│ CSU Bakersfield                │ 4+ counted         │                   18 │             86 │
│ CSU Channel Islands            │ Double-counted     │                   93 │            186 │
│ CSU Channel Islands            │ Triple-counted     │                   43 │            129 │
│ CSU Channel Islands            │ 4+ counted         │                   27 │            124 │
│ CSU Long Beach                 │ Double-counted     │                  279 │            558 │
│ CSU Long Beach                 │ Triple-counted     │                   51 │            153 │
│ CSU Long Beach                 │ 4+ counted         │                   56 │            262 │
│ CSU Northridge                 │ Double-counted     │                  192 │            384 │
│       ·                        │     ·              │                    · │             ·  │
│       ·                        │     ·              │                    · │             ·  │
│       ·                        │     ·              │                    · │             ·  │
│ San Diego State University     │ 4+ counted         │                   71 │            312 │
│ San Francisco State University │ Double-counted     │                  151 │            302 │
│ San Francisco State University │ Triple-counted     │                   52 │            156 │
│ San Francisco State University │ 4+ counted         │                   22 │             99 │
│ San Jose State University      │ Double-counted     │                   29 │             58 │
│ San Jose State University      │ Triple-counted     │                   11 │             33 │
│ San Jose State University      │ 4+ counted         │                    2 │             10 │
│ Sonoma State University        │ Double-counted     │                   77 │            154 │
│ Sonoma State University        │ Triple-counted     │                   22 │             66 │
│ Sonoma State University        │ 4+ counted         │                   37 │            190 │
└────────────────────────────────┴────────────────────┴──────────────────────┴────────────────┘
  57 rows (20 shown)                                                                4 columns

### Zero Salaries

┌──────────────────────────────────────────────┬──────────────────────────┬────────────────────────────────────┬───────────────┬──────────────────────────┐
│                  university                  │ zero_base_salary_records │ unique_names_with_zero_base_salary │ total_records │ zero_base_salary_percent │
│                   varchar                    │          int128          │               int64                │     int64     │          double          │
├──────────────────────────────────────────────┼──────────────────────────┼────────────────────────────────────┼───────────────┼──────────────────────────┤
│ San Diego State University                   │                      904 │                                607 │          2083 │                     43.4 │
│ CSU San Bernardino                           │                      621 │                                382 │          1506 │                    41.24 │
│ CSU Long Beach                               │                      526 │                                366 │          1423 │                    36.96 │
│ California State University, Fullerton       │                      463 │                                430 │          1258 │                     36.8 │
│ California State University, Sacramento      │                      369 │                                313 │          1003 │                    36.79 │
│ San Francisco State University               │                      357 │                                245 │           905 │                    39.45 │
│ California State University, Chico           │                      354 │                                297 │          1111 │                    31.86 │
│ Cal Poly Pomona                              │                      321 │                                274 │           929 │                    34.55 │
│ CSU Channel Islands                          │                      308 │                                189 │           602 │                    51.16 │
│ CSU Northridge                               │                      271 │                                236 │           950 │                    28.53 │
│ California State University, Dominguez Hills │                      234 │                                154 │           493 │                    47.46 │
│ Sonoma State University                      │                      225 │                                127 │           559 │                    40.25 │
│ CSU Bakersfield                              │                      221 │                                135 │           508 │                     43.5 │
│ California State University San Marcos       │                      218 │                                126 │           440 │                    49.55 │
│ Cal Poly Humboldt                            │                      179 │                                125 │           566 │                    31.63 │
│ California State University, Monterey Bay    │                      165 │                                124 │           509 │                    32.42 │
│ California State University, East Bay        │                      133 │                                 93 │           320 │                    41.56 │
│ California State University, Stanislaus      │                       63 │                                 44 │           191 │                    32.98 │
│ San Jose State University                    │                       63 │                                 45 │           145 │                    43.45 │
└──────────────────────────────────────────────┴──────────────────────────┴────────────────────────────────────┴───────────────┴──────────────────────────┘
  19 rows                                                                                                                                       5 columns

## Next Steps