# Flow warnings come from one place

2026-10-27 · verified 2026-12-10

Every warning shown or counted (flows list, flow page, Flows banner, the Settings count via `IOnboardingFlowWarnings`) comes from `FlowWarnings.Build` with `OnboardingFlowData.LoadWarningContext()`. Don't count warnings with a separate query: the Settings count once did, skipped a kind, and disagreed with the banner (IPR-4047, IPR-4077).
