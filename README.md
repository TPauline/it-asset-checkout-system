# it-asset-checkout-system
Full-stack ServiceNow application that streamlines managing IT asset lending in an organization. It allows employees to request hardware like laptops or monitors through a user-friendly Service Catalog interface while automating backend workflows to assign, track, and reclaim assets using CMDB, GlideRecord, Business Rules, and Scheduled Jobs.

# Use Case
Employees often need to temporarily borrow IT hardware (e.g., laptops for travel or monitors for remote work). Manually tracking these assets can lead to lost equipment, inefficient resource use, and data inaccuracies. This system:

- Allows employees to request items via the Service Catalog
- Automatically assigns available items from the CMDB
- Tracks active checkouts and enforces return deadlines
- Returns items to inventory automatically after the loan perio

---
# Repo Structure

it-asset-checkout-system/
├── README.md
├── LICENSE
├── .gitignore
│
├── update_sets/
│
├── widgets/
│   └── my_active_checkouts/
│
├── catalog_item/
│
├── flows_and_business_rules/
│
├── scheduled_jobs/
│
├── cmdb/
│
├── portal/
│
└── docs/
    