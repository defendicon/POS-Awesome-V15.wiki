**POS Awesome — First Run Guide**

A quick, step‑by‑step wiki page to get POS Awesome running the very first time. Add your own screenshots where indicated.

**Prerequisites**

You’re logged into ERPNext as a user who can create POS Profile and access the POS Awesome workspace.

Company, Warehouse, and at least one Item exist in your system.

(Optional) Create a simple Customer like "Walk‑in Customer" for default use.

Tip: If you don’t have a default customer, you can create it during Step 2 → Customer field.

**1) Open the POS Awesome Workspace**

Go to: Desk → POS Awesome

Screenshot: Caption: POS Awesome workspace on the ERPNext desk.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/3343e7ad-2e73-4197-bfbf-b045321eccea" />

**2) Create a POS Profile**

Navigate to: POS Awesome → POS Profile → New

Screenshot: Caption: Creating a new POS Profile.

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/b299b2ad-b132-4399-9afa-d73cd70e15ce" />

<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/db2d6075-d9a1-40da-b9dd-7e7709cc2b47" />

**3) Fill Mandatory Fields**

Fill the following fields on the POS Profile form:

Name — Any label/title for this profile (e.g., Main Counter).

Company — The company under which transactions will be recorded.

Warehouse — Default warehouse for item stock deduction.

Customer — Default customer (create one if none exists).

Applicable for Users — Add the users allowed to use this POS.

Payment Methods — Add accepted modes (e.g., Cash, Card).

Screenshot: Caption: Required fields filled on POS Profile.
<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/32576a61-90c8-4add-b895-c4311d7fb6fb" />

Note: Ensure each Payment Method is linked to a valid Mode of Payment and accounts are configured in ERPNext if you use accounting integration.

**4) Save the Profile & Open the POS App**

Click Save (and Submit if your instance requires it).

From the same workspace, click POS to launch the POS Awesome app.

Make Your First Sale

Search/select an item and add quantity.

Click Customer if you want to change from the default.

Click Pay, choose a payment method (e.g., Cash), enter the amount.

Click Submit/Complete Sale.

Print or preview receipt (optional).

**Troubleshooting (First‑Run)**

No items showing → Check Warehouse in POS Profile and item stock availability there.

Cannot open POS → Ensure your user is added under Applicable for Users in the POS Profile.

Payment method missing → Add it in Payment Methods of POS Profile and ensure the corresponding Mode of Payment exists.

Customer required → Set a default Customer in POS Profile or create a Walk‑in Customer.

**Appendix (Optional Settings to Consider Later)**

Price List & Currency mapping for your counter.

Print Format for POS invoices/receipts.

Discounts & Taxes defaults.

Offline Mode (if you plan to sell with intermittent connectivity).
