# Test Plan - noon Egypt: Search, Filters, Product Detail, Cart

| | |
| --- | --- |
| **Application** | noon Egypt, web |
| **URL** | https://www.noon.com/egypt-ar/ (Arabic site), plus the English version reached from the site's language switcher |
| **Type** | Manual, black box, functional and UI |
| **Environment** | Desktop Chrome on Windows 11, guest session (no account), Egypt, currency EGP |
| **Test cases** | 68 cases in 12 sections, see [../test-cases/noon-egypt-manual-test-cases.md](../test-cases/noon-egypt-manual-test-cases.md) |
| **Defects** | 5 open, see [../bug-reports/noon-egypt-bugs.md](../bug-reports/noon-egypt-bugs.md) |
| **Status** | Cases written, none executed yet |

## Scope

The shopper journey before payment, in a guest session:

| Area | Cases | What is covered |
| --- | ---: | --- |
| Search: results page | 6 | Submitting a search, the results grid, result count, keyword handling |
| Search: sorting | 6 | Price ascending and descending, relevance, sort persistence, order across pages |
| Search: price range filter | 6 | Minimum and maximum entry, invalid ranges, applying and clearing the filter |
| Search: facet filters | 8 | Brand, category and OS version facets, multiple selections, option labels, clearing |
| Search: empty and invalid queries | 6 | No-match strings, special characters, very long input, empty submit |
| Product detail page: price and discount | 6 | Current and original price, discount badge, arithmetic, currency display |
| Product detail page: stock and quantity | 6 | In-stock, low-stock and out-of-stock states, quantity limits, add to cart |
| Cart: line items | 6 | Adding, removing, the badge count, duplicate adds, item details |
| Cart: pricing and totals | 6 | Line totals, subtotal, fees, discount in the cart, total arithmetic |
| Cart: quantity changes | 5 | Increase, decrease, zero, the stock cap, rapid clicks |
| Cross-page consistency | 3 | Price and discount agreeing across results, product page and cart, back navigation |
| Localization and display | 4 | Right-to-left layout, English labels, long titles, numeral formatting |

## Out of scope

- Sign in, account creation, and anything behind an account.
- Checkout and payment.
- Order tracking and the post-purchase side of the cart.
- The mobile apps.
- Load, stress, security and accessibility testing.

## Approach

Exploratory testing first, from the browser as a normal user, to map the flows and find defects. The five defects in the bug reports came out of that pass. The 68 cases are written from the coverage that pass produced, so each area of the site has a repeatable check rather than only a memory of what was clicked.

Each case is written as given, when, then, with a priority and a severity, so it can be executed by someone else without asking what was meant. Cases whose notes name a defect are the ones that touch it while executing.

Execution rules: one case at a time, in a fresh guest session where state matters, on the live site. A case that fails becomes a bug report with numbered steps that end on the observation showing the defect, the expected and actual result, and how many attempts reproduced it. A case that cannot be run is marked Blocked with the reason rather than left silent.

No load or stress testing, no scanning, no injection attempts, no automated tools beyond the browser and its developer tools.

## Environments

- Desktop Chrome on Windows 11, current stable version, at a standard desktop window size.
- Guest session, no account created and no sign-in.
- Egypt, currency EGP, on both the Arabic and the English version of the site.
- No test data submitted: no order placed, no personal details entered, the cart used with products only and left behind.

## Entry and exit criteria

Entry: the site is reachable and both language versions load; a guest can search, open a product and use the cart without an account; the areas in scope exist on the site as described above.

Exit: every case is executed or marked Blocked with a reason, every Fail is linked to a bug report, no case is left Not Run, and each filed defect has been re-checked once before it is reported as Open.

## Risks and notes

- **The site is live and not ours.** Content, prices, promotions and layout change without notice, so a result recorded today may not reproduce tomorrow. Every report names the date, the environment and the exact steps so a reviewer can retry it.
- **Personalization and experiments.** Two visitors can see different prices, badges or promoted cards, and a promoted slot at the top of a grid can look like a sort or filter failure. Reports that touch this say what to confirm instead of asserting a cause.
- **Stock and availability move.** Quantity and stock cases depend on a product that has a limit at that moment, so the case states what to look for, not a specific product.
- **No control over the environment.** The site's build, its third-party scripts and its regional routing cannot be pinned, so a defect cannot be tied to a version. The date of the run is the only anchor.
- **Guest session only.** Anything behind sign in, and anything after payment, is out of scope by design, not untested by oversight.
- **No test data created.** No orders are placed, so the cart is tested up to the point before checkout and no further.
- **Two languages.** The Arabic and English versions can differ in labels and formatting, so a label defect found in one is checked in the other before it is filed.
- **Third-party content.** Ads and sponsored products are part of the page and are tested as the shopper sees them, not as a separate system.
- **Testing a public site as a normal user only.** No account creation on another person's behalf, no data submitted, no traffic beyond ordinary browsing.

## Deliverables

- Test cases: [../test-cases/noon-egypt-manual-test-cases.md](../test-cases/noon-egypt-manual-test-cases.md) and the Excel workbook next to it.
- Bug reports: [../bug-reports/noon-egypt-bugs.md](../bug-reports/noon-egypt-bugs.md) and the Excel workbook next to it.
