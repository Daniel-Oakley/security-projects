# Salesforce: Eliminate BYOD Access

## Goal

Reduce and ultimately eliminate Bring Your Own Device (BYOD) access to Salesforce for AVB associates. Phase 1 focuses on blocking mobile device access.

## Phase 1: Block Mobile Devices

### Objective
Prevent personal mobile devices from accessing Salesforce.

### Tasks
- [ ] Audit current mobile access - identify who is using Salesforce mobile and on what devices
- [ ] Review Salesforce login history for mobile user agents
- [ ] Document current Connected App settings and mobile policies
- [ ] Define policy for blocking mobile access (session settings, IP restrictions, Connected Apps)
- [ ] Draft communication to affected users and management
- [ ] Implement blocking controls in Salesforce
- [ ] Monitor for bypass attempts
- [ ] Confirm enforcement and close phase

### Implementation Options
1. **Connected Apps** - Disable or restrict the Salesforce Mobile App connected app
2. **Login IP Ranges** - Restrict profiles to corporate IP ranges only (blocks all off-network including mobile)
3. **Session Settings** - Lock sessions to the IP address from which they originated
4. **Device Restrictions** - Use Salesforce mobile device management policies
5. **Custom Login Flows** - Add device-type checks to login flows

### Considerations
- Impact on associates who rely on mobile access for field work or after-hours
- Exception process for roles that genuinely need mobile access
- Timeline for communicating the change before enforcement
- Whether to do a soft block (warning) before hard block

## Phase 2: Full BYOD Elimination (Future)

- [ ] Extend restrictions to personal laptops/desktops
- [ ] Require corporate-managed devices only
- [ ] Integrate with Zscaler ZIA for network-level enforcement
- [ ] Define hardware provisioning plan for associates who currently use personal devices

## Status

| Phase | Status | Target Date |
|-------|--------|-------------|
| Phase 1 - Block Mobile | Planning | TBD |
| Phase 2 - Full BYOD Elimination | Not Started | TBD |

## Notes

- Keep task tracking in this file, not GitHub Issues
