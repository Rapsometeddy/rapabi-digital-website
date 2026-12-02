# Rapabi Global — data model

The prototype uses three browser-local collections. Suggested production schema only; no backend is configured.

## suppliers
- id (UUID)
- name, division, country, category
- website (public URL)
- status: Discovered / Researching / Documents pending / Verified / Approved / Rejected
- proposed_rate (not binding)
- notes (business/public information only)

## customers
- id (UUID)
- name, country, need, division
- indicative_budget, currency
- consent_status: Not established / Customer-initiated enquiry / Explicit permission recorded / Do not contact
- enquiry_status

## deals
- id (UUID)
- supplier_id, customer_id (recommended production foreign keys)
- division
- transaction_value, currency
- commission_rate, commission_basis
- payment_trigger
- status: Draft / Terms agreed / Introduction made / In progress / Completed / Cancelled / Disputed
- completion_date, payment_status, refund_status

## Production additions required
- Separate users, roles and audit log.
- Supplier verification evidence metadata and review dates.
- Explicit consent evidence, source, timestamp and purpose.
- Currency-aware accounting and exchange-rate source.
- Contract version, acceptance evidence and termination date.
- Tax/VAT treatment, refunds, disputes and reconciliation.
- POPIA-aligned access, retention, correction and deletion controls.
- Secure server-side database, authentication, backups and access controls.

Never store identity documents, bank credentials, passwords or unnecessary sensitive personal information in this prototype.


## existing_business_opportunities (browser-local prototype)
- id (UUID)
- name, country, offer, public_url
- earning_model: referral commission / introducer fee / sales commission / coordination margin / lead-generation fee / marketplace commission
- demand_score (0–5), provider_readiness_score (0–5), commission_potential_score (0–5)
- repeat_business_score (0–5), delivery_simplicity_score (0–5), risk_safety_score (0–5)
- total_score (0–30), research_status, public_evidence_notes

The score is deliberately manual and explainable. Unknown information should score zero. It does not verify demand, provider legitimacy, legal compliance or likely income. Prioritise established businesses that already fulfil the offer and have existing customers; Rapabi should not take on fulfilment obligations unless separately agreed and properly assessed.
