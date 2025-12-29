# Risks

This section identifies the main technical, usability, and design risks associated with the Alertly project, along with mitigation strategies.

---

## Risk: Incorrect Billing or Reminder Calculations
Subscription billing cycles vary (monthly, yearly, custom intervals), which may lead to incorrect reminders or cost calculations.

**Mitigation:**
- Clearly defined billing models
- Explicit handling of edge cases (leap years, month length variations)
- Unit and integration tests covering date logic

---

## Risk: User Error in Manual Data Entry
Since subscription data is entered manually, incorrect dates or amounts could reduce reminder accuracy.

**Mitigation:**
- Input validation on all fields
- Predefined billing frequency options
- Confirmation previews before saving subscriptions

---

## Risk: Limited Scalability
The local-first architecture limits multi-device synchronization and scalability.

**Mitigation:**
- Documented as a deliberate design trade-off
- System designed to be extendable if cloud sync is added in the future
