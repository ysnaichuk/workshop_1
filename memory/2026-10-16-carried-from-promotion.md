# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · moved to README "`CarriedFromPromotionId`" on 2026-12-10

Code that still treats the flag as "clone"; fix it when you work there:

- `PromotionActivitiesService.RevertApprovalAsync` refuses any flagged row, so an approved adopted activity can't be reverted.
- The comments on the `CarriedFromPromotionId == null` filters in `EmployeeActivitiesService` and `EmployeeActivityData` say the flag means a clone.
