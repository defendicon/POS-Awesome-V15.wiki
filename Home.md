# **POS Awesome V15 — Wiki Home**

An open‑source POS for ERPNext (v15) built with Vue.js + Vuetify

Repo:POS-Awesome-V15

License: GPL‑3.0

Latest: See Releases in repo


***

**Quick Start (ERPNext v15 / Bench)**

**Prereqs**

A working Frappe + ERPNext v15 site

Node 20+ / Yarn, Python 3.10+, Redis, etc. (standard Frappe stack)

**Install**

from your bench folder

bench get-app https://github.com/defendicon/POS-Awesome-V15

bench setup requirements

bench build --app posawesome

bench restart

bench --site your.site install-app posawesome

bench --site your.site migrate

***

**First Run**

In ERPNext, open Workspace → POS Awesome.

Create a POS Profile: Company, Warehouse, Default Customer, Users, Payment Methods.

Save, open POS, select your profile → Start Selling.

***

**Update (for pulling latest changes)**

cd apps/posawesome && git pull && yarn install

cd ../..

bench build --app posawesome

bench --site your.site migrate

Tip: In your browser → DevTools → Application → Storage → Clear site data; also clear browser cache if UI looks stale.

***

**Key Features**

* Supports Erpnext Version 15
* Supports Multi-Currency Transactions. Customers can be invoiced in different currencies. Exchange Rate is fetched automatically based on selected currency. When a price list has its own exchange rate set, POS Awesome uses that rate and falls back to the standard ERPNext rate otherwise. Invoices made with posawesome display Grand Total in both base and selected currency in erpnext.
* Supports offline mode for creating invoices and customers, saves data locally with stock validation, and syncs automatically when reconnected. If Allow Negative Stock is enabled in Stock Settings, offline invoices can still be saved even when quantities are below zero. Enable browser local storage from settings and also enable the server cache for offline mode.
* User-friendly and provides a good user experience and speed of use
* The cashier can either use list view or card view during sales transactions. Card view shows the images of the items
* Supports enqueue invoice submission after printing the receipt for faster processing
* Supports batch & serial numbering
* Supports batch-based pricing
* Supports UOM-specific barcode and pricing
* Supports sales of scale (weighted) products
* Ability to make returns from POS
* Supports Making returns for either cash or customer credit
* Supports using customer credit notes for payment
* Supports credit sales
* Allows the user to choose a due date for credit sales
* Supports customer loyalty points
* Shortcut keys
* Supports Customer Discount
* Supports POS Offers
* Auto-apply batches for bundle items
* Search and add items by Serial Number
* Create Sales Orders from POS directly
* Supports template items with variants
* Supports multiple languages with language selection per POS Profile (English, Arabic, Portuguese and Spanish provided)
* Supports Mpesa mobile payment
* POS Coupons
* Supports Referral Code
* Supports Customer and Customer Group price list
* Supports Sales Person
* Supports Delivery Charges
* Search and add items by Batch Number
* Accept new payments from customers against existing invoices
* Payments Reconciliation
* A lot more bug fixes from the version 14
* Offline invoices that fail to submit are saved as draft documents

***

**Shortcuts (Desktop)**

Ctrl/Cmd + S → Open Payments

Ctrl/Cmd + X → Submit Payments

Ctrl/Cmd + D → Remove first item

Ctrl/Cmd + A → Expand first item

Ctrl/Cmd + E → Focus discount

Ctrl/Cmd + B → Focus customer search

Ctrl/Cmd + I → Focus item search

***

**Setup Guides (Start Here)**

Create POS Profile → Users, Warehouses, Payments

Offline Mode → Enable local storage + server cache

Barcode / Camera Scanner → See Camera Scanner Guide

Multi‑Currency → Configure price lists, exchange rates

Returns & Credit Notes → Flow and best practices

***

**Navigation**

Home (this page)

Quick Start (expanded)

Camera Scanner Guide

Offline Mode & Caching

POS Profile Setup

Shortcuts & Tips

Troubleshooting

***

**Troubleshooting (Mini‑FAQ)**

UI not updating after upgrade? Clear site storage (DevTools → Application → Storage) + browser cache. Then bench build --app posawesome.

Node/Yarn errors? Ensure Node 20+ and a clean yarn install in apps/posawesome.

Offline invoices not submitting? Confirm Allow Negative Stock if you sell below zero and enable local storage + server cache.

Scanner not working? Check browser camera permissions and see Camera Scanner Guide.

***

**Contributing**

Read Issue Guidelines and PR Requirements.

Use the provided Prettier/Black formatters before pushing:

yarn prettier --write "**/*.{js,vue,css,scss,html}"

pip install -r requirements-dev.txt

black .

***

**Helpful Links**

README 

CHANGELOG.md

CAMERA_SCANNER_GUIDE.md

Releases (latest builds)

License (GPL‑3.0)

***

**License**

GPL‑3.0 — POS Awesome V15 is free software; contributions welcome.

Maintainers & community support via GitHub Issues. For commercial support, contact your preferred vendor.

