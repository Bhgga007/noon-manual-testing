# Bug Reports - noon Egypt: Search, Filters, Product Detail, Cart and Localization

| | |
| --- | --- |
| **Application** | noon Egypt, web |
| **URL** | https://www.noon.com/egypt-ar/ |
| **Type** | Manual, black box |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reported** | 21 December 2026 |
| **Build** | Live production site |
| **Reports** | 11 |

Eleven defects found while testing search, the filter panel, the product detail page, the cart, the language switch and the page titles. Each report gives the exact steps so it can be re-run on any machine, and the steps end on the observation that shows the defect, ready for a screenshot.

| ID | Title | Status | Priority | Severity |
| --- | --- | --- | --- | --- |
| [BUG-01](#bug-01) | Price sort from low to high puts a 13,000 EGP laptop above 11,999 EGP products in the first card | Open | High | Medium |
| [BUG-02](#bug-02) | Search returns unrelated products and claims more than a thousand results for a query with no matches | Open | High | High |
| [BUG-03](#bug-03) | Discount percentage differs between the product page (6%) and the cart (7%) for the same offer | Open | High | Medium |
| [BUG-04](#bug-04) | Price filter apply button reads "عرض التنائج" instead of "عرض النتائج" | Open | Medium | Low |
| [BUG-05](#bug-05) | OS version filter lists "ويندوز 10 هوم" twice and shows two checkboxes without a label | Open | Medium | Medium |
| [BUG-06](#bug-06) | Cart quantity stops at 3 while the line still says 4 units are left in stock | Open | Medium | Medium |
| [BUG-07](#bug-07) | Prices lose the thousands separator on the product page and in the cart while the cards and the cart total keep it | Open | Medium | Low |
| [BUG-08](#bug-08) | Cart page has no page title on the Arabic or the English site, so the browser tab shows the URL | Open | Low | Low |
| [BUG-09](#bug-09) | Payment-offer line on the product page mixes Arabic-Indic and Western digits on a page that otherwise uses Western digits | Open | Low | Low |
| [BUG-10](#bug-10) | Cart order summary counts units and labels them as products | Open | Low | Low |
| [BUG-11](#bug-11) | Out-of-stock edition option on the product page gives no indication and links to the home page | Open | Medium | Low |

Severity is the impact on the shopper when the defect is hit. Priority is how soon it should be fixed, which also weighs how many shoppers see it and how visible it is.

---

## BUG-01
### Price sort from low to high puts a 13,000 EGP laptop above 11,999 EGP products in the first card

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | High |
| **Severity** | Medium |
| **Area** | Search - Sorting |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent on the first pass; did not reproduce on a re-run the same day |
| **Reproducibility note** | First observed on 21 December 2026. Did not reproduce on a re-run the same day: the ascending grid returned 11,999, 12,600, 13,000, 13,200, in the expected order. Recorded as intermittent, and the steps below are unchanged. |

**Description:**

Given a shopper searched for laptops and selected the price ascending sort

When the sorted results page loads

Then the first card is a 13,000 EGP laptop while the cards directly after it are 11,999 EGP products, so the order breaks at the top of the page and is correct from the second card onward

**Steps:**

- open https://www.noon.com/egypt-ar/
- search for a laptop keyword such as "لابتوب"
- open the sort control and select the price ascending option
- check the price on the first three cards in the grid
- notice that the first card costs more than the cards under it

**Expected Result:**

With the price ascending sort applied, every card is priced lower than or equal to the card after it, so the first card is the cheapest product on the page.

**Notes:** Possible cause to verify: the first position looks like a pinned or promoted slot that ignores the chosen sort. Either keep pinned slots out of the sorted grid or label the slot as sponsored, so the order is not read as a price order.

### Attachments

*No screenshot could be captured.* On 21 December 2026 the live site returned a correctly ascending grid for the same search (11,999 then 12,600, 13,000, 13,200), so the defect did not reproduce and there was nothing to photograph.

---

## BUG-02
### Search returns unrelated products and claims more than a thousand results for a query with no matches

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | High |
| **Severity** | High |
| **Area** | Search - Empty and invalid queries |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, seen on every attempt |

**Description:**

Given a shopper is on the search page of the Arabic site

When the shopper searches a string that matches no product, such as "ززززقققق"

Then the page reports اكثر من ألف, more than a thousand, results and lists a full grid of unrelated products, and no empty state or no-results message is shown

**Steps:**

- open https://www.noon.com/egypt-ar/
- type a string that matches no product in the search field, for example "ززززقققق"
- submit the search
- read the result count at the top of the page
- notice that the grid is full of products that have nothing to do with the query

**Expected Result:**

A query with no matches shows an empty state with a clear message and suggestions, the count reflects zero matches, and no unrelated products are listed.

**Notes:** Possible cause to verify: when the exact query finds nothing the search falls back to a broad match instead of returning zero. A relevance threshold before the fallback, or an empty state when the fallback has no related products, would fix it. The result count read "more than 100,000" on an earlier observation the same day and اكثر من ألف, more than a thousand, when this evidence was captured; the defect itself is unchanged.

### Attachments

![Search results page for a query with no matches: more than a thousand results and a grid of unrelated party balloons](evidence/bug-02-nonsense-query-results.png)

`https://www.noon.com/egypt-ar/search/?q=ززززقققق` on 21 December 2026: the count line and the grid of unrelated products in one view.

---

## BUG-03
### Discount percentage differs between the product page (6%) and the cart (7%) for the same offer

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | High |
| **Severity** | Medium |
| **Area** | Product detail page and cart - Discount display |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the same product showed the same two values on every attempt |

**Description:**

Given a shopper opened a product that is on offer and shows a struck-through original price with a discount badge

When the shopper adds that product to the cart and compares the discount in the cart with the badge on the product page

Then the product page shows 6% and the cart shows 7% for the same offer, while the two prices give 6.98%

**Steps:**

- open the product page of a discounted product
- note the original price, the current price and the discount percentage next to them
- calculate (original price - current price) / original price x 100
- add the product to the cart
- open the cart and read the discount on that line item
- notice that the cart percentage does not match the product page

**Expected Result:**

The badge on the product page, the discount in the cart and the arithmetic all agree, with one rounding rule applied in both places.

**Notes:** Possible cause to verify: one screen truncates the percentage and the other rounds it. Pick one rule, and derive the percentage from the same two prices on both screens.

### Attachments

![Product page showing 55222.00 with 59000.00 struck through and a 6% discount badge](evidence/bug-03-product-page-discount.png)

![Close-up of the product page price block with the 6% badge](evidence/bug-03-product-page-discount-closeup.png)

![Cart line for the same product showing a 7% discount](evidence/bug-03-cart-discount.png)

![Close-up of the cart line showing 7% for the same offer](evidence/bug-03-cart-discount-closeup.png)

`https://www.noon.com/egypt-ar/cart/` on 21 December 2026: the product page shows 6% and the cart shows 7% for the same offer.

---

## BUG-04
### Price filter apply button reads "عرض التنائج" instead of "عرض النتائج"

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Low |
| **Area** | Search - Price range filter |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the label is static so it shows on every visit |

**Description:**

Given a shopper is on a search results page with the filter panel available

When the shopper opens the price range section of the filters and reads the apply button under the two price fields

Then the button reads "عرض التنائج", missing the ي in the word النتائج

**Steps:**

- open https://www.noon.com/egypt-ar/
- run any search that returns results
- open the filters
- expand the price range section
- enter a minimum and a maximum and read the apply button
- notice the misspelling "عرض التنائج"

**Expected Result:**

The apply button reads "عرض النتائج".

**Notes:** Worth checking the same label in the other filter panels and in the English version, and searching the translation file for the misspelling so the fix covers every place it is used.

### Attachments

![Price range filter in the sidebar with the apply button under the two price fields](evidence/bug-04-price-filter-apply-button.png)

![Close-up of the apply button reading عرض التنائج](evidence/bug-04-apply-button-closeup.png)

The price range filter on a laptop search, 21 December 2026: the apply button reads عرض التنائج.

---

## BUG-05
### OS version filter lists "ويندوز 10 هوم" twice and shows two checkboxes without a label

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Medium |
| **Area** | Search - Facet filters |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent on the first pass; did not reproduce on a re-run the same day |
| **Reproducibility note** | First observed on 21 December 2026. Did not reproduce on a re-run the same day: the OS filter listed six labelled options (ويندوز, دوس, نظام التشغيل ماك, أوبونتو, لينكس, لا يوجد) with no duplicate and no unlabelled checkbox. Recorded as intermittent, and the steps below are unchanged. |

**Description:**

Given a shopper searched inside the laptops category, where the OS version facet is available

When the shopper opens the filters and expands the OS version facet

Then the option "ويندوز 10 هوم" appears twice as two separate options, and two checkboxes in the same facet render with no label at all

**Steps:**

- open https://www.noon.com/egypt-ar/
- search for a laptop
- open the filters and expand the OS version facet
- read every option in the facet
- notice that "ويندوز 10 هوم" is listed twice
- look at the checkboxes and notice the two that have no label

**Expected Result:**

Each option appears once in the facet, and every checkbox has a readable label.

**Notes:** Two defects in one area, filed together: the duplicate looks like two source records for the same value, and the blank options look like a value whose label failed to render. Checking whether the duplicate and the blank options filter to the same products would confirm they are one value.

### Attachments

*No screenshot could be captured.* On 21 December 2026 the OS filter listed six labelled options (ويندوز, دوس, نظام التشغيل ماك, أوبونتو, لينكس, لا يوجد) with no duplicate and no unlabelled checkbox, so the defect did not reproduce.

---

## BUG-06
### Cart quantity stops at 3 while the line still says 4 units are left in stock

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Medium |
| **Area** | Cart - Quantity changes |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, seen on both attempts |

**Description:**

Given a shopper added the MacBook Air M2 (16GB, 256GB) to the cart, where the line reads "باقي 4 وحدات في المخزون"

When the shopper presses the plus control on that line item until it stops

Then the quantity stops at 3 and the plus control turns disabled, while the same line still says 4 units are left and nothing explains a per-order limit

**Steps:**

- open https://www.noon.com/egypt-ar/13-6-inch-macbook-air-mc7x4-apple-m2-chip-with-8-core-cpu-and-8-core-gpu-16gb-256gb-midnight-english-arabic-midnight/N70126482V/p/
- add the product to the cart and open https://www.noon.com/egypt-ar/cart/
- read the stock line under the price: "باقي 4 وحدات في المخزون"
- press plus on the line item twice so the quantity reads 3
- press plus again and notice that the control is disabled and the quantity stays at 3

**Expected Result:**

The quantity goes up to the stock figure the line reports, or the line states the per-order limit so that 3 makes sense next to "4 left in stock".

**Notes:** Possible cause to verify: a per-order cap of 3 applied without a message, or a stock figure read before one unit is reserved. Either way the two numbers on the same line contradict each other.

### Attachments

![Cart line at quantity 3 with the plus control disabled while the same line reads 4 units left in stock](evidence/bug-06-cart-quantity-limit.png)

`https://www.noon.com/egypt-ar/cart/` on 21 December 2026: quantity 3, plus disabled, and باقي 4 وحدات في المخزون on the same line.

---

## BUG-07
### Prices lose the thousands separator on the product page and in the cart while the cards and the cart total keep it

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Low |
| **Area** | Cross-page consistency - Price formatting |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the same three screens showed the same two formats on every attempt |

**Description:**

Given the same MacBook Air offer appears in the search results, on its product page and in the cart

When the shopper reads the price on each screen

Then the results card reads 55,222 with 59,000 struck through, the product page reads 55222.00 with 59000.00 struck through, and the cart reads 55,222.00 on the line, 59000.00 struck through and 177000.00 for the subtotal next to a total of 165,666.00

**Steps:**

- search "لابتوب" and read the price on the Apple card: 55,222 with 59,000 struck through
- open the product page and read the price block: 55222.00 with 59000.00 struck through
- add the product to the cart and set the quantity to 3
- read the line price, the struck price, the subtotal and the total in the cart

**Expected Result:**

Every amount on every screen uses the same thousands separator and the same number of decimals.

**Notes:** Possible cause to verify: a formatter without digit grouping is used for the product page price fields and for the subtotal, while the results cards and the cart total use the grouped one.

### Attachments

![Product page price block reading 55222.00 with 59000.00 struck through](evidence/bug-07-product-page-price-closeup.png)

![Cart order summary showing a subtotal of 177000.00 next to a total of 165,666.00](evidence/bug-07-cart-subtotal-closeup.png)

The product page and the cart order summary on 21 December 2026: no thousands separator in the price fields and the subtotal, grouped digits in the cart total.

---

## BUG-08
### Cart page has no page title on the Arabic or the English site, so the browser tab shows the URL

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Low |
| **Severity** | Low |
| **Area** | Localization and display - Page title |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the title is empty on every visit in both languages |

**Description:**

Given a shopper is browsing noon Egypt

When the shopper opens the cart

Then the page title is empty on both https://www.noon.com/egypt-ar/cart/ and https://www.noon.com/egypt-en/cart/, while the home page, a product page and the terms of sale page each carry a title

**Steps:**

- open https://www.noon.com/egypt-ar/ and read the browser tab: "نون: تسوق أونلاين في مصر ..."
- open https://www.noon.com/egypt-ar/cart/ and read the tab: it shows the address only
- switch to English and open https://www.noon.com/egypt-en/cart/ and read the tab again

**Expected Result:**

The cart page has a title such as "عربة التسوق | نون" in Arabic and "Cart | noon" in English.

**Notes:** Possible cause to verify: the cart route never sets a document title while the other routes do; a saved link and a shared tab both lose their name.

### Attachments

*No screenshot could be captured.* The defect is the empty browser tab title, which a page screenshot does not include. Verified on 21 December 2026 that document.title is empty on both `https://www.noon.com/egypt-ar/cart/` and `https://www.noon.com/egypt-en/cart/`.

---

## BUG-09
### Payment-offer line on the product page mixes Arabic-Indic and Western digits on a page that otherwise uses Western digits

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Low |
| **Severity** | Low |
| **Area** | Product detail page - Number formatting |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the line is static so it shows on every visit |

**Description:**

Given the Arabic product page shows the price, the discount and the stock in Western digits (55222.00, خصم 6%, باقي 4 وحدات)

When the shopper reads the "خصم على الدفع" line under the delivery details

Then that line reads "خصم ٥٠٪ علي الفوائد لخطط الدفع حتي ٢٤ شهر" in Arabic-Indic digits, while the same offer on the cart banner reads "خصم 50% على فوائد خطط التقسيط حتى 60 شهر" in Western digits

**Steps:**

- open https://www.noon.com/egypt-ar/13-6-inch-macbook-air-mc7x4-apple-m2-chip-with-8-core-cpu-and-8-core-gpu-16gb-256gb-midnight-english-arabic-midnight/N70126482V/p/
- read the price block: 55222.00, 59000.00 and خصم 6%
- read the line headed "خصم على الدفع" under "تفاصيل التوصيل"
- add the product and open the cart, then compare the banner at the top of the cart

**Expected Result:**

One numeral style across the Arabic site, and the line spelled "حتى" with its final alef.

**Notes:** Possible cause to verify: this line is authored promo content rather than a formatted template, so it keeps whatever digits it was typed with. The same line also spells حتى as حتي. Worth checking the other promo blocks for the same mix.

### Attachments

![Payment offer line on the product page reading خصم ٥٠٪ with Arabic-Indic digits next to Western digits](evidence/bug-09-payment-offer-closeup.png)

Product page payment offer line on 21 December 2026: ٥٠٪ and ٢٤ in Arabic-Indic digits on a page whose prices use Western digits.

---

## BUG-10
### Cart order summary counts units and labels them as products

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Low |
| **Severity** | Low |
| **Area** | Cart - Pricing and totals |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the label follows the quantity on every attempt |

**Description:**

Given the cart holds one product with a quantity of 3

When the shopper reads the summary box at the top of the cart

Then it reads "ملخص الطلب 3 منتجات", counting three units and calling them three products

**Steps:**

- add one product to the cart
- increase its quantity to 3
- read the summary box at the top of the cart: "ملخص الطلب" over "3 منتجات"

**Expected Result:**

The summary counts the line items ("منتج واحد") or labels the number as units ("3 قطع").

**Notes:** Possible cause to verify: the summary sums quantities and reuses the products label; check whether the same string is used for one unit and for one line item.

### Attachments

![Cart order summary header reading 3 منتجات for one product at quantity 3](evidence/bug-10-cart-summary-closeup.png)

`https://www.noon.com/egypt-ar/cart/` on 21 December 2026: one product at quantity 3 is summarised as 3 منتجات.

---

## BUG-11
### Out-of-stock edition option on the product page gives no indication and links to the home page

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Low |
| **Area** | Product detail page - Variant selection |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reproducibility** | Consistent, the option behaved the same on every visit |

**Description:**

Given the MacBook Air page offers two editions under "الإصدار": نسخة الشرق الأوسط and نسخة عالمية

When the shopper clicks نسخة عالمية

Then nothing happens, no message and no out-of-stock label appears, and the option's link points at the site home page (https://www.noon.com/egypt-ar/) instead of the edition or a stock message

**Steps:**

- open https://www.noon.com/egypt-ar/13-6-inch-macbook-air-mc7x4-apple-m2-chip-with-8-core-cpu-and-8-core-gpu-16gb-256gb-midnight-english-arabic-midnight/N70126482V/p/
- find the "الإصدار" row with the two options
- click "نسخة عالمية"
- notice that the page does not change and no message appears
- open the option's link in a new tab, or copy its address, and see that it points at https://www.noon.com/egypt-ar/

**Expected Result:**

An unavailable edition is labelled as out of stock, or hidden, and its link never points at the home page.

**Notes:** Possible cause to verify: the edition is out of stock and the template falls back to the site root when the variant has no product URL, while the disabled style is applied without a visible label.

### Attachments

![Product page edition row with نسخة الشرق الأوسط selected and نسخة عالمية greyed out](evidence/bug-11-edition-option.png)

![Close-up of the edition row](evidence/bug-11-edition-option-closeup.png)

The edition row on the MacBook Air page, 21 December 2026: نسخة عالمية carries no label and its link target is `https://www.noon.com/egypt-ar/`.

---
