# Change Request Automation

**Platform:** FreshService | **Logic:** Power Fx | **Integrations:** REST API (child ticket creation)

## Overview
Automated the end-to-end processing of HR change requests across two organizational entities, eliminating manual routing and reducing handoff delays.

## What It Does
- Dynamically routes requests based on employee domain and change type
- Triggers approval email notifications to the appropriate approvers
- Auto-assigns tickets to the correct agent group
- Creates child tickets via API calls for complex multi-department changes (e.g., Demotion, Title Change, Termination)
- Uses Power Fx expressions to handle conditional validation logic

## Change Types Supported
Awards, Adjustment, Bonus/Incentive, Pursuit of Education, Demotion, Title Change, Transfer, Termination, and more

## Impact
Standardized change request handling across the organization, reduced manual handoffs, and ensured all required departments (IS, HR, Risk/Safety, Talent Acquisition) are automatically engaged.
