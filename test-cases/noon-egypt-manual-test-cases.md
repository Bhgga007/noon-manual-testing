# Manual Test Cases - noon Egypt: Search, Filters, Product Detail, Cart

| | |
| --- | --- |
| **Application** | noon Egypt, web |
| **URL** | https://www.noon.com/egypt-ar/ |
| **Type** | Manual, black box, functional and UI |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP, Arabic site (https://www.noon.com/egypt-ar/) |
| **Scope** | Search and filters, product detail page, cart |
| **Out of scope** | Sign in, checkout and payment, order tracking, mobile apps |
| **Cases** | 74 in 12 sections |
| **Status** | All cases Not Run |

## How to read this file

Every case is **Not Run** and no result is recorded here: this file is the plan, and the run happens against a live site that changes daily. Actual results and evidence are filled in per case in `noon-egypt-manual-test-cases.xlsx`, which carries the same case IDs plus an execution summary (counts, pass rate excluding Not Run, counts by priority).

Cases whose Notes name a `BUG-xx` are the ones that touch an issue recorded in [`../bug-reports/noon-egypt-bugs.md`](../bug-reports/noon-egypt-bugs.md). The note says what to look for while executing that case; it is not a result recorded in advance.

## Coverage

| Section | Cases | High | Medium | Low |
| --- | ---: | ---: | ---: | ---: |
| Search: Results Page | 6 | 2 | 3 | 1 |
| Search: Sorting | 6 | 2 | 3 | 1 |
| Search: Price Range Filter | 6 | 2 | 4 | 0 |
| Search: Facet Filters | 8 | 2 | 6 | 0 |
| Search: Empty and Invalid Queries | 6 | 2 | 2 | 2 |
| Product Detail Page: Price and Discount | 6 | 3 | 3 | 0 |
| Product Detail Page: Stock and Quantity | 7 | 4 | 2 | 1 |
| Cart: Line Items | 6 | 4 | 2 | 0 |
| Cart: Pricing and Totals | 7 | 5 | 0 | 2 |
| Cart: Quantity Changes | 6 | 2 | 4 | 0 |
| Cross-Page Consistency | 4 | 2 | 2 | 0 |
| Localization and Display | 6 | 1 | 1 | 4 |
| **Total** | **74** | **31** | **32** | **11** |

## Traceability

| Bug | Covered by |
| --- | --- |
| BUG-01 - Price sort from low to high puts a 13,000 EGP laptop above 11,999 EGP products in the first card | TC-008 |
| BUG-02 - Search returns unrelated products and claims more than 100,000 results for a query with no matches | TC-027, TC-028 |
| BUG-03 - Discount percentage differs between the product page (6%) and the cart (7%) for the same offer | TC-035, TC-055, TC-063 |
| BUG-04 - Price filter apply button reads "عرض التنائج" instead of "عرض النتائج" | TC-018 |
| BUG-05 - OS version filter lists "ويندوز 10 هوم" twice and shows two checkboxes without a label | TC-023, TC-024 |
| BUG-06 - Cart quantity stops at 3 while the line still says 4 units are left in stock | TC-071 |
| BUG-07 - Prices lose the thousands separator on the product page and in the cart while the cards and the cart total keep it | TC-072 |
| BUG-08 - Cart page has no page title on the Arabic or the English site, so the browser tab shows the URL | TC-074 |
| BUG-09 - Payment-offer line on the product page mixes Arabic-Indic and Western digits on a page that otherwise uses Western digits | TC-073 |
| BUG-10 - Cart order summary counts units and labels them as products | TC-070 |
| BUG-11 - Out-of-stock edition option on the product page gives no indication and links to the home page | TC-069 |

---

## 1. Search: Results Page

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-001 | Search from the header opens the results page | High | High | A shopper is on the noon Egypt home page | The shopper types "لابتوب" in the search field and submits the search | The results page loads and shows a grid of products for that keyword | Not Run |  |
| TC-002 | Result count is displayed above the grid | Medium | Medium | A search returned matching products | The shopper views the top of the results page | A result count is shown and it matches the number of products the page reports | Not Run |  |
| TC-003 | Keyword is kept in the search field and the page heading | Medium | Low | A shopper submitted a search | The results page loads | The keyword stays in the search field and appears in the page heading | Not Run |  |
| TC-004 | Results match the searched keyword | High | High | A shopper searches for a specific product type | The shopper reviews the first page of results | The products shown are of the searched type, with no unrelated categories mixed in | Not Run |  |
| TC-005 | Suggestions appear while typing | Low | Low | A shopper focuses the search field | The shopper types the first characters of a keyword | Suggestions appear under the field and choosing one runs that search | Not Run |  |
| TC-006 | Search submits from the keyboard and from the search button | Medium | Medium | A keyword is typed in the search field | The shopper submits once with Enter and once with the search button | Both submit the same search and open the same results page | Not Run |  |

## 2. Search: Sorting

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-007 | Sort control shows the active option | Medium | Low | A shopper is on a results page | The shopper opens the sort control | The control shows the currently applied option (relevance by default) and lists the other options | Not Run |  |
| TC-008 | Sort by price from low to high | High | High | A search returned products with different prices | The shopper selects the price ascending option | Every card is priced lower than or equal to the card after it, from the first card to the last | Not Run | Look for BUG-01. On an exploratory pass the first card was a 13,000 EGP laptop shown above 11,999 EGP products while the rest of the page was in ascending order. Confirm on your machine and attach a screenshot. |
| TC-009 | Sort by price from high to low | High | High | A search returned products with different prices | The shopper selects the price descending option | Every card is priced higher than or equal to the card after it, from the first card to the last | Not Run |  |
| TC-010 | Sort survives opening a product and coming back | Medium | Medium | A results page is sorted by price | The shopper opens a product and then goes back to the results | The results return with the same sort still applied | Not Run |  |
| TC-011 | Sort and filters work together | Medium | Medium | A brand filter is applied on the results page | The shopper changes the sort option | The results stay filtered to that brand and are re-sorted, and the filter still shows as applied | Not Run |  |
| TC-012 | Returning to the default sort | Low | Low | A results page is sorted by price | The shopper selects the default relevance option | The original relevance order is restored and the sort control shows the default | Not Run |  |

## 3. Search: Price Range Filter

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-013 | Open the price range filter | High | High | A shopper is on a results page | The shopper opens the filters and expands the price range section | Minimum and maximum price fields are shown with an apply control | Not Run |  |
| TC-014 | Apply a valid price range | High | High | The price range filter is open | The shopper enters a minimum and a maximum that match products in the results and applies | Only products priced inside the range are listed and the result count drops to match | Not Run |  |
| TC-015 | Minimum higher than maximum | Medium | Medium | The price range filter is open | The shopper enters a minimum higher than the maximum and applies | The input is rejected with a clear message, or the two values are swapped; the page never shows an unexplained empty result | Not Run |  |
| TC-016 | Non-numeric input in the price fields | Medium | Medium | The price range filter is open | The shopper types letters or symbols into the minimum or the maximum field | The field takes digits only, or ignores the invalid characters, with no error page | Not Run |  |
| TC-017 | Clear the price range | Medium | Medium | A price range is applied and the results are narrowed | The shopper clears the price range | All products return and the result count goes back to its earlier value | Not Run |  |
| TC-018 | Apply button label is spelled correctly | Medium | Low | The price range filter is open with a valid range entered | The shopper reads the apply button | The button reads "عرض النتائج" | Not Run | Look for BUG-04. On an exploratory pass the button read "عرض التنائج", missing the ي. Confirm and attach a screenshot of the button. |

## 4. Search: Facet Filters

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-019 | Brand facet narrows the results | High | High | A search returned products from several brands | The shopper selects one brand in the brand facet | Only products of that brand are listed and the selected brand shows as applied | Not Run |  |
| TC-020 | Two brands in the same facet | Medium | Medium | The brand facet is open | The shopper selects a second brand without clearing the first | Products of both brands are listed and both options stay selected | Not Run |  |
| TC-021 | Two different facets combine | High | High | A brand filter is applied | The shopper applies a second facet such as the OS version | Results match both conditions at once and both filters show as applied | Not Run |  |
| TC-022 | Option counts next to facet options | Medium | Low | A facet is expanded | The shopper views its options | Each option shows a count, and the count of a selected option matches the number of products listed for it | Not Run |  |
| TC-023 | OS version facet filters laptops | Medium | Medium | A shopper searched in the laptops category and the OS version facet is available | The shopper selects a Windows version | Only laptops with that OS version are listed and the option stays selected | Not Run | Look for BUG-05. On an exploratory pass the option "ويندوز 10 هوم" was listed twice in this facet. Confirm and attach a screenshot. |
| TC-024 | Every filter checkbox has a visible label | Medium | Medium | A facet is expanded | The shopper reviews the options in the facet | Every checkbox has a readable label and no option is listed twice | Not Run | Look for BUG-05. On an exploratory pass two checkboxes in this facet rendered with no label at all. Confirm and attach a screenshot. |
| TC-025 | Clear all filters | Medium | Medium | Several filters are applied on the results page | The shopper clears all filters | The results return to the unfiltered set and every filter shows as cleared | Not Run |  |
| TC-026 | Applied filters stay after a refresh | Medium | Medium | A brand filter and a price range are applied | The shopper refreshes the page | The same filters are still applied and the same products are listed | Not Run |  |

## 5. Search: Empty and Invalid Queries

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-027 | Nonsense query shows an empty state | High | High | A shopper is on the search page | The shopper searches a string that matches no product, such as "ززززقققق" | An empty state is shown with a clear message and suggestions, and no products are listed | Not Run | Look for BUG-02. On an exploratory pass this query returned a full grid of unrelated products with no empty state. Confirm and attach a screenshot. |
| TC-028 | Result count for a query with no matches | High | Medium | A shopper searches a string that matches no product | The shopper reads the result count | The count reflects the real number of matches, which is zero, and is not a large invented number | Not Run | Look for BUG-02. On an exploratory pass the page claimed "more than 100,000 results" for a nonsense query. Confirm and attach a screenshot of the count. |
| TC-029 | Special characters in the query | Medium | Low | A shopper is on the search page | The shopper searches a string with symbols such as @#$% and quotation marks | The search completes with a normal empty or results state and no error page | Not Run |  |
| TC-030 | Very long query | Low | Low | A shopper is on the search page | The shopper pastes a very long string into the search field and submits | The query is handled, the layout does not break, and a normal state is shown | Not Run |  |
| TC-031 | Arabic keyword returns matching products | Medium | Medium | A shopper is on the search page of the Arabic site | The shopper searches an Arabic keyword such as "موبايل" | Matching products are listed and the Arabic keyword displays correctly in the heading | Not Run |  |
| TC-032 | Query with only spaces | Low | Low | A shopper is on the search page | The shopper submits a search field that contains only spaces | The search is blocked or treated as empty, with no error page and no unrelated result set | Not Run |  |

## 6. Product Detail Page: Price and Discount

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-033 | Price is shown with its currency | High | High | A shopper opened a product page | The shopper views the price block | The current price is shown together with the EGP currency label | Not Run |  |
| TC-034 | Original price is struck through next to the discounted price | High | Medium | A product is on offer | The shopper views the price block | The original price is struck through, the current price sits next to it, and both are readable | Not Run |  |
| TC-035 | Discount percentage matches the prices shown | High | High | A product is on offer and both prices are shown | The shopper compares the discount percentage with the two prices | The percentage equals the difference between the two prices as a share of the original price, rounded to the nearest whole percent | Not Run | Look for BUG-03. On an exploratory pass the page showed 6% while the two prices give 6.98%. Confirm and attach a screenshot of the price block. |
| TC-036 | Discount badge in the results matches the product page | Medium | Medium | A discounted product appears in the search results | The shopper opens it | The percentage on the results card is the same as the percentage on the product page | Not Run |  |
| TC-037 | Price does not change with quantity | Medium | Medium | A shopper is on a product page | The shopper increases the quantity | The unit price stays the same and only the quantity changes | Not Run |  |
| TC-038 | No discount shown on a product without an offer | Medium | Low | A product has no offer | The shopper views the price block | Only the current price is shown, with no struck-through price and no discount badge | Not Run |  |

## 7. Product Detail Page: Stock and Quantity

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-039 | In-stock product offers a quantity selector | High | High | A product is in stock | The shopper views the buy area | A quantity selector and an add to cart action are shown, with the selector starting at 1 | Not Run |  |
| TC-040 | Increase quantity within the available stock | High | High | A product is in stock and the quantity is 1 | The shopper increases the quantity a few times without passing the available stock | The quantity goes up by one each time and the control stays usable | Not Run |  |
| TC-041 | Quantity cannot pass the available stock | High | Medium | A product has a known limited stock | The shopper keeps increasing the quantity until the limit | The control stops at the stock limit, the plus control is disabled, and the maximum is stated | Not Run |  |
| TC-042 | Decrease quantity down to the minimum | Medium | Medium | The quantity is above 1 | The shopper decreases the quantity to the minimum | The quantity stops at 1 and the minus control is disabled at that point | Not Run |  |
| TC-043 | Out-of-stock product cannot be added | High | High | A product is out of stock | The shopper views the buy area | The add to cart action is disabled or absent and a stock message explains why | Not Run |  |
| TC-044 | Quantity resets after adding to cart | Low | Low | A shopper added a product to the cart with a quantity above 1 | The shopper views the product page again | The quantity selector is back at 1 | Not Run |  |
| TC-069 | Unavailable edition option is labelled and never leads to the home page | Medium | Medium | A product page offers more than one edition and one of them is unavailable | The shopper looks at the unavailable edition and clicks it | The option is labelled as out of stock or hidden, and its link never points at the site home page | Not Run | Look for BUG-11. On an exploratory pass نسخة عالمية did nothing when clicked, carried no label, and its link pointed at the home page. Confirm and attach a screenshot of the edition row. |

## 8. Cart: Line Items

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-045 | Add a product to the cart from the product page | High | High | A shopper is on an in-stock product page | The shopper selects add to cart | The product is added and the cart shows it as a line item with quantity 1 | Not Run |  |
| TC-046 | Cart badge shows the number of items | Medium | Medium | The cart is empty | The shopper adds two different products | The cart badge shows the total item count and matches the cart contents | Not Run |  |
| TC-047 | Line item shows the product details | High | High | The cart holds a product | The shopper views the line item | The line item shows the product image, name, unit price and quantity | Not Run |  |
| TC-048 | Remove a line item | High | High | The cart holds two products | The shopper removes one of them | That line item disappears, the other stays, and the totals recalculate | Not Run |  |
| TC-049 | Removing the last item shows the empty cart state | High | Medium | The cart holds exactly one product | The shopper removes it | The cart shows an empty state with a way back to shopping, with no broken totals or a stuck spinner | Not Run |  |
| TC-050 | Cart contents survive a page reload | Medium | Medium | The cart holds products | The shopper reloads the page | The same line items and quantities are still in the cart | Not Run |  |

## 9. Cart: Pricing and Totals

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-051 | Subtotal equals the sum of the line totals | High | High | The cart holds more than one line item | The shopper compares the subtotal with the line totals | The subtotal equals the sum of every line total, with no rounding drift | Not Run |  |
| TC-052 | Discount line shows the amount saved | High | Medium | The cart holds a discounted product | The shopper views the order summary | The discount is shown as an amount and matches the difference between the original and current prices | Not Run |  |
| TC-053 | Total equals subtotal minus discount plus delivery | High | High | The cart holds products and the order summary is visible | The shopper checks the total | The total equals the subtotal minus the discount plus any delivery fee shown, and the arithmetic is visible line by line | Not Run |  |
| TC-054 | Totals update after a quantity change | High | High | The cart holds a product | The shopper changes its quantity | The line total, subtotal, discount and total all update to the new quantity | Not Run |  |
| TC-055 | Cart discount percentage matches the product page | High | High | The cart holds a discounted product whose product page shows a percentage | The shopper compares the cart discount with the product page discount | Both show the same percentage for the same offer | Not Run | Look for BUG-03. On an exploratory pass the product page showed 6% while the cart showed 7% for the same offer, and the prices give 6.98%. Confirm both screens and attach a screenshot of each. |
| TC-056 | Currency and separators in the totals | Low | Low | The cart holds products priced above one thousand EGP | The shopper views the totals | Every amount uses the same currency label and the same thousands separator | Not Run |  |
| TC-070 | Order summary counts what it labels | Low | Low | The cart holds one product with a quantity of 3 | The shopper reads the order summary box | The summary says one product and three units, and never calls three units three products | Not Run | Look for BUG-10. On an exploratory pass the summary read "ملخص الطلب 3 منتجات" for one product at quantity 3. Confirm and attach a screenshot of the summary box. |

## 10. Cart: Quantity Changes

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-057 | Increase the quantity in the cart | High | High | A line item is in the cart with quantity 1 | The shopper increases its quantity | The quantity goes up, the line total and the cart totals follow, and the cart badge updates | Not Run |  |
| TC-058 | Decrease the quantity in the cart | High | High | A line item is in the cart with quantity above 1 | The shopper decreases its quantity | The quantity goes down by one, the totals follow, and the item stays in the cart | Not Run |  |
| TC-059 | Quantity cap in the cart matches the available stock | Medium | Medium | A line item has a known limited stock | The shopper keeps increasing the quantity in the cart | The quantity stops at the stock limit with a clear message, and the totals match the capped quantity | Not Run |  |
| TC-060 | Setting the quantity to zero removes the item | Medium | Low | A line item is in the cart with quantity 1 | The shopper decreases its quantity again | The item is removed or the shopper is asked to confirm removal, and the totals update | Not Run |  |
| TC-061 | Rapid clicks on the quantity controls | Medium | Medium | A line item is in the cart | The shopper clicks plus and minus repeatedly and quickly | The final quantity and the totals are consistent with the last click, with no stuck counter | Not Run |  |
| TC-071 | Quantity cap in the cart agrees with the stock message on the line | Medium | Medium | A line item says how many units are left in stock | The shopper increases the quantity until the plus control is disabled | The last reachable quantity equals the stock figure the line reports, or the line states a lower per-order limit | Not Run | Look for BUG-06. On an exploratory pass the line said 4 units were left while the plus control stopped at 3 with no message. Confirm and attach a screenshot of the line item. |

## 11. Cross-Page Consistency

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-062 | Price is the same in results, product page and cart | High | High | A product appears in the search results | The shopper opens it and then adds it to the cart | The price is identical on all three screens | Not Run |  |
| TC-063 | Discount is the same in results, product page and cart | High | High | A discounted product appears in the search results | The shopper opens it and adds it to the cart | The percentage and the saved amount agree on all three screens | Not Run | Look for BUG-03. On an exploratory pass the percentage changed between the product page and the cart for the same offer. Confirm across all three screens and attach a screenshot of each. |
| TC-064 | Going back keeps the search, filters and sort | Medium | Medium | A shopper filtered and sorted a results page and opened a product | The shopper uses the browser back button | The results return with the same keyword, filters and sort, at a sensible scroll position | Not Run |  |
| TC-072 | Thousands separators match across results, product page and cart | Medium | Low | A product priced above one thousand EGP appears in the results, on its product page and in the cart | The shopper compares the amounts on the three screens | Every amount uses the same thousands separator and the same number of decimals | Not Run | Look for BUG-07. On an exploratory pass the product page and the cart subtotal dropped the separator (55222.00, 177000.00) while the cards and the cart total kept it. Confirm and attach a screenshot of each screen. |

## 12. Localization and Display

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-065 | Arabic layout is right to left | High | Medium | The site is opened in its Arabic version | The shopper views the results, product page and cart | Text, prices and controls are laid out right to left with no clipped or overlapping elements | Not Run |  |
| TC-066 | English version labels are complete | Medium | Low | The site is opened in its English version | The shopper views the results, product page and cart | Labels are in English with no leftover Arabic strings outside product names | Not Run |  |
| TC-067 | Long product titles wrap without breaking the layout | Low | Low | A product with a very long title is in the results and in the cart | The shopper views it in both places | The title wraps or truncates cleanly with no overlap over the price or the controls | Not Run |  |
| TC-068 | Prices use the same numeral style on every page | Low | Low | A shopper moves from results to product page to cart | The shopper compares the price formatting | Digits, currency label and separators are formatted the same way on every page | Not Run |  |
| TC-073 | Numerals use one style on the Arabic site | Low | Low | The Arabic product page shows prices and discounts in Western digits | The shopper reads the payment-offer line under the delivery details | The line uses the same Western digits as the rest of the page, with no Arabic-Indic digits mixed in | Not Run | Look for BUG-09. On an exploratory pass the line read "خصم ٥٠٪ ... ٢٤ شهر" in Arabic-Indic digits. Confirm and attach a screenshot of the line. |
| TC-074 | Every page has a title in the browser tab | Low | Low | A shopper moves between the home page, a product page and the cart | The shopper reads the browser tab on each page | Every page has a title that names it in the language of the site, and no tab shows a bare address | Not Run | Look for BUG-08. On an exploratory pass the cart had no title in Arabic or in English. Confirm in both languages and attach a screenshot of the tab. |

