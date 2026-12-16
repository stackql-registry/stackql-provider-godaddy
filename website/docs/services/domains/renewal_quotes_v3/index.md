--- 
title: renewal_quotes_v3
hide_title: false
hide_table_of_contents: false
keywords:
  - renewal_quotes_v3
  - domains
  - godaddy
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "GoDaddy Domains v3 API (Personal Access Token only)."
custom_edit_url: null
image: /img/stackql-godaddy-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

GoDaddy Domains v3 API (Personal Access Token only). Mutations are asynchronous and return an operation to poll via domains.operations_v3.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="renewal_quotes_v3" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="godaddy.domains.renewal_quotes_v3" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-domain"><code>domain</code></a></td>
    <td><a href="#parameter-x_request_id"><code>x_request_id</code></a>, <a href="#parameter-isc_code"><code>isc_code</code></a></td>
    <td>Prices the renewal, checks domain eligibility and ownership, computes<br />the projected new expiry date, and mints a single-use quoteToken with<br />a 10-minute TTL. Free and read-only; safe to call speculatively. A<br />200 is returned only when a quoteToken is issued.<br /><br />Attached add-on products (e.g. Domain Protection, Privacy) that are<br />active on the domain at quote time renew with the domain; their cost<br />is included in the quoted price. Add-on renewal is automatic and<br />cannot be suppressed via this endpoint. To exclude an add-on from<br />the renewal, cancel its subscription before quoting. If add-on<br />subscriptions change after quoting, obtain a fresh quote to reflect<br />the updated state.<br /><br />Evaluation order:<br />(1) Unsupported TLD: 422.<br />(2) Domain not found or not owned by the caller: 404 (collapsed to<br />    avoid ownership enumeration).<br />(3) Domain found but cannot be renewed as requested: 422; the issue<br />    field names the specific constraint: period out of range, too early<br />    in the renewal window, or domain status prevents renewal (e.g.<br />    expired, in RGP redemption, or pending deletion).<br />(4) Otherwise: 200 with a locked quoteToken.<br /><br />The quoteToken hash binds domain + period + price + currency +<br />currentExpiresAt + iscCode (empty string when not supplied). The<br />currentExpiresAt binding serves as the expiry guard: if the domain is<br />renewed by another operation between quote and execute, the re-hash<br />mismatches and execute returns QUOTE_MISMATCH, preventing a double<br />renewal.<br /></td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-isc_code">
    <td><CopyableCode code="isc_code" /></td>
    <td><code>string</code></td>
    <td>ISC (International Shopper Code) for pricing context. When provided, prices reflect the applicable rates for this ISC.  (example: ISC_PARTNER_001) (wire: iscCode)</td>
</tr>
<tr id="parameter-x_request_id">
    <td><CopyableCode code="x_request_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Optional client-generated request correlation identifier, propagated across services and returned in the response X-Request-Id header.  (wire: X-Request-Id)</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Prices the renewal, checks domain eligibility and ownership, computes<br />the projected new expiry date, and mints a single-use quoteToken with<br />a 10-minute TTL. Free and read-only; safe to call speculatively. A<br />200 is returned only when a quoteToken is issued.<br /><br />Attached add-on products (e.g. Domain Protection, Privacy) that are<br />active on the domain at quote time renew with the domain; their cost<br />is included in the quoted price. Add-on renewal is automatic and<br />cannot be suppressed via this endpoint. To exclude an add-on from<br />the renewal, cancel its subscription before quoting. If add-on<br />subscriptions change after quoting, obtain a fresh quote to reflect<br />the updated state.<br /><br />Evaluation order:<br />(1) Unsupported TLD: 422.<br />(2) Domain not found or not owned by the caller: 404 (collapsed to<br />    avoid ownership enumeration).<br />(3) Domain found but cannot be renewed as requested: 422; the issue<br />    field names the specific constraint: period out of range, too early<br />    in the renewal window, or domain status prevents renewal (e.g.<br />    expired, in RGP redemption, or pending deletion).<br />(4) Otherwise: 200 with a locked quoteToken.<br /><br />The quoteToken hash binds domain + period + price + currency +<br />currentExpiresAt + iscCode (empty string when not supplied). The<br />currentExpiresAt binding serves as the expiry guard: if the domain is<br />renewed by another operation between quote and execute, the re-hash<br />mismatches and execute returns QUOTE_MISMATCH, preventing a double<br />renewal.<br />

```sql
INSERT INTO godaddy.domains.renewal_quotes_v3 (
domain,
period,
x_request_id,
isc_code
)
SELECT 
'{{ domain }}' /* required */,
{{ period }},
'{{ x_request_id }}',
'{{ isc_code }}'
RETURNING
current_expires_at,
domain,
expires_at,
irreversible,
period,
price,
quote_token,
resolved_new_expires_at
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: renewal_quotes_v3
  props:
    - name: domain
      value: "{{ domain }}"
      description: |
        The owned domain name to quote for renewal, in punycode A-label form.
    - name: period
      value: {{ period }}
      description: |
        Renewal period in years.
      default: 1
    - name: x_request_id
      value: "{{ x_request_id }}"
      description: Optional client-generated request correlation identifier, propagated across services and returned in the response X-Request-Id header. 
      description: Optional client-generated request correlation identifier, propagated across services and returned in the response X-Request-Id header. 
    - name: isc_code
      value: "{{ isc_code }}"
      description: ISC (International Shopper Code) for pricing context. When provided, prices reflect the applicable rates for this ISC.  (example: ISC_PARTNER_001)
      description: ISC (International Shopper Code) for pricing context. When provided, prices reflect the applicable rates for this ISC.  (example: ISC_PARTNER_001)
`}</CodeBlock>

</TabItem>
</Tabs>
