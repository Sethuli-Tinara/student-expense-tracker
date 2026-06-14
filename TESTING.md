# Manual verification

1. Set a monthly budget of 100.00.
2. Add a food expense of 12.50. Verify total 12.50 and remaining budget 87.50.
3. Refresh and check that the expense and budget remain.
4. Search for a nonmatching description and check the empty result.
5. Clear the search and filter by another category, then by Food.
6. Add an expense in another month and check that months have separate totals.
7. Export a month containing expenses and inspect the CSV columns.
8. Reject empty, whitespace-only, zero and negative expense inputs.
9. Change currency and confirm labels change while amounts remain the same.
10. Delete an expense and verify totals update.
11. Check keyboard navigation, dialog close controls and narrow layouts.

## Validation performed

JavaScript syntax passed `node --check app.js`. Browser checks covered budget entry, expense entry, arithmetic, persistence after refresh, search empty results, and deletion. Other checklist items describe recommended manual checks.
