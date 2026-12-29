## 2026-12-29T18:40Z

9 changes: 0 error, 0 warning, 9 info
info	[response-required-property-added] at /t/live.json
	in API GET /billing/transactions
		added the required property `data/items/client` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API POST /jobs/validate
		endpoint added

info	[endpoint-added] at /t/live.json
	in API GET /jobs/{id}/live
		endpoint added

info	[response-optional-property-added] at /t/live.json
	in API GET /jobs/{id}/metrics
		added the optional property `data/items/machineId` to the response with the `200` status

info	[response-optional-property-added] at /t/live.json
	in API GET /jobs/{id}/metrics
		added the optional property `data/items/machineLabel` to the response with the `200` status

info	[response-optional-property-added] at /t/live.json
	in API GET /jobs/{id}/resources
		added the optional property `data/items/machineId` to the response with the `200` status

info	[response-optional-property-added] at /t/live.json
	in API GET /jobs/{id}/resources
		added the optional property `data/items/machineLabel` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /models
		added the required property `data/items/paramRanges` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /models
		added the required property `data/items/supportedParams` to the response with the `200` status



## 2026-12-28T10:26Z

8 changes: 2 error, 0 warning, 6 info
error	[request-property-one-of-removed] at /a/openapi.json
	in API POST /jobs
		removed `subschema #1, subschema #2, subschema #3, subschema #4, subschema #5, subschema #6` from the `anyOf[#/components/schemas/SubmitImageEditJob]/params` request property `oneOf` list

error	[request-property-one-of-removed] at /a/openapi.json
	in API POST /jobs
		removed `subschema #1, subschema #2, subschema #3, subschema #4, subschema #5, subschema #6, subschema #7, subschema #8, subschema #9` from the `anyOf[#/components/schemas/SubmitImageGenerateJob]/params` request property `oneOf` list

info	[request-property-one-of-added] at /t/live.json
	in API POST /jobs
		added `subschema #1, subschema #2, subschema #3, subschema #4, subschema #5, subschema #6, subschema #7` to the `anyOf[#/components/schemas/SubmitImageEditJob]/params` request property `oneOf` list

info	[request-property-one-of-added] at /t/live.json
	in API POST /jobs
		added `subschema #1, subschema #2, subschema #3, subschema #4, subschema #5, subschema #6, subschema #7, subschema #8, subschema #9, subschema #10, subschema #11` to the `anyOf[#/components/schemas/SubmitImageGenerateJob]/params` request property `oneOf` list

info	[response-required-property-added] at /t/live.json
	in API GET /models
		added the required property `data/items/bestFor` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /models
		added the required property `data/items/license` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /models
		added the required property `data/items/limits` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /models
		added the required property `data/items/release` to the response with the `200` status



## 2026-12-28T07:54Z

No changes to report, but the specs are different.
Run 'oasdiff diff' to see structural differences.

## 2026-12-25T13:27Z

3 changes: 0 error, 0 warning, 3 info
info	[response-optional-property-added] at /t/live.json
	in API GET /jobs
		added the optional property `data/items/oneOf[#/components/schemas/JobWaiting]/waitingReason` to the response with the `200` status

info	[response-optional-property-added] at /t/live.json
	in API POST /jobs
		added the optional property `data/oneOf[#/components/schemas/JobWaiting]/waitingReason` to the response with the `202` status

info	[response-optional-property-added] at /t/live.json
	in API GET /jobs/{id}
		added the optional property `data/oneOf[#/components/schemas/JobWaiting]/waitingReason` to the response with the `200` status



## 2026-12-24T13:36Z

No changes to report, but the specs are different.
Run 'oasdiff diff' to see structural differences.

## 2026-12-24T05:54Z

4 changes: 0 error, 0 warning, 4 info
info	[request-property-deprecated] at /t/live.json
	in API POST /billing/checkout/credits
		request property `interval` deprecated

info	[endpoint-deprecated] at /t/live.json
	in API DELETE /billing/credit-schedule
		endpoint deprecated

info	[response-property-deprecated] at /t/live.json
	in API GET /billing/state
		response property `data/creditSchedule` deprecated

info	[response-property-deprecated] at /t/live.json
	in API GET /billing/state
		response property `data/subscription/paymentMethodNeededBy` deprecated



## 2026-12-18T13:56Z

4 changes: 0 error, 0 warning, 4 info
info	[response-required-property-added] at /t/live.json
	in API POST /jobs
		added the required property `data/anyOf[#/components/schemas/JobCompletedOnSubmit]/terminal` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API POST /jobs
		added the required property `data/anyOf[#/components/schemas/JobReplayed]/terminal` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API POST /jobs
		added the required property `data/terminal` to the response with the `201` status

info	[response-required-property-added] at /t/live.json
	in API GET /jobs/types
		added the required property `data/items/label` to the response with the `200` status



## 2026-12-09T14:34Z

14 changes: 0 error, 0 warning, 14 info
info	[new-optional-request-parameter] at /t/live.json
	in API POST /jobs
		added the new optional `query` request parameter `wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitAnyJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitCaptionBurnJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitCaptionsAnimateJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitCompressTargetJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitFfmpegJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitFfprobeJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitImageEditJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitImageGenerateJob]/wait`

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitImageUpscaleJob]/wait`

info	[response-success-status-added] at /t/live.json
	in API POST /jobs
		added the success response with the status `202`

info	[new-optional-request-parameter] at /t/live.json
	in API GET /jobs/{id}
		added the new optional `query` request parameter `wait`

info	[response-non-success-status-added] at /t/live.json
	in API POST /webhooks/deliveries/{id}/retry
		added the non-success response with the status `429`

info	[response-non-success-status-added] at /t/live.json
	in API PATCH /webhooks/endpoints/{id}
		added the non-success response with the status `409`



## 2026-12-08T02:52Z

2 changes: 0 error, 0 warning, 2 info
info	[response-required-property-added] at /t/live.json
	in API GET /orgs
		added the required property `data/items/plan` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API GET /status/history
		endpoint added



## 2026-12-07T12:58Z

5 changes: 0 error, 0 warning, 5 info
info	[response-optional-property-added] at /t/live.json
	in API GET /invitations/{id}/preview
		added the optional property `data/workspace/logo` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /orgs
		added the required property `data/items/logoUrl` to the response with the `200` status

info	[response-optional-property-added] at /t/live.json
	in API GET /orgs/current
		added the optional property `data/org/logo` to the response with the `200` status

info	[new-optional-request-property] at /t/live.json
	in API PATCH /orgs/current
		added the new optional request property `logo`

info	[endpoint-added] at /t/live.json
	in API GET /orgs/{id}/logo
		endpoint added



## 2026-12-06T11:43Z

6 changes: 0 error, 0 warning, 6 info
info	[webhook-added] at /t/live.json
	in components/webhooks
		webhook `service.status_changed` added

info	[response-required-property-added] at /t/live.json
	in API GET /billing/state
		added the required property `data/subscription/paymentMethodNeededBy` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API GET /status
		endpoint added

info	[endpoint-added] at /t/live.json
	in API GET /status/{component}
		endpoint added

info	[request-property-enum-value-added] at /t/live.json
	in API POST /webhooks/endpoints
		added the new `service.status_changed` enum value to the request property `subscribedEvents/items`

info	[request-property-enum-value-added] at /t/live.json
	in API PATCH /webhooks/endpoints/{id}
		added the new `service.status_changed` enum value to the request property `subscribedEvents/items`



## 2026-12-03T00:12Z

1 changes: 0 error, 0 warning, 1 info
info	[new-optional-request-property] at /t/live.json
	in API POST /billing/checkout/credits/charge
		added the new optional request property `autoRecharge`



## 2026-11-29T22:15Z

44 changes: 2 error, 0 warning, 42 info
error	[response-body-wrapped-in-one-of]
	in API POST /assets
		the response body was restructured into a oneOf, so a field that was previously guaranteed may no longer be present

error	[response-property-one-of-added] at /t/live.json
	in API POST /compose/validate
		added `subschema #1, subschema #2` to the `data` response property `oneOf` list for the response status `200`

info	[response-required-property-added] at /t/live.json
	in API GET /account/capabilities
		added the required property `data/limits/cpuBurstCores` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /account/capabilities
		added the required property `data/limits/gpuCards` to the response with the `200` status

info	[response-optional-property-removed] at /a/openapi.json
	in API POST /assets
		removed the optional property `upload` from the response with the `200` status

info	[response-property-became-enum] at /t/live.json
	in API POST /assets
		the `status` response property for the response status `200` was restricted to a list of enum values

info	[endpoint-added] at /t/live.json
	in API GET /billing/auto-recharge
		endpoint added

info	[endpoint-added] at /t/live.json
	in API PUT /billing/auto-recharge
		endpoint added

info	[endpoint-added] at /t/live.json
	in API POST /billing/auto-recharge/card
		endpoint added

info	[endpoint-added] at /t/live.json
	in API POST /billing/checkout/credits/charge
		endpoint added

info	[new-optional-request-property] at /t/live.json
	in API POST /billing/checkout/plan
		added the new optional request property `interval`

info	[request-property-enum-value-added] at /t/live.json
	in API POST /billing/checkout/plan
		added the new `max` enum value to the request property `plan`

info	[response-required-property-added] at /t/live.json
	in API POST /billing/checkout/plan
		added the required property `data/oneOf[subschema #2]/charge` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API POST /billing/checkout/plan
		added the required property `data/oneOf[subschema #2]/effectiveAt` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API POST /billing/checkout/plan/charge
		endpoint added

info	[endpoint-added] at /t/live.json
	in API GET /billing/checkout/{id}
		endpoint added

info	[endpoint-added] at /t/live.json
	in API GET /billing/details
		endpoint added

info	[endpoint-added] at /t/live.json
	in API PUT /billing/details
		endpoint added

info	[response-required-property-added] at /t/live.json
	in API GET /billing/history
		added the required property `data/items/forPlan` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /billing/history
		added the required property `meta/pages` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API GET /billing/history/{id}
		endpoint added

info	[response-required-property-added] at /t/live.json
	in API GET /billing/payment-methods
		added the required property `data/items/isBackup` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /billing/payment-methods
		added the required property `data/items/label` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API PATCH /billing/payment-methods/{id}/backup
		endpoint added

info	[response-required-property-added] at /t/live.json
	in API PATCH /billing/payment-methods/{id}/default
		added the required property `data/overdue` to the response with the `200` status

info	[endpoint-added] at /t/live.json
	in API GET /billing/pending-payments
		endpoint added

info	[response-required-property-added] at /t/live.json
	in API GET /billing/state
		added the required property `data/chargeableMethods` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /billing/state
		added the required property `data/subscription/downgradesAtPeriodEnd` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /billing/state
		added the required property `data/subscription/scheduledChange` to the response with the `200` status

info	[new-optional-request-property] at /t/live.json
	in API PATCH /billing/subscription
		added the new optional request property `comment`

info	[new-optional-request-property] at /t/live.json
	in API PATCH /billing/subscription
		added the new optional request property `reason`

info	[endpoint-added] at /t/live.json
	in API DELETE /billing/subscription/scheduled-change
		endpoint added

info	[response-required-property-added] at /t/live.json
	in API GET /billing/transactions
		added the required property `data/items/paymentMethod` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /billing/transactions
		added the required property `meta/pages` to the response with the `200` status

info	[response-property-one-of-removed] at /a/openapi.json
	in API POST /compose/validate
		removed `subschema #1, subschema #2` from the `data` response property `oneOf` list for the response status `200`

info	[response-required-property-added] at /t/live.json
	in API GET /jobs
		added the required property `meta/pages` to the response with the `200` status

info	[new-optional-request-property] at /t/live.json
	in API POST /jobs
		added the new optional request property `anyOf[#/components/schemas/SubmitFfmpegJob]/params/gpu`

info	[response-required-property-added] at /t/live.json
	in API GET /orgs/current/settings
		added the required property `data/renewalReceiptsEnabled` to the response with the `200` status

info	[new-optional-request-property] at /t/live.json
	in API PATCH /orgs/current/settings
		added the new optional request property `renewalReceiptsEnabled`

info	[response-required-property-added] at /t/live.json
	in API PATCH /orgs/current/settings
		added the required property `data/renewalReceiptsEnabled` to the response with the `200` status

info	[response-property-type-specialized] at /t/live.json
	in API GET /webhooks/deliveries
		the `meta/offset` response's property `type` was narrowed from `number` to `integer` for status `200`

info	[response-required-property-added] at /t/live.json
	in API GET /webhooks/deliveries
		added the required property `meta/page` to the response with the `200` status

info	[response-required-property-added] at /t/live.json
	in API GET /webhooks/deliveries
		added the required property `meta/pages` to the response with the `200` status

info	[response-property-type-specialized] at /t/live.json
	in API POST /webhooks/endpoints/{id}/test
		the `data/statusCode` response's property `type` was narrowed from `number, null` to `integer, null` for status `200`



