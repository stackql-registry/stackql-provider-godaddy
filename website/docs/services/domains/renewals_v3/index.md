--- 
title: renewals_v3
hide_title: false
hide_table_of_contents: false
keywords:
  - renewals_v3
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
<tr><td><b>Name</b></td><td><CopyableCode code="renewals_v3" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="godaddy.domains.renewals_v3" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Renewal record returned.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="operation_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>A universally unique identifier (UUID) in [RFC-4122 format](https://tools.ietf.org/html/rfc4122). (example: 9f1c2e7a-4b3d-4e8f-a1c2-3d4e5f6a7b8c) (wire: operationId)</td>
</tr>
<tr>
    <td><CopyableCode code="order_id" /></td>
    <td><code>string</code></td>
    <td>The orderId of the order that processed this renewal. Present only when status is COMPLETED. Not present for failed or in-progress renewals.  (wire: orderId)</td>
</tr>
<tr>
    <td><CopyableCode code="renewal_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>A universally unique identifier (UUID) in [RFC-4122 format](https://tools.ietf.org/html/rfc4122). (wire: renewalId)</td>
</tr>
<tr>
    <td><CopyableCode code="consent" /></td>
    <td><code>object</code></td>
    <td>Customer confirmation for a domain renewal. Distinct from Consent: renewals have no legal-agreement set and no purchase fees, so agreementTypes and acknowledgedFees are not part of this type. The caller supplies agreedAt; the server derives agreedBy from the authenticated request context.  (title: Renewal Consent)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string</code></td>
    <td>A date and time, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). Note: The regular expression provides static schematic guidance but does not reject all invalid dates. (pattern: <code>^&#91;0-9&#93;&#123;4&#125;-(0&#91;1-9&#93;|1&#91;0-2&#93;)-(0&#91;1-9&#93;|&#91;1-2&#93;&#91;0-9&#93;|3&#91;0-1&#93;)&#91;T,t&#93;(&#91;0-1&#93;&#91;0-9&#93;|2&#91;0-3&#93;):&#91;0-5&#93;&#91;0-9&#93;:(&#91;0-5&#93;&#91;0-9&#93;|60)(&#91;.&#93;&#91;0-9&#93;+)?(&#91;Zz&#93;|&#91;+-&#93;&#91;0-9&#93;&#123;2&#125;:&#91;0-9&#93;&#123;2&#125;)$</code>) (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The domain name to renew, in punycode A-label form for IDNs. Must match the domain in the quoteToken.  (example: example.com)</td>
</tr>
<tr>
    <td><CopyableCode code="expires_at" /></td>
    <td><code>string</code></td>
    <td>A date and time, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). Note: The regular expression provides static schematic guidance but does not reject all invalid dates. (pattern: <code>^&#91;0-9&#93;&#123;4&#125;-(0&#91;1-9&#93;|1&#91;0-2&#93;)-(0&#91;1-9&#93;|&#91;1-2&#93;&#91;0-9&#93;|3&#91;0-1&#93;)&#91;T,t&#93;(&#91;0-1&#93;&#91;0-9&#93;|2&#91;0-3&#93;):&#91;0-5&#93;&#91;0-9&#93;:(&#91;0-5&#93;&#91;0-9&#93;|60)(&#91;.&#93;&#91;0-9&#93;+)?(&#91;Zz&#93;|&#91;+-&#93;&#91;0-9&#93;&#123;2&#125;:&#91;0-9&#93;&#123;2&#125;)$</code>) (wire: expiresAt)</td>
</tr>
<tr>
    <td><CopyableCode code="links" /></td>
    <td><code>array</code></td>
    <td>HATEOAS link relations for this renewal. rel=self — the canonical URL for this renewal record (GET /renewals/&#123;renewalId&#125;). rel=domain — the renewed domain-name resource once status is COMPLETED. rel=operation — the abstract operation at GET /operations/&#123;operationId&#125;. </td>
</tr>
<tr>
    <td><CopyableCode code="period" /></td>
    <td><code>integer</code></td>
    <td>Renewal period in years. Must match the period in the preceding quote. If omitted, defaults to 1 — so omit only when the quote was for 1 year; otherwise echo the quoted period. </td>
</tr>
<tr>
    <td><CopyableCode code="price" /></td>
    <td><code>object</code></td>
    <td>The currency and amount for a financial transaction, such as a balance or payment due. Use for value representations with default transactable-value precision. (title: Simple Money)</td>
</tr>
<tr>
    <td><CopyableCode code="quote_token" /></td>
    <td><code>string (uuid)</code></td>
    <td>A universally unique identifier (UUID) in [RFC-4122 format](https://tools.ietf.org/html/rfc4122). (example: 7f3a2b1c-9d8e-4012-a5b6-c1d2e3f4a5b6) (wire: quoteToken)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>The execution state of an asynchronous domain operation. CONFIRMED — operation has been accepted and is queued for execution. EXECUTING — operation is actively being processed by the registry or downstream systems. COMPLETED — operation finished successfully; result data is available. FAILED — operation terminated with an unrecoverable error; error detail is attached.  (title: Domain Operation Status)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string</code></td>
    <td>A date and time, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). Note: The regular expression provides static schematic guidance but does not reject all invalid dates. (pattern: <code>^&#91;0-9&#93;&#123;4&#125;-(0&#91;1-9&#93;|1&#91;0-2&#93;)-(0&#91;1-9&#93;|&#91;1-2&#93;&#91;0-9&#93;|3&#91;0-1&#93;)&#91;T,t&#93;(&#91;0-1&#93;&#91;0-9&#93;|2&#91;0-3&#93;):&#91;0-5&#93;&#91;0-9&#93;:(&#91;0-5&#93;&#91;0-9&#93;|60)(&#91;.&#93;&#91;0-9&#93;+)?(&#91;Zz&#93;|&#91;+-&#93;&#91;0-9&#93;&#123;2&#125;:&#91;0-9&#93;&#123;2&#125;)$</code>) (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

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
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-renewal_id"><code>renewal_id</code></a></td>
    <td><a href="#parameter-x_request_id"><code>x_request_id</code></a></td>
    <td>Returns a single renewal record by its server-assigned renewalId, including the current execution status and the domain's new expiry date once the renewal completes. This is the concrete poll endpoint for renewal operations; the abstract equivalent is GET /operations/&#123;operationId&#125;.<br />Poll until status is COMPLETED or FAILED. Non-terminal statuses (CONFIRMED, EXECUTING) indicate the operation is still in progress; use the Retry-After response header to pace polling.<br /></td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-idempotency_key"><code>idempotency_key</code></a>, <a href="#parameter-domain"><code>domain</code></a>, <a href="#parameter-quote_token"><code>quote_token</code></a>, <a href="#parameter-consent"><code>consent</code></a></td>
    <td><a href="#parameter-x_request_id"><code>x_request_id</code></a>, <a href="#parameter-isc_code"><code>isc_code</code></a></td>
    <td>Executes a previously quoted domain renewal. Irreversible once<br />accepted; creates a charge and extends the domain expiry. Requires a<br />valid unexpired quoteToken from quoteRenewal, an Idempotency-Key<br />header, and a consent record. The target domain and period are in the<br />request body alongside the quoteToken.<br /><br />Attached add-on products active at quote time renew with the domain;<br />their cost is locked into the quoteToken and included in the charged<br />price. Add-on renewal is automatic and cannot be suppressed via this<br />endpoint.<br /><br />Idempotency takes precedence over the single-use check: retrying with<br />the same Idempotency-Key replays the original operation even after<br />the token is consumed.<br /><br />Returns a Renewal entity. Poll links[rel=self] (GET /renewals/&#123;renewalId&#125;)<br />until status is COMPLETED or FAILED. The operationId field is also<br />provided for clients that prefer GET /operations/&#123;operationId&#125;; both<br />resolve the same resource.<br /><br />On execute, supply consent.agreedAt. agreedBy is server-derived.<br />Period must match the preceding quote; if omitted it defaults to 1.<br /><br />Evaluation order (after auth and structural validation):<br />(1) Quote lifecycle: expired or already-consumed token returns 409.<br />(2) Domain not found or not owned by the caller: 404.<br />(3) Re-hash the quoteToken: any bound-value drift returns 422 (quote<br />    mismatch). Obtain a fresh quote and retry.<br />(4) Domain still owned but no longer renewable as requested: 422<br />    (validation error).<br />(5) Otherwise: 202 with the Renewal entity.<br /></td>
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
<tr id="parameter-idempotency_key">
    <td><CopyableCode code="idempotency_key" /></td>
    <td><code>string</code></td>
    <td>Client-generated unique key (UUID recommended). Retrying a mutating request with the same Idempotency-Key returns the original response without creating a duplicate side effect. Required on all execute endpoints.  (example: 9f1c2e7a-4b3d-4e8f-a1c2-3d4e5f6a7b8c) (wire: Idempotency-Key)</td>
</tr>
<tr id="parameter-renewal_id">
    <td><CopyableCode code="renewal_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Server-assigned renewal identifier. (wire: renewalId)</td>
</tr>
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

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Returns a single renewal record by its server-assigned renewalId, including the current execution status and the domain's new expiry date once the renewal completes. This is the concrete poll endpoint for renewal operations; the abstract equivalent is GET /operations/&#123;operationId&#125;.<br />Poll until status is COMPLETED or FAILED. Non-terminal statuses (CONFIRMED, EXECUTING) indicate the operation is still in progress; use the Retry-After response header to pace polling.<br />

```sql
SELECT
operation_id,
order_id,
renewal_id,
consent,
created_at,
domain,
expires_at,
links,
period,
price,
quote_token,
status,
updated_at
FROM godaddy.domains.renewals_v3
WHERE renewal_id = '{{ renewal_id }}' -- required
AND x_request_id = '{{ x_request_id }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Executes a previously quoted domain renewal. Irreversible once<br />accepted; creates a charge and extends the domain expiry. Requires a<br />valid unexpired quoteToken from quoteRenewal, an Idempotency-Key<br />header, and a consent record. The target domain and period are in the<br />request body alongside the quoteToken.<br /><br />Attached add-on products active at quote time renew with the domain;<br />their cost is locked into the quoteToken and included in the charged<br />price. Add-on renewal is automatic and cannot be suppressed via this<br />endpoint.<br /><br />Idempotency takes precedence over the single-use check: retrying with<br />the same Idempotency-Key replays the original operation even after<br />the token is consumed.<br /><br />Returns a Renewal entity. Poll links[rel=self] (GET /renewals/&#123;renewalId&#125;)<br />until status is COMPLETED or FAILED. The operationId field is also<br />provided for clients that prefer GET /operations/&#123;operationId&#125;; both<br />resolve the same resource.<br /><br />On execute, supply consent.agreedAt. agreedBy is server-derived.<br />Period must match the preceding quote; if omitted it defaults to 1.<br /><br />Evaluation order (after auth and structural validation):<br />(1) Quote lifecycle: expired or already-consumed token returns 409.<br />(2) Domain not found or not owned by the caller: 404.<br />(3) Re-hash the quoteToken: any bound-value drift returns 422 (quote<br />    mismatch). Obtain a fresh quote and retry.<br />(4) Domain still owned but no longer renewable as requested: 422<br />    (validation error).<br />(5) Otherwise: 202 with the Renewal entity.<br />

```sql
INSERT INTO godaddy.domains.renewals_v3 (
domain,
period,
quote_token,
consent,
idempotency_key,
x_request_id,
isc_code
)
SELECT 
'{{ domain }}' /* required */,
{{ period }},
'{{ quote_token }}' /* required */,
'{{ consent }}' /* required */,
'{{ idempotency_key }}',
'{{ x_request_id }}',
'{{ isc_code }}'
RETURNING
operation_id,
order_id,
renewal_id,
consent,
created_at,
domain,
expires_at,
links,
period,
price,
quote_token,
status,
updated_at
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: renewals_v3
  props:
    - name: idempotency_key
      value: "{{ idempotency_key }}"
      description: Required parameter for the renewals_v3 resource.
    - name: domain
      value: "{{ domain }}"
      description: |
        The domain name to renew, in punycode A-label form for IDNs. Must match the domain in the quoteToken.
    - name: period
      value: {{ period }}
      description: |
        Renewal period in years. Must match the period in the preceding quote. If omitted, defaults to 1 — so omit only when the quote was for 1 year; otherwise echo the quoted period.
      default: 1
    - name: quote_token
      value: "{{ quote_token }}"
      description: |
        A universally unique identifier (UUID) in [RFC-4122 format](https://tools.ietf.org/html/rfc4122).
    - name: consent
      description: |
        Customer confirmation for a domain renewal. Distinct from Consent: renewals have no legal-agreement set and no purchase fees, so agreementTypes and acknowledgedFees are not part of this type. The caller supplies agreedAt; the server derives agreedBy from the authenticated request context.
      value:
        agreedAt: "{{ agreedAt }}"
        agreedBy:
          type: "{{ type }}"
          principal: "{{ principal }}"
          actor: "{{ actor }}"
          ip: "{{ ip }}"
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
