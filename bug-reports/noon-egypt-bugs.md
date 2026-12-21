# Bug Reports - noon Egypt: Search, Filters, Product Detail, Cart

| | |
| --- | --- |
| **Application** | noon Egypt, web |
| **URL** | https://www.noon.com/egypt-ar/ |
| **Type** | Manual, black box |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Reported** | 21 December 2026 |
| **Build** | Live production site |
| **Reports** | 5 |

Five defects found while testing search, the filter panel, the product detail page and the cart. Each report gives the exact steps so it can be re-run on any machine, and the steps end on the observation that shows the defect, ready for a screenshot.

| ID | Title | Status | Priority | Severity |
| --- | --- | --- | --- | --- |
| [BUG-01](#bug-01) | Price sort from low to high puts a 13,000 EGP laptop above 11,999 EGP products in the first card | Open | High | Medium |
| [BUG-02](#bug-02) | Search returns unrelated products and claims more than 100,000 results for a query with no matches | Open | High | High |
| [BUG-03](#bug-03) | Discount percentage differs between the product page (6%) and the cart (7%) for the same offer | Open | High | Medium |
| [BUG-04](#bug-04) | Price filter apply button reads "عرض التنائج" instead of "عرض النتائج" | Open | Medium | Low |
| [BUG-05](#bug-05) | OS version filter lists "ويندوز 10 هوم" twice and shows two checkboxes without a label | Open | Medium | Medium |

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
| **Reproducibility** | Consistent, seen on every attempt |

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

---

## BUG-02

### Search returns unrelated products and claims more than 100,000 results for a query with no matches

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

Then the page reports more than 100,000 results and lists a full grid of unrelated products, and no empty state or no-results message is shown

**Steps:**

- open https://www.noon.com/egypt-ar/
- type a string that matches no product in the search field, for example "ززززقققق"
- submit the search
- read the result count at the top of the page
- notice that the grid is full of products that have nothing to do with the query

**Expected Result:**

A query with no matches shows an empty state with a clear message and suggestions, the count reflects zero matches, and no unrelated products are listed.

**Notes:** Possible cause to verify: when the exact query finds nothing the search falls back to a broad match instead of returning zero. A relevance threshold before the fallback, or an empty state when the fallback has no related products, would fix it.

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
| **Reproducibility** | Consistent, seen on every attempt |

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

---
