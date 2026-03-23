# Open Fabric Studio UI Guide

---

## Application layout

After signing in, most pages share the same application shell:

- **Left sidebar** for primary navigation.
- **Top bar** for the current page title, discovery controls, connection state, and sign out.
- **Main content area** for the selected workflow.
- **Audit Log** and **Settings** links in the sidebar footer.

---

## 1. Login page

<img width="275" height="308" alt="login-page" src="https://github.com/user-attachments/assets/13ff6eb6-ca9d-4eee-ae1a-9de93e06730a" />

### Purpose
The Login page is the secure entry point into Open Fabric Studio. Users authenticate with their email address and password before they can access the network management workspace.

### What users can do here
- Enter an email address.
- Enter a password.
- Submit credentials to start a session.
- See an inline error message if authentication fails.

### When to use it
Use this page whenever a user needs to start a new session or re-authenticate after signing out.


---

## 2. Topology page

<img width="955" height="464" alt="topology-page" src="https://github.com/user-attachments/assets/b2155314-2ed9-47e9-9549-7c877880ada9" />


### Purpose
The Topology page is the main operational view for the live network. It combines the visual topology canvas with a side panel that shows either the full device list or details for the currently selected device.

### What users can do here
- View the discovered network graph on the topology canvas.
- Select a device from the canvas to inspect it.
- Review all devices in the side panel when nothing is selected.
- Open detailed device information for the selected node.

### Why this page matters
This is usually the first page operators use after login because it gives the fastest visual understanding of how switches are connected and which devices are currently in scope.


---

## 3. Network Devices page

<img width="956" height="467" alt="network-devices-page" src="https://github.com/user-attachments/assets/e3763819-07bb-4a6f-b331-40f677dc2b14" />

### Purpose
The Network Devices page is the switch registry and device administration workspace. It separates the page into a device list on the left and a detailed device panel on the right.

### What users can do here
- Browse the full switch inventory.
- Add a new managed network device.
- Edit an existing device.
- Delete a device from the registry.
- Review detailed information for the selected device.

### Why this page matters
Use this page when onboarding switches, updating management details, or confirming what has been entered into the system before discovery and deployment work begins.

---

## 4. Network Intent page

<img width="958" height="469" alt="network-intent-page" src="https://github.com/user-attachments/assets/9c53baf5-dbc4-489d-a420-1eed2737f43c" />

### Purpose
The Network Intent page defines the desired global network configuration for the fabric. It is the planning and staging workspace for configuration changes that affect multiple switches.

### Main tabs
- **VLANs**
- **SVIs**
- **Loopbacks**
- **IGMP**
- **PTP**
- **Inter-Switch Links**
- **QoS / DSCP**
- **DHCP**

### What users can do here
- Build and edit the target network intent.
- Stage pending changes before deployment.
- View staged changes and affected devices.
- Remove staged changes.
- Deploy staged changes to the network.
- Commit network configuration after deployment.

### Why this page matters
This page is the control center for change management. It helps teams define intended state first, review what will change, and then deploy in a controlled way.


---

## 5. Edge Config page

<img width="956" height="466" alt="edge-config-page" src="https://github.com/user-attachments/assets/4f2f9783-e48a-4821-88ff-d442c78f3eb9" />


### Purpose
The Edge Config page focuses on access or endpoint-facing interfaces. It helps users classify switch ports as edge ports, review excluded interfaces, and manage edge-specific intent separately from trunk and fabric links.

### What users can do here
- Review switch ports by device.
- Distinguish edge ports from intent-reserved interfaces.
- Open the edge-port modal to assign policies.
- Stage, deploy, and commit edge-port configuration changes.
- Review staged changes and deployment status.

### Why this page matters
This page is especially useful for assigning edge behavior consistently across access ports without changing inter-switch or logical fabric interfaces by mistake.


---

## 6. Edge Devices page

<img width="957" height="467" alt="edge-devices-page" src="https://github.com/user-attachments/assets/097a571f-2add-4ef1-9581-e99e4022bda6" />

### Purpose
The Edge Devices page is the endpoint inventory for devices connected to switch ports. It combines discovery data with operator-maintained metadata.

### What users can do here
- Review discovered edge devices grouped by attachment point.
- Search the endpoint inventory.
- Show or hide hidden devices.
- Refresh endpoint information, including ARP-backed data where available.
- Edit alias, device type, location, notes, and visibility.
- Remove edge devices from the inventory.

### Why this page matters
This page helps operators map real-world endpoints such as controllers, processors, or client devices to the physical switch ports they use.


---

## 7. Audit Log page

<img width="956" height="466" alt="audit-log-page" src="https://github.com/user-attachments/assets/688cb484-e3a7-4d44-80e0-19f6cfc6c764" />

### Purpose
The Audit Log page provides an operational history of system activity. It is intended for review, troubleshooting, and accountability.

### What users can do here
- Review logged actions and system events.
- Filter entries by category.
- Filter entries by severity.
- Clear active filters to return to the full event stream.

### Why this page matters
Use this page to confirm what happened, when it happened, and how severe the event was. It is especially useful after discovery runs, configuration changes, and deployments.


---

## 8. Settings page

<img width="953" height="466" alt="settings-page" src="https://github.com/user-attachments/assets/1a98c62c-2ef3-4c12-9360-a59b69a4b56c" />

### Purpose
The Settings page is the administrative workspace for platform behavior, import/export tasks, user management, and optional deployment controls.

### What users can do here
- Configure polling behavior and other system settings.
- Enable or disable debug mode.
- Manage custom OUI vendor mappings.
- Set default NETCONF credentials.
- Export configuration bundles.
- Import saved configuration bundles.
- Manage users, passwords, and roles.
- Open deployment settings.
- Access debug tools when enabled and authorized.

### Why this page matters
This page centralizes day-two administration tasks that affect how the platform behaves, how it authenticates, and how the environment is maintained over time.


---

## 9. Debug Device Inventory page

<img width="956" height="467" alt="debug-device-inventory-page" src="https://github.com/user-attachments/assets/3081664b-d68c-433c-a8a0-c92b42292e8f" />

### Purpose
The Debug Device Inventory page is an admin-only maintenance view for inspecting raw device rows stored in the database.

### Access notes
- Intended for **administrators only**.
- Only useful when **debug mode** is enabled in Settings.

### What users can do here
- Review raw database device records.
- See potentially stale records.
- Inspect credential, port, and topology-link counts.
- Delete obsolete device rows that require manual cleanup.
- Refresh the inventory view.

### Why this page matters
This page is mainly for troubleshooting data hygiene problems, stale inventory entries, or unexpected backend state after testing and discovery cycles.

---

## Navigation summary

| Page | Primary use |
| --- | --- |
| Login | Start an authenticated session |
| Topology | Visualize the discovered network and inspect selected devices |
| Network Devices | Manage switch inventory |
| Network Intent | Define, stage, deploy, and commit global configuration intent |
| Edge Config | Manage endpoint-facing port intent |
| Edge Devices | Review and curate discovered endpoint inventory |
| Audit Log | Review historical actions and system events |
| Settings | Administer system behavior, users, and configuration bundles |
| Debug Device Inventory | Perform admin-only cleanup and raw device troubleshooting |

---



