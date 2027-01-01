# Fix log - Task 2: Bug-Fix Sprint with a Fix Log

Nadipaar Ferry Co-operative website, repaired during a maintenance sprint.

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
|---|---|---|---|---|---|
| WEB-106 | Fixed | css/style.css line 84: .status-list .badge set a green background and came after .badge.delayed and .badge.cancelled at the same specificity, so the later rule won. | css/style.css: removed background and color from .status-list .badge so each status colour applies. | Running green, Delayed amber, Cancelled red, at 360px and on desktop. | https://github.com/Ballan1701/Nadipaar-website/commit/d24a3eef8f8d4124721ea82006563bb68f3bddfb |
| WEB-107 | Fixed | css/style.css line 110: width 100% with a fixed height of 260px forced the 1200x800 photo out of shape. | css/style.css: changed height 260px to height auto. | Photo keeps its own ratio on phone, tablet and laptop. | https://github.com/Ballan1701/Nadipaar-website/commit/01ca4032ac2254e880679db4b8cfde1a318810eb |
| WEB-108 | Fixed | jetties.html: the Lohapul section carried id="kaithi-ghat", a duplicate of the section above, so #lohapul had no target. | jetties.html: changed that section's id to lohapul. | Tapping Lohapul in the jump list scrolls to its section. | https://github.com/Ballan1701/Nadipaar-website/commit/c58caf8eb0629e3bb10870d6a949e5ab8c1b4a2d |
| WEB-110 | Fixed | js/next-ferry.js: format() returned hour and minute with no padding, so 07:00 printed as 7:0. | js/next-ferry.js: padded both values with padStart(2, '0'). | Next boat times read 07:00 and 06:40. | https://github.com/Ballan1701/Nadipaar-website/commit/ffb394a127644c5e6c47eefd4c39c9c83f939988 |
| WEB-112 | Fixed | fares.html: the title was the placeholder "Untitled" and there was no meta description, so the tab and link preview had no name. | fares.html: set a real page title and a one-line meta description. | The browser tab and the shared link show the Fares title and description. | https://github.com/Ballan1701/Nadipaar-website/commit/bdbcf4cf762cb6de3bbfaba5dc558501daefbe02 |

