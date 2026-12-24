# MenuMatch

QR table ordering with session-based menu recommendations, built for my family's restaurant.

ระบบสั่งอาหารผ่าน QR ที่โต๊ะ พร้อมแนะนำเมนูตามพฤติกรรมในเซสชัน

**Python · FastAPI · SQLite · JavaScript · pytest** — solo graduation project, in development. Source code is private.

https://github.com/user-attachments/assets/26d4c3d0-e631-4204-b983-4dfdf10003e6

*Demo video, about 2 minutes, no sound: one table from scanning the QR code to payment, then the admin dashboard.*

## Highlights

- **Full ordering flow:** customer phone, kitchen display, tables and combined bills, and an admin dashboard, all on one backend
- **Recommendations with a reason:** content-based filtering over 116 menu items that follows what the guest views, adds, orders and rates in that visit
- **Tested and measured:** 725 automated tests, and an offline evaluation on 15 simulated sessions with its limits stated. Hit Rate@3 was 0.5333, against 0.1333 for popular items and 0.6000 for Content-Based alone

> All orders, sessions and sales figures shown here are test data. The system has not been used in live service at the restaurant.

## Screenshots

### Customer (mobile)

| Menu after scanning the QR | Dish detail | Cart and kitchen note |
| --- | --- | --- |
| <img src="screenshots/01_customer_menu_after_qr.png" alt="Menu after scanning the QR" width="240"> | <img src="screenshots/03_menu_detail.png" alt="Dish detail" width="240"> | <img src="screenshots/05_cart.png" alt="Cart and kitchen note" width="240"> |

| Before: ranked by average rating | After viewing and adding beef dishes | After ordering and rating |
| --- | --- | --- |
| <img src="screenshots/02_recommendations_before.png" alt="Before: ranked by average rating" width="240"> | <img src="screenshots/04_recommendations_after_view_and_cart.png" alt="After viewing and adding beef dishes" width="240"> | <img src="screenshots/12_recommendations_after_rating.png" alt="After ordering and rating" width="240"> |

| Order status | Rating after payment |
| --- | --- |
| <img src="screenshots/06_order_status.png" alt="Order status" width="240"> | <img src="screenshots/11_rating.png" alt="Rating after payment" width="240"> |

After ordering, the beef dishes are no longer suggested because the guest has already ordered them.

### Staff (desktop)

| Kitchen display | Table dashboard |
| --- | --- |
| <img src="screenshots/07_kitchen_display.png" alt="Kitchen display" width="420"> | <img src="screenshots/08_table_dashboard.png" alt="Table dashboard" width="420"> |

| Two orders, one total | Combined bill |
| --- | --- |
| <img src="screenshots/09_table_two_rounds_total.png" alt="Two orders, one total" width="420"> | <img src="screenshots/10_combined_bill.png" alt="Combined bill" width="420"> |

| Admin dashboard | Use of recommendations |
| --- | --- |
| <img src="screenshots/13_admin_dashboard.png" alt="Admin dashboard" width="420"> | <img src="screenshots/14_admin_recommendation_stats.png" alt="Use of recommendations" width="420"> |

## Features

- **Customer (mobile web):** menu by category, recommendations with a reason, cart, notes to the kitchen, order status, rating after payment
- **Kitchen display:** order queue by station (kitchen or bar), status from received to served
- **Tables and bills:** table status, several orders per table, one combined bill, bill request, close and reopen
- **Admin:** sales by hour, best sellers, use of recommendations, menu and stock management
- **Access control:** PIN login for staff, expiring tokens, a limit on PIN attempts, role checks on staff APIs

## Recommendation approach

Content-Based Filtering combined with behavior from the current session. No machine-learning model is trained.

1. Each menu item becomes a 15-value vector: 6 categories, 7 ingredient groups, spice level and price.
2. The session's actions build a weighted preference vector: view in list 1, open detail 2, add to cart 3, order 5, rating 5 scaled by the stars given.
3. Items are ranked by `0.6 × similarity + 0.3 × preference + 0.1 × rating`, where similarity is the cosine similarity to the preference vector. Items already ordered in the session are left out.
4. A new session with no behavior gets a ranking based on average rating.

In the current version the preference term is calculated the same way as the similarity term, so it adds no separate signal. See the limitations below.

## Evaluation

Offline, controlled evaluation on **15 simulated sessions** and 116 menu items. The ground truth is the items ordered in each session (average 1.5 per session).

| Method | P@3 | R@3 | Hit@3 | P@5 | R@5 | Hit@5 | Mean cosine |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Popularity (baseline) | 0.0444 | 0.0667 | 0.1333 | 0.0267 | 0.0667 | 0.1333 | 0.2964 |
| Content-Based | 0.2444 | 0.4778 | 0.6000 | 0.1733 | 0.5778 | 0.6667 | 0.8124 |
| Content + Behavior | 0.2444 | 0.4444 | 0.5333 | 0.1600 | 0.4778 | 0.6000 | 0.8177 |
| Content + Behavior + Rating (MenuMatch) | 0.2444 | 0.4444 | 0.5333 | 0.1600 | 0.4778 | 0.6000 | 0.8177 |

How these are calculated, averaged over the 15 sessions:

- **Precision@K:** ordered items in the top K, divided by K
- **Recall@K:** ordered items in the top K, divided by all items ordered in the session
- **Hit Rate@K:** share of sessions with at least one ordered item in the top K

Hit Rate@3 when more information about the ordered items is hidden from the recommender:

| Method | realistic (main) | views_only | strict |
| --- | --- | --- | --- |
| Popularity (baseline) | 0.1333 | 0.1333 | 0.1333 |
| Content-Based | 0.6000 | 0.4000 | 0.0667 |
| Content + Behavior | 0.5333 | 0.2667 | 0.1333 |
| Content + Behavior + Rating (MenuMatch) | 0.5333 | 0.2667 | 0.1333 |

`realistic` hides orders and ratings of the ordered items. `views_only` also hides their add-to-cart actions. `strict` hides every action on them.

**Limitations**

- The sessions are simulated, and there are only 15. These results do not show how the system performs in a real restaurant.
- In the main setting, the full model did not beat Content-Based alone: Hit Rate@3 was 0.5333 against 0.6000. McNemar's exact test found no significant difference (p = 1.0, 1 discordant session).
- Content + Behavior and the full model score the same in all three settings, so this evaluation shows no added value from the rating component.
- Average item ratings were fixed at the same value for every item during the evaluation, because the stored averages were not reliable.

Average time to compute one recommendation list: 3.03 ms over 75 calls on a development laptop, without network time.

*Source: the project's own evaluation code (`evaluation.py`, run through its evaluation script on a copy of the database), 2026-12-24.*

## Testing

- Main suite: **725 of 725 tests passed**, covering the API, authentication, ordering, stock, recommendations, evaluation code and page behavior
- Separate audit suite: 88 of 99 passed, 11 skipped because they need a running test server

*Source: pytest runs on 2026-12-24.*

## Tech stack

Python, FastAPI, SQLite, NumPy, plain HTML/CSS/JavaScript, pytest, Playwright (browser checks and this demo).

## สรุปภาษาไทย

MenuMatch เป็นโปรเจกต์จบด้านวิทยาการคอมพิวเตอร์ สำหรับร้านอาหารของครอบครัว ลูกค้าสแกน QR ที่โต๊ะเพื่อดูเมนูและสั่งอาหาร ระบบแนะนำเมนูจากพฤติกรรมในเซสชันนั้น และมีหน้าครัว หน้าโต๊ะ/บิล และแดชบอร์ดผู้ดูแล ยังอยู่ระหว่างพัฒนา ผลประเมินมาจากข้อมูลจำลอง ยังไม่ได้ใช้งานจริงที่ร้าน

## Status

Graduation project, in development — source code is private.
