# Screen Responsibility and Role Visibility Atlas

**Status:** `DECIDED`  
**Domain:** `17-product-information-architecture-ux-flows-and-cross-app-design-foundation`  
**Surface count:** 50

This atlas documents conceptual product surfaces — not visual layout, routes or components.

## Screen Responsibility Principle

Every surface defines: purpose, permitted and prohibited actions, required context, key states, privacy boundary and related requirements. No surface has unlimited responsibility — `DECIDED`.

---

## Customer App Surfaces

### SURF-CUST-001 — Customer App Launch and State Restoration

| Field | Value |
|-------|-------|
| **Product surface** | Customer App root |
| **Primary actor** | Customer |
| **Allowed roles** | Authenticated or guest per policy |
| **Entry conditions** | App cold or warm start |
| **Primary purpose** | Restore session and route to valid default surface |
| **Required context** | Session token; last tab if persisted — OQ-IAUX-001 |
| **Visible information categories** | Loading or restored home state |
| **Permitted actions** | Continue to tab; re-auth if required |
| **Prohibited actions** | Expose internal ops; auto-book |
| **Key states** | First use; session expired |
| **Empty-state rule** | N/A |
| **Error-state rule** | Connectivity degraded without false auth |
| **Privacy boundary** | No internal data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-001 |
| **Related scenarios** | SCN-IAUX-001 |
| **Open decisions** | None |

### SURF-CUST-002 — من Hub

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من tab |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Customer selects من tab |
| **Primary purpose** | Action-first personal hub |
| **Required context** | Customer account; active bookings and actions |
| **Visible information categories** | Next Appointment; Active Actions; Rebook; History; Favourites; Routines |
| **Permitted actions** | Open details; start Rebook; act on active items |
| **Prohibited actions** | Account settings duplication; internal Provider data; marketing feed |
| **Key states** | Active items; empty sections |
| **Empty-state rule** | Per-section empty with recovery paths |
| **Error-state rule** | Partial load with retry |
| **Privacy boundary** | Customer own data only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-002; FR-IAUX-007 |
| **Related scenarios** | SCN-IAUX-010; SCN-IAUX-011 |
| **Open decisions** | OQ-IAUX-003 |

### SURF-CUST-003 — Next Appointment Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من Next Appointment |
| **Primary purpose** | View and manage upcoming confirmed appointment |
| **Required context** | Appointment ID |
| **Visible information categories** | Provider; Branch; Professional; service; time; status |
| **Permitted actions** | Directions; reschedule entry; cancel per policy; support |
| **Prohibited actions** | Provider internal notes |
| **Key states** | Confirmed; change pending |
| **Empty-state rule** | N/A when opened from valid card |
| **Error-state rule** | Stale appointment refresh |
| **Privacy boundary** | Own appointment only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-002 |
| **Related scenarios** | SCN-IAUX-010 |
| **Open decisions** | None |

### SURF-CUST-004 — Active Action Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من Active section |
| **Primary purpose** | Complete customer-required action |
| **Required context** | Action type: change; proposal; waitlist; support; review |
| **Visible information categories** | Action-specific summary and controls |
| **Permitted actions** | Accept; decline; respond per Domain 10/12 |
| **Prohibited actions** | Bypass validation; chat-only consultation |
| **Key states** | Pending; expired |
| **Empty-state rule** | N/A |
| **Error-state rule** | Expired action moves to historical |
| **Privacy boundary** | Own actions only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-007 |
| **Related scenarios** | SCN-IAUX-011; SCN-IAUX-012 |
| **Open decisions** | None |

### SURF-CUST-005 — Service History

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من section |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من scroll |
| **Primary purpose** | Historical appointment reference |
| **Required context** | Customer ID |
| **Visible information categories** | Past visits; service; Provider; date |
| **Permitted actions** | Open detail; Rebook entry |
| **Prohibited actions** | Primary tab promotion; Provider finance data |
| **Key states** | Empty history |
| **Empty-state rule** | First-use guidance |
| **Error-state rule** | Load retry |
| **Privacy boundary** | Own history |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-036 |
| **Related scenarios** | SCN-IAUX-010 |
| **Open decisions** | None |

### SURF-CUST-006 — Rebook Entry

| Field | Value |
|-------|-------|
| **Product surface** | Customer App flow entry |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من or post-appointment context |
| **Primary purpose** | Start revalidated return booking |
| **Required context** | Prior appointment reference |
| **Visible information categories** | Prior context summary before revalidation |
| **Permitted actions** | Continue if valid; view alternatives |
| **Prohibited actions** | Silent clone of old booking |
| **Key states** | Valid; partial invalid; invalid |
| **Empty-state rule** | N/A |
| **Error-state rule** | Revalidation failure paths |
| **Privacy boundary** | Own data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-009 |
| **Related scenarios** | SCN-IAUX-013; SCN-IAUX-014 |
| **Open decisions** | None |

### SURF-CUST-007 — Favourites

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من section |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من |
| **Primary purpose** | Access saved Providers, Branches, Professionals |
| **Required context** | Favourite list |
| **Visible information categories** | Favourite entities |
| **Permitted actions** | Open detail; remove favourite |
| **Prohibited actions** | Standalone primary tab |
| **Key states** | Empty favourites |
| **Empty-state rule** | Discovery encouragement |
| **Error-state rule** | Load retry |
| **Privacy boundary** | Customer-controlled list |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-010 |
| **Related scenarios** | SCN-IAUX-015 |
| **Open decisions** | OQ-IAUX-011 |

### SURF-CUST-008 — Routine Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من Routines |
| **Primary purpose** | Manage Beauty Routine and reminders |
| **Required context** | Routine ID |
| **Visible information categories** | Routine schedule; linked service context |
| **Permitted actions** | Enable; pause; remove |
| **Prohibited actions** | Provider configuration |
| **Key states** | Active; paused |
| **Empty-state rule** | Setup prompt |
| **Error-state rule** | Save retry |
| **Privacy boundary** | Customer routine data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-011 |
| **Related scenarios** | SCN-IAUX-016 |
| **Open decisions** | OQ-IAUX-012 |

### SURF-CUST-009 — خدمات Tab Root

| Field | Value |
|-------|-------|
| **Product surface** | Customer App خدمات tab |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Customer selects خدمات |
| **Primary purpose** | Own map-first discovery and booking entry |
| **Required context** | Location or city fallback |
| **Visible information categories** | Map; search; filters; sheet entry |
| **Permitted actions** | Search; filter; open detail; start book |
| **Prohibited actions** | Unpublished entities; standalone map tab |
| **Key states** | Location denied; results; low supply |
| **Empty-state rule** | N/A at root |
| **Error-state rule** | Discovery API failure recovery |
| **Privacy boundary** | Public discovery data only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-003 |
| **Related scenarios** | SCN-IAUX-001; SCN-IAUX-002 |
| **Open decisions** | None |

### SURF-CUST-010 — Map Discovery Surface

| Field | Value |
|-------|-------|
| **Product surface** | Customer App خدمات |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Default خدمات canvas |
| **Primary purpose** | Spatial discovery of bookable entities |
| **Required context** | Map viewport; city |
| **Visible information categories** | Pins; viewport; city indicator |
| **Permitted actions** | Pan; zoom; search this area |
| **Prohibited actions** | Paid ranking V1; home service |
| **Key states** | No permission fallback |
| **Empty-state rule** | Low supply messaging on map |
| **Error-state rule** | Map tile degradation |
| **Privacy boundary** | Public locations only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-003; FR-IAUX-004 |
| **Related scenarios** | SCN-IAUX-001 |
| **Open decisions** | None |

### SURF-CUST-011 — Search and Filter Surface

| Field | Value |
|-------|-------|
| **Product surface** | Customer App خدمات |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Search bar or filter controls |
| **Primary purpose** | Text and criteria discovery |
| **Required context** | Query; filters |
| **Visible information categories** | Search input; quick and advanced filters |
| **Permitted actions** | Apply filters; clear |
| **Prohibited actions** | Search as primary tab |
| **Key states** | No results |
| **Empty-state rule** | Recovery suggestions |
| **Error-state rule** | Search failure |
| **Privacy boundary** | No search history exposure to Providers — OQ-IAUX-008 |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-005; FR-IAUX-003 |
| **Related scenarios** | SCN-IAUX-002 |
| **Open decisions** | OQ-IAUX-006; OQ-IAUX-008 |

### SURF-CUST-012 — Results Bottom Sheet

| Field | Value |
|-------|-------|
| **Product surface** | Customer App خدمات |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Map search results |
| **Primary purpose** | Compare and select discovery matches |
| **Required context** | Result set |
| **Visible information categories** | Comparable Provider/Branch/Professional cards |
| **Permitted actions** | Select; open detail; favourite |
| **Prohibited actions** | Force pin-only comparison |
| **Key states** | Single vs multiple results |
| **Empty-state rule** | No results recovery |
| **Error-state rule** | Stale results refresh |
| **Privacy boundary** | Public eligibility only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-037 |
| **Related scenarios** | SCN-IAUX-003 |
| **Open decisions** | None |

### SURF-CUST-013 — Provider Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App discovery child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From sheet or map |
| **Primary purpose** | Evaluate Provider Organisation |
| **Required context** | Provider ID |
| **Visible information categories** | Profile; branches; services; portfolio public content |
| **Permitted actions** | Favourite; start book or consultation |
| **Prohibited actions** | Internal verification notes |
| **Key states** | Unavailable Provider |
| **Empty-state rule** | N/A |
| **Error-state rule** | Not found |
| **Privacy boundary** | Public profile boundary |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-038 |
| **Related scenarios** | SCN-IAUX-004 |
| **Open decisions** | OQ-IAUX-010 |

### SURF-CUST-014 — Branch Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App discovery child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From Provider or map |
| **Primary purpose** | Evaluate Branch or public location |
| **Required context** | Branch ID |
| **Visible information categories** | Location; hours; services; Professionals |
| **Permitted actions** | Book; favourite |
| **Prohibited actions** | Unpublished branch |
| **Key states** | Closed or unavailable |
| **Empty-state rule** | N/A |
| **Error-state rule** | Not found |
| **Privacy boundary** | Public branch data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-038 |
| **Related scenarios** | SCN-IAUX-004 |
| **Open decisions** | OQ-IAUX-010 |

### SURF-CUST-015 — Professional Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App discovery child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From Branch or search |
| **Primary purpose** | Evaluate Professional |
| **Required context** | Professional ID |
| **Visible information categories** | Public profile; services; portfolio |
| **Permitted actions** | Select for booking; favourite |
| **Prohibited actions** | Private schedule of others |
| **Key states** | Unavailable Professional |
| **Empty-state rule** | N/A |
| **Error-state rule** | Not found |
| **Privacy boundary** | Public professional data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-038 |
| **Related scenarios** | SCN-IAUX-004 |
| **Open decisions** | OQ-IAUX-010 |

### SURF-CUST-016 — Service Detail

| Field | Value |
|-------|-------|
| **Product surface** | Customer App discovery child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From Provider/Branch/Professional |
| **Primary purpose** | Understand offering before book |
| **Required context** | Service Offering ID |
| **Visible information categories** | Price range; duration; mode; Add-ons summary |
| **Permitted actions** | Start Instant Booking or Consultation |
| **Prohibited actions** | Stale price as guaranteed |
| **Key states** | Consultation-only vs instant |
| **Empty-state rule** | N/A |
| **Error-state rule** | Offering withdrawn |
| **Privacy boundary** | Public catalogue |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-012; FR-IAUX-013 |
| **Related scenarios** | SCN-IAUX-005 |
| **Open decisions** | None |

### SURF-CUST-017 — Instant Booking Review

| Field | Value |
|-------|-------|
| **Product surface** | Customer App booking flow |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Final step before confirm |
| **Primary purpose** | Review full booking context before validation |
| **Required context** | Full selection context |
| **Visible information categories** | Provider; Branch; Professional; service; Add-ons; price; duration; slot |
| **Permitted actions** | Confirm; go back to edit |
| **Prohibited actions** | Confirm without revalidation |
| **Key states** | Stale context |
| **Empty-state rule** | N/A |
| **Error-state rule** | Validation failure |
| **Privacy boundary** | Own booking draft |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-008; FR-IAUX-014 |
| **Related scenarios** | SCN-IAUX-005; SCN-IAUX-035 |
| **Open decisions** | None |

### SURF-CUST-018 — Consultation Request

| Field | Value |
|-------|-------|
| **Product surface** | Customer App consultation flow |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From service detail |
| **Primary purpose** | Submit structured consultation |
| **Required context** | Service; Provider; Branch |
| **Visible information categories** | Form fields; optional private images |
| **Permitted actions** | Submit structured request |
| **Prohibited actions** | Open chat; public image upload |
| **Key states** | Validation errors |
| **Empty-state rule** | N/A |
| **Error-state rule** | Submit failure |
| **Privacy boundary** | Private images not Portfolio |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-013 |
| **Related scenarios** | SCN-IAUX-008 |
| **Open decisions** | None |

### SURF-CUST-019 — Consultation Proposal Review

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من or flow |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Active action or notification |
| **Primary purpose** | Accept or decline Provider proposal |
| **Required context** | Consultation proposal ID |
| **Visible information categories** | Proposed terms; price; timing |
| **Permitted actions** | Accept with revalidation; decline |
| **Prohibited actions** | Bypass availability on accept |
| **Key states** | Expired proposal |
| **Empty-state rule** | N/A |
| **Error-state rule** | Accept validation failure |
| **Privacy boundary** | Private consultation thread |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-013 |
| **Related scenarios** | SCN-IAUX-009 |
| **Open decisions** | None |

### SURF-CUST-020 — Booking Confirmation Outcome

| Field | Value |
|-------|-------|
| **Product surface** | Customer App booking flow terminal |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | After confirm attempt |
| **Primary purpose** | Communicate success or failure clearly |
| **Required context** | Booking attempt result |
| **Visible information categories** | Confirmation details or error category |
| **Permitted actions** | Go to من; retry; change selection |
| **Prohibited actions** | False success on failure |
| **Key states** | Success; failure; ambiguous network |
| **Empty-state rule** | N/A |
| **Error-state rule** | Explicit failure copy |
| **Privacy boundary** | Customer booking only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-014 |
| **Related scenarios** | SCN-IAUX-036 |
| **Open decisions** | None |

### SURF-CUST-021 — Booking Change Review

| Field | Value |
|-------|-------|
| **Product surface** | Customer App من child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Provider-initiated change active action |
| **Primary purpose** | Review and respond to booking change |
| **Required context** | Change proposal ID |
| **Visible information categories** | Original vs proposed |
| **Permitted actions** | Accept; decline per policy |
| **Prohibited actions** | Silent apply |
| **Key states** | Pending; expired |
| **Empty-state rule** | N/A |
| **Error-state rule** | Stale change refresh |
| **Privacy boundary** | Own booking |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-007 |
| **Related scenarios** | SCN-IAUX-011 |
| **Open decisions** | None |

### SURF-CUST-022 — Notification Inbox Entry

| Field | Value |
|-------|-------|
| **Product surface** | Customer App contextual |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From من; حساب کاربری; or header — OQ-IAUX-003 |
| **Primary purpose** | List and open notifications |
| **Required context** | Notification feed |
| **Visible information categories** | Notification items with priority |
| **Permitted actions** | Open linked context |
| **Prohibited actions** | Primary tab |
| **Key states** | Empty inbox |
| **Empty-state rule** | No notifications message |
| **Error-state rule** | Deep link unavailable |
| **Privacy boundary** | Own notifications |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-015 |
| **Related scenarios** | SCN-IAUX-033 |
| **Open decisions** | OQ-IAUX-003 |

### SURF-CUST-023 — حساب کاربری Root

| Field | Value |
|-------|-------|
| **Product surface** | Customer App account tab |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | Customer selects حساب کاربری |
| **Primary purpose** | Account-level management entry |
| **Required context** | Customer account |
| **Visible information categories** | Profile; prefs; security; help links |
| **Permitted actions** | Navigate to account sub-areas |
| **Prohibited actions** | Primary appointment history; active booking mgmt |
| **Key states** | N/A |
| **Empty-state rule** | N/A |
| **Error-state rule** | Load retry |
| **Privacy boundary** | Own account |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-006 |
| **Related scenarios** | SCN-IAUX-017 |
| **Open decisions** | None |

### SURF-CUST-024 — Profile and Preferences

| Field | Value |
|-------|-------|
| **Product surface** | Customer App account child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From حساب کاربری |
| **Primary purpose** | Edit profile and notification preferences |
| **Required context** | Customer profile |
| **Visible information categories** | Editable profile fields; notification toggles |
| **Permitted actions** | Save preferences |
| **Prohibited actions** | Hide active case urgency |
| **Key states** | N/A |
| **Empty-state rule** | N/A |
| **Error-state rule** | Save failure |
| **Privacy boundary** | Own prefs |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-006 |
| **Related scenarios** | SCN-IAUX-017 |
| **Open decisions** | OQ-IAUX-003 |

### SURF-CUST-025 — Privacy and Security

| Field | Value |
|-------|-------|
| **Product surface** | Customer App account child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From حساب کاربری |
| **Primary purpose** | Session, security and privacy controls |
| **Required context** | Auth session |
| **Visible information categories** | Security settings; privacy controls; session info |
| **Permitted actions** | Manage security; sign out |
| **Prohibited actions** | Internal risk scores |
| **Key states** | Recovery required |
| **Empty-state rule** | N/A |
| **Error-state rule** | Security action failure |
| **Privacy boundary** | High-risk actions audited — Domain 15 |
| **Audit boundary** | Security events logged |
| **Related requirements** | FR-IAUX-006; FR-IAUX-035 |
| **Related scenarios** | SCN-IAUX-018 |
| **Open decisions** | None |

### SURF-CUST-026 — Support Entry

| Field | Value |
|-------|-------|
| **Product surface** | Customer App account child |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From حساب کاربری Help |
| **Primary purpose** | Start or continue support interaction |
| **Required context** | Support channel |
| **Visible information categories** | Help topics; case list entry |
| **Permitted actions** | Open case; submit issue |
| **Prohibited actions** | Replace من for active urgent cases |
| **Key states** | No open cases |
| **Empty-state rule** | Help content |
| **Error-state rule** | Submit failure |
| **Privacy boundary** | Own cases only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-016 |
| **Related scenarios** | SCN-IAUX-019 |
| **Open decisions** | OQ-IAUX-004 |

### SURF-CUST-027 — Account Recovery and Deletion Request Entry

| Field | Value |
|-------|-------|
| **Product surface** | Customer App account high-risk |
| **Primary actor** | Customer |
| **Allowed roles** | Customer |
| **Entry conditions** | From privacy/security area |
| **Primary purpose** | Initiate recovery or deletion request |
| **Required context** | Identity state |
| **Visible information categories** | Controlled flow steps |
| **Permitted actions** | Submit per Domain 14/15 |
| **Prohibited actions** | Instant deletion without process |
| **Key states** | Verification pending |
| **Empty-state rule** | N/A |
| **Error-state rule** | Controlled failure |
| **Privacy boundary** | No internal ops notes |
| **Audit boundary** | Required per Domain 15 |
| **Related requirements** | FR-IAUX-006 |
| **Related scenarios** | SCN-IAUX-018 |
| **Open decisions** | None |


---

## Provider App Surfaces

### SURF-PROV-001 — Provider Setup Mode

| Field | Value |
|-------|-------|
| **Product surface** | Provider App state-aware root |
| **Primary actor** | Provider-side user |
| **Allowed roles** | Owner; Manager typically |
| **Entry conditions** | Org Draft; Pending Verification; Changes Requested |
| **Primary purpose** | Guide onboarding and publication readiness |
| **Required context** | Organisation state |
| **Visible information categories** | Checklist; progress; verification status; next action |
| **Permitted actions** | Complete setup tasks; submit verification |
| **Prohibited actions** | Empty live dashboard as primary |
| **Key states** | Draft; pending; changes requested |
| **Empty-state rule** | N/A in setup |
| **Error-state rule** | Submit failure |
| **Privacy boundary** | Org setup data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-020 |
| **Related scenarios** | SCN-IAUX-020 |
| **Open decisions** | OQ-IAUX-017 |

### SURF-PROV-002 — Today Operations

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Today |
| **Primary actor** | Owner; Manager |
| **Allowed roles** | Owner; Manager |
| **Entry conditions** | Live ops; Today tab |
| **Primary purpose** | Daily operational command for Organisation/Branch |
| **Required context** | Branch scope; role |
| **Visible information categories** | Appointments; arrivals; conflicts; consultations |
| **Permitted actions** | Operational actions per role |
| **Prohibited actions** | Full accounting; HR CRM |
| **Key states** | Empty today; conflicts |
| **Empty-state rule** | Calendar link |
| **Error-state rule** | Load retry |
| **Privacy boundary** | Branch operational data only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-018 |
| **Related scenarios** | SCN-IAUX-021 |
| **Open decisions** | None |

### SURF-PROV-003 — Reception Desk

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Today |
| **Primary actor** | Reception |
| **Allowed roles** | Reception |
| **Entry conditions** | Today tab as Reception |
| **Primary purpose** | Front-desk queue and check-in |
| **Required context** | Branch ID |
| **Visible information categories** | Arrivals; check-in queue; walk-in entry |
| **Permitted actions** | Check-in; walk-in where authorised |
| **Prohibited actions** | Business pricing changes |
| **Key states** | Empty queue |
| **Empty-state rule** | No arrivals message |
| **Error-state rule** | Check-in failure |
| **Privacy boundary** | Customer check-in data limited |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-018 |
| **Related scenarios** | SCN-IAUX-022 |
| **Open decisions** | None |

### SURF-PROV-004 — My Day

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Today |
| **Primary actor** | Professional |
| **Allowed roles** | Professional |
| **Entry conditions** | Today tab as Professional |
| **Primary purpose** | Own appointment execution |
| **Required context** | Professional ID |
| **Visible information categories** | Own appointments today |
| **Permitted actions** | Start; complete service on own appts |
| **Prohibited actions** | Other Professional appointments |
| **Key states** | No appointments |
| **Empty-state rule** | Empty day guidance |
| **Error-state rule** | Action failure |
| **Privacy boundary** | Own schedule |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-018 |
| **Related scenarios** | SCN-IAUX-023 |
| **Open decisions** | None |

### SURF-PROV-005 — Calendar

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Calendar tab |
| **Primary actor** | Provider-side user |
| **Allowed roles** | Role-scoped |
| **Entry conditions** | Calendar tab |
| **Primary purpose** | Schedule and appointment operational view |
| **Required context** | Branch; Professional scope |
| **Visible information categories** | Appointments; blocks; leave; conflicts |
| **Permitted actions** | View authorised schedules; resolve conflicts if authorised |
| **Prohibited actions** | Unrelated calendars; complaint evidence |
| **Key states** | Conflict; no schedule |
| **Empty-state rule** | Setup schedule prompt |
| **Error-state rule** | Load failure |
| **Privacy boundary** | Team schedule per role |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-019 |
| **Related scenarios** | SCN-IAUX-026 |
| **Open decisions** | OQ-IAUX-015 |

### SURF-PROV-006 — Appointment Operational Detail

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Calendar/Today child |
| **Primary actor** | Provider-side user |
| **Allowed roles** | Authorised role |
| **Entry conditions** | From Calendar or Today |
| **Primary purpose** | Manage single appointment lifecycle |
| **Required context** | Appointment ID |
| **Visible information categories** | Customer name per policy; service; status; times |
| **Permitted actions** | Check-in; progress; complete; cancel per policy |
| **Prohibited actions** | Unrelated customer full history |
| **Key states** | In progress; no-show |
| **Empty-state rule** | N/A |
| **Error-state rule** | Stale appointment |
| **Privacy boundary** | Minimum customer data for service |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-023 |
| **Related scenarios** | SCN-IAUX-022; SCN-IAUX-023 |
| **Open decisions** | None |

### SURF-PROV-007 — Walk-in Entry

| Field | Value |
|-------|-------|
| **Product surface** | Provider App operational flow |
| **Primary actor** | Reception; Manager |
| **Allowed roles** | Authorised roles |
| **Entry conditions** | From Reception Desk |
| **Primary purpose** | Create Walk-in when capacity valid |
| **Required context** | Branch; capacity |
| **Visible information categories** | Walk-in form |
| **Permitted actions** | Create after validation |
| **Prohibited actions** | Create without capacity |
| **Key states** | Capacity unavailable |
| **Empty-state rule** | N/A |
| **Error-state rule** | Validation failure |
| **Privacy boundary** | New customer data per policy |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-018 |
| **Related scenarios** | SCN-IAUX-027 |
| **Open decisions** | None |

### SURF-PROV-008 — Business Root

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Business tab |
| **Primary actor** | Provider-side user |
| **Allowed roles** | Role-scoped |
| **Entry conditions** | Business tab |
| **Primary purpose** | Organisation configuration entry |
| **Required context** | Organisation; Branch |
| **Visible information categories** | Sections per role: profile; team; services; availability |
| **Permitted actions** | Authorised configuration |
| **Prohibited actions** | Cross-org access |
| **Key states** | Setup incomplete sections |
| **Empty-state rule** | Setup prompts |
| **Error-state rule** | Save failure |
| **Privacy boundary** | Org config not customer PII bulk |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-021 |
| **Related scenarios** | SCN-IAUX-025 |
| **Open decisions** | OQ-IAUX-016 |

### SURF-PROV-009 — Team and Roles

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Business child |
| **Primary actor** | Owner; Manager |
| **Allowed roles** | Owner; Manager |
| **Entry conditions** | From Business |
| **Primary purpose** | Manage team membership and roles |
| **Required context** | Organisation ID |
| **Visible information categories** | Team list; invitations; roles |
| **Permitted actions** | Invite; assign roles per Domain 07 |
| **Prohibited actions** | Reception default access |
| **Key states** | Empty team |
| **Empty-state rule** | Invite prompt |
| **Error-state rule** | Invite failure |
| **Privacy boundary** | Staff identity data |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-021 |
| **Related scenarios** | SCN-IAUX-020 |
| **Open decisions** | None |

### SURF-PROV-010 — Service and Availability Context

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Business child |
| **Primary actor** | Owner; Manager; Professional limited |
| **Allowed roles** | Role-scoped |
| **Entry conditions** | From Business |
| **Primary purpose** | Configure services and availability |
| **Required context** | Branch; Professional |
| **Visible information categories** | Services; prices; durations; schedules |
| **Permitted actions** | Edit per role |
| **Prohibited actions** | Reception default price edit |
| **Key states** | Invalid service |
| **Empty-state rule** | Add service prompt |
| **Error-state rule** | Publication validation errors |
| **Privacy boundary** | Public catalogue impact |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-021 |
| **Related scenarios** | SCN-IAUX-025 |
| **Open decisions** | None |

### SURF-PROV-011 — Portfolio and Public Profile Context

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Business child |
| **Primary actor** | Owner; Manager; Professional limited |
| **Allowed roles** | Role-scoped |
| **Entry conditions** | From Business |
| **Primary purpose** | Manage public-facing content |
| **Required context** | Provider public profile |
| **Visible information categories** | Portfolio; public photos; descriptions |
| **Permitted actions** | Edit public content |
| **Prohibited actions** | Consultation private images |
| **Key states** | Pending publication |
| **Empty-state rule** | Add content prompt |
| **Error-state rule** | Moderation rejection |
| **Privacy boundary** | Public only content |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-021 |
| **Related scenarios** | SCN-IAUX-004 |
| **Open decisions** | None |

### SURF-PROV-012 — Finance Summary

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Business or Today |
| **Primary actor** | Finance Access; Owner |
| **Allowed roles** | Finance Access; Owner |
| **Entry conditions** | Authorised finance entry |
| **Primary purpose** | View permitted financial summary |
| **Required context** | Organisation finance scope |
| **Visible information categories** | Summary metrics per Domain 11 |
| **Permitted actions** | View authorised summary |
| **Prohibited actions** | Broad Business management from summary |
| **Key states** | Unavailable |
| **Empty-state rule** | No data period |
| **Error-state rule** | Load failure |
| **Privacy boundary** | Financial data restricted |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-021 |
| **Related scenarios** | SCN-IAUX-028 |
| **Open decisions** | None |

### SURF-PROV-013 — Provider Account

| Field | Value |
|-------|-------|
| **Product surface** | Provider App Account tab |
| **Primary actor** | Provider-side user |
| **Allowed roles** | All provider users |
| **Entry conditions** | Account tab |
| **Primary purpose** | Personal identity and session management |
| **Required context** | User account |
| **Visible information categories** | Personal profile; sign-in; prefs; help |
| **Permitted actions** | Edit personal settings; sign out |
| **Prohibited actions** | Organisation authority; org settings duplication |
| **Key states** | Session issue |
| **Empty-state rule** | N/A |
| **Error-state rule** | Save failure |
| **Privacy boundary** | Personal account only |
| **Audit boundary** | N/A |
| **Related requirements** | FR-IAUX-017 |
| **Related scenarios** | SCN-IAUX-020 |
| **Open decisions** | None |


---

## Platform Operations Module Surfaces

### SURF-OPS-001 — Authorised Platform Operations Module Entry

| Field | Value |
|-------|-------|
| **Product surface** | Host Application bounded module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Entitled internal roles |
| **Entry conditions** | Host navigation when entitled — OQ-IAUX-018 |
| **Primary purpose** | Gateway to internal operations |
| **Required context** | Internal entitlement |
| **Visible information categories** | Module home or queue landing |
| **Permitted actions** | Navigate internal areas |
| **Prohibited actions** | Visible to generic Host users |
| **Key states** | Access denied |
| **Empty-state rule** | N/A |
| **Error-state rule** | Entitlement failure |
| **Privacy boundary** | Internal only |
| **Audit boundary** | Access logged |
| **Related requirements** | FR-IAUX-026 |
| **Related scenarios** | SCN-IAUX-030 |
| **Open decisions** | OQ-IAUX-018; OQ-IAUX-019; OQ-IAUX-020 |

### SURF-OPS-002 — Queue View

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Queue-assigned roles |
| **Entry conditions** | From module entry |
| **Primary purpose** | Triage work queues |
| **Required context** | Queue type |
| **Visible information categories** | Work items; priority; assignment |
| **Permitted actions** | Open case; assign self |
| **Prohibited actions** | Direct DB queries |
| **Key states** | Empty queue |
| **Empty-state rule** | No items message |
| **Error-state rule** | API unavailable |
| **Privacy boundary** | Scoped work items |
| **Audit boundary** | Queue actions logged |
| **Related requirements** | FR-IAUX-024 |
| **Related scenarios** | SCN-IAUX-030 |
| **Open decisions** | None |

### SURF-OPS-003 — Case Detail

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Case-entitled roles |
| **Entry conditions** | From queue or search |
| **Primary purpose** | Resolve case with authorised context |
| **Required context** | Case ID |
| **Visible information categories** | Case-type-specific authorised fields |
| **Permitted actions** | Case actions per Domain 14/15 |
| **Prohibited actions** | Full unrelated customer dump |
| **Key states** | Stale case; missing scope |
| **Empty-state rule** | N/A |
| **Error-state rule** | Denial without leak |
| **Privacy boundary** | Evidence per clearance |
| **Audit boundary** | All actions audited |
| **Related requirements** | FR-IAUX-024; FR-IAUX-035 |
| **Related scenarios** | SCN-IAUX-031 |
| **Open decisions** | None |

### SURF-OPS-004 — Provider Verification View

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Verification reviewers |
| **Entry conditions** | From Provider governance |
| **Primary purpose** | Review Provider publication readiness |
| **Required context** | Provider Organisation ID |
| **Visible information categories** | Verification checklist; submitted data |
| **Permitted actions** | Approve; request changes; reject per policy |
| **Prohibited actions** | Provider self-approval in Provider App |
| **Key states** | Pending; changes requested |
| **Empty-state rule** | N/A |
| **Error-state rule** | Action denied |
| **Privacy boundary** | Provider submission data |
| **Audit boundary** | Verification decisions audited |
| **Related requirements** | FR-IAUX-024 |
| **Related scenarios** | SCN-IAUX-020 |
| **Open decisions** | None |

### SURF-OPS-005 — Publication Readiness View

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Governance roles |
| **Entry conditions** | From Provider governance |
| **Primary purpose** | Assess publication criteria |
| **Required context** | Provider ID |
| **Visible information categories** | Readiness checklist status |
| **Permitted actions** | Governance actions |
| **Prohibited actions** | Skip checklist without audit |
| **Key states** | Not ready |
| **Empty-state rule** | N/A |
| **Error-state rule** | Stale status |
| **Privacy boundary** | Internal assessment |
| **Audit boundary** | Required |
| **Related requirements** | FR-IAUX-024 |
| **Related scenarios** | SCN-IAUX-020 |
| **Open decisions** | None |

### SURF-OPS-006 — Suspension and Reinstatement View

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | High-risk authorised roles |
| **Entry conditions** | From Provider governance or case |
| **Primary purpose** | Execute suspension or reinstatement |
| **Required context** | Case; Provider ID |
| **Visible information categories** | Suspension state; affected bookings summary |
| **Permitted actions** | Case-based suspension/reinstatement |
| **Prohibited actions** | Customer App enforcement UI |
| **Key states** | Pending customer protection |
| **Empty-state rule** | N/A |
| **Error-state rule** | Audit failure blocks action |
| **Privacy boundary** | Customer impact summary only |
| **Audit boundary** | Mandatory |
| **Related requirements** | FR-IAUX-024 |
| **Related scenarios** | SCN-IAUX-034 |
| **Open decisions** | None |

### SURF-OPS-007 — Moderation Review

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Moderators |
| **Entry conditions** | From moderation queue |
| **Primary purpose** | Review reported or flagged content |
| **Required context** | Content reference |
| **Visible information categories** | Reported content; policy context |
| **Permitted actions** | Moderation outcomes per Domain 15 |
| **Prohibited actions** | Public moderation in Provider App |
| **Key states** | Escalated |
| **Empty-state rule** | Empty queue |
| **Error-state rule** | Denial |
| **Privacy boundary** | Reporter identity protected |
| **Audit boundary** | Mandatory |
| **Related requirements** | FR-IAUX-024 |
| **Related scenarios** | SCN-IAUX-031 |
| **Open decisions** | None |

### SURF-OPS-008 — Controlled Finance Review

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Finance ops roles |
| **Entry conditions** | From finance queue |
| **Primary purpose** | Controlled financial review actions |
| **Required context** | Finance case |
| **Visible information categories** | Authorised financial records |
| **Permitted actions** | Controlled actions per Domain 11/14 |
| **Prohibited actions** | Provider App finance admin |
| **Key states** | Validation failure |
| **Empty-state rule** | N/A |
| **Error-state rule** | Audit failure |
| **Privacy boundary** | Financial PII restricted |
| **Audit boundary** | Mandatory |
| **Related requirements** | FR-IAUX-024 |
| **Related scenarios** | SCN-IAUX-032 |
| **Open decisions** | None |

### SURF-OPS-009 — Taxonomy and Policy Governance

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Policy administrators |
| **Entry conditions** | From module admin area |
| **Primary purpose** | Manage taxonomy and policy references |
| **Required context** | Policy version |
| **Visible information categories** | Categories; policies; effective dates |
| **Permitted actions** | Governed edits |
| **Prohibited actions** | Customer-facing direct edit |
| **Key states** | Draft policy |
| **Empty-state rule** | N/A |
| **Error-state rule** | Publish failure |
| **Privacy boundary** | Internal |
| **Audit boundary** | Policy changes audited |
| **Related requirements** | FR-IAUX-027 |
| **Related scenarios** | SCN-IAUX-030 |
| **Open decisions** | None |

### SURF-OPS-010 — Audit and Security Review

| Field | Value |
|-------|-------|
| **Product surface** | Platform Operations Module |
| **Primary actor** | Internal staff |
| **Allowed roles** | Security auditors |
| **Entry conditions** | From security area |
| **Primary purpose** | Review audit and security events |
| **Required context** | Audit query scope |
| **Visible information categories** | Audit logs per entitlement |
| **Permitted actions** | Search audits; escalate |
| **Prohibited actions** | Tamper logs |
| **Key states** | No results |
| **Empty-state rule** | No events |
| **Error-state rule** | Query denied |
| **Privacy boundary** | Highly restricted |
| **Audit boundary** | Meta-audit |
| **Related requirements** | FR-IAUX-035 |
| **Related scenarios** | SCN-IAUX-038 |
| **Open decisions** | None |

