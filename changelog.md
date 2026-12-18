## 9.0.1 - 2026-12-18
* chore: update JSDoc to mark enrollment.accepted as no longer sent
* Clarify in documentation that the `enrollment.accepted` webhook event
* is no longer sent by the API. Update the example in `WebhookEvent`
* to use `enrollment.elected` instead of `enrollment.accepted`.
* Key changes:
* Updated `EventName` JSDoc: `enrollment.accepted` now noted as "(no longer sent)"
* Updated `ListWebhookEventsRequest` JSDoc: same clarification for `enrollment.accepted`
* Updated `WebhookEvent.event_name` JSDoc example from `enrollment.accepted` to `enrollment.elected`
* 🌿 Generated with Fern

## 9.0.0 - 2026-11-25
### Breaking Changes
* **`MemberEnrollment.requires_qle_for_termination`** — new required `boolean` field added to `MemberEnrollment`; callers that construct or mock `MemberEnrollment` objects must add `requires_qle_for_termination: boolean` to avoid compile errors.
* **`MemberEnrollment.plan_selection_required`** — new required `boolean` field added to `MemberEnrollment`; callers that construct or mock `MemberEnrollment` objects must add `plan_selection_required: boolean` to avoid compile errors.
### Changed
* **`TerminateEnrollmentRequest.carrier_coverage_end_date`** — JSDoc updated to clarify the field is accepted for any enrollment whose benefit requires an external plan (`requires_external_plan`), not only ICHRA enrollments.
* **`EnrollmentsClient` termination method** — documentation updated to reflect that a qualifying life event is not required for any allowance-based benefit (ICHRA, QSEHRA, or GCHRA), not just ICHRA.

## 8.0.1 - 2026-11-20
* chore: update JSDoc to generalize ICHRA-specific terminology
* Replace ICHRA-specific language in documentation comments with broader
* terminology that reflects support for all external-plan and allowance-based
* benefits, not just ICHRA.
* Key changes:
* Updated `BenefitPlanYearDetail` and `BenefitPlanYearList` JSDoc: `network_names` now documents "external-plan benefits" and empty-array case; `premium_in_cents` now references "external-plan benefit" instead of "ICHRA benefit"
* Updated `ContributionStrategy` JSDoc: description and field comments now use "allowance-based" / "allowance classes" instead of "ICHRA"
* Updated `IchraContributionClass` JSDoc: class-level comment now reads "allowance contribution class" instead of "ICHRA contribution class"
* 🌿 Generated with Fern

## 8.0.0 - 2026-11-18
### Breaking Changes
* **`MemberLegalDependent.legal_dependent_id`** — new required `string` field added to the `MemberLegalDependent` interface; callers that construct or mock `MemberLegalDependent` objects directly must add `legal_dependent_id: string` to avoid compile errors.
### Added
* **`BenefitFamily.Hra`** and **`BenefitFamilyParamItem.Hra`** — new `"hra"` enum value added to both benefit-family enumerations.
* **`ProductCode.QsehraReimbursementOnly`** and **`ProductCode.GchraReimbursementOnly`** — two new product-code values (`QSEHRA_REIMBURSEMENT_ONLY`, `GCHRA_REIMBURSEMENT_ONLY`) added to the `ProductCode` enum and reflected in the JSDoc of `BenefitSummary`, `DigitalBenefitCard`, and `MemberEnrollment`.

## 7.1.0 - 2026-11-10
### Added
* **`GetEmployeesRequest["X-Vitable-Organization"]`** — new optional field that forwards an `X-Vitable-Organization` header, letting callers with multi-organization credentials specify which organization to act as.
* **`PatchedUpdateEmployeeRequest["X-Vitable-Organization"]`** — same optional organization-scoping header for the employee update endpoint.
* **`UnprocessableEntityError`** — the employee update method now throws `UnprocessableEntityError` on 422 responses (e.g. `email_taken`, `invalid_account_update`).

## 7.0.1 - 2026-11-06
* chore: update JSDoc for employee update endpoint with 409 conflict detail
* Expand the documentation comment on the employee update method to describe
* the new 409 `employer_has_hris_connection` error response. The comment now
* clarifies which operations are blocked when an employer has an active,
* pending, or inactive HRIS connection, and notes that paused connections
* do not block requests. Re-sending current values with a new effective_date
* remains allowed.
* Key changes:
* Updated JSDoc on `EmployeesClient` patch/update method to document the 409 conflict behavior for employers with HRIS connections
* Clarified that paused HRIS connections do not block the request
* Noted that re-sending current values with a new effective_date is permitted
* 🌿 Generated with Fern

## 7.0.0 - 2026-11-05
### Breaking Changes
* **`MemberEnrollment.requires_external_plan`** — new required boolean field added to the `MemberEnrollment` interface; callers that construct or mock `MemberEnrollment` objects directly must add `requires_external_plan: boolean` to avoid compile errors.

## 6.3.0 - 2026-11-03
### Added
* **`ElectionStatusItem.Upcoming`** and **`PlanYearEnrollmentElectionStatus.Upcoming`** — new enum value representing an enrollment whose window has not yet opened; the `election_status` field on `MemberEnrollment` and `PlanYearEnrollment` will now return `"Upcoming"` for such enrollments.

## 6.2.0 - 2026-10-26
### Added
* **`TerminateEnrollmentRequest.carrier_coverage_end_date`** — new optional field allowing ICHRA callers to supply the actual last day the carrier policy covered the member; coverage end is derived automatically when omitted.
* **`MemberEnrollment.answered_at`** — new optional field exposing the timestamp when the employee enrolled or waived.

## 6.1.0 - 2026-10-16
### Added
* **`Member.individual_income_in_cents`** — new optional field exposing the member's annual individual income in cents, if provided.
* **`Member.household_income_in_cents`** — new optional field exposing the member's annual household income in cents, if provided.
* **`MemberAddress.county_name`** — new optional field exposing the member's county name, if known.

## 6.0.0 - 2026-10-15
### Breaking Changes
* **`MemberEnrollment.in_last_month_of_coverage`** has been renamed to **`plan_year_ends_this_month`**. Update all references from `enrollment.in_last_month_of_coverage` to `enrollment.plan_year_ends_this_month`. The field now specifically reflects whether today falls in the final month of the plan year (driving Reissue availability), rather than the member's individual coverage window.

## 5.2.0 - 2026-10-02
### Added
* **`MembersClient.createDependent()`** — new method that saves a spouse or child dependent for a member, posting to `v1/members/{member_id}/dependents`; returns `SavedMemberDependentResponse` with a `created` flag indicating whether a new relationship was created or an existing one was reused.
* **`CreateMemberDependentRequest`** — new request type for the `createDependent` method, with required fields `member_id`, `first_name`, `last_name`, `date_of_birth`, `relationship`, and `address`, plus optional fields for `suffix`, `sex_at_birth`, `gender`, `email`, and `phone`.
* **`CreateMemberDependentAddressRequest`** — new address sub-type used within `CreateMemberDependentRequest`, supporting all US states and territories.
* **`SavedMemberDependent`** and **`SavedMemberDependentResponse`** — new response types returned by `createDependent`, including the dependent's `member_id`, `legal_dependent_id`, `relationship`, `date_of_birth`, `age`, and a `created` boolean.
### Fixed
* **`Gender`** enum display labels corrected: `Non-binary` (was `Non Binary`) and `Prefer not to respond` (was `Prefer Not To Respond`).

## 5.1.2 - 2026-10-02
* chore: clarify in_last_month_of_coverage field documentation
* Update the JSDoc comment for `MemberEnrollment.in_last_month_of_coverage`
* to more precisely describe the coverage window logic it reflects.
* Key changes:
* `MemberEnrollment.in_last_month_of_coverage` doc now specifies that "today" is evaluated in ET (Eastern Time) and that the final month is determined by the earliest of termination, subscription end, plan-year end, and selected-plan end dates (in addition to the plan-year coverage window)
* 🌿 Generated with Fern

## 5.1.1 - 2026-10-01
* chore: clarify phone and country field documentation
* Update JSDoc comments for two request/input fields to provide more
* precise usage guidance for SDK consumers.
* Key changes:
* `PatchedUpdateEmployeeRequest.phone` doc now specifies it accepts a 10-digit US phone number and that formatting characters and a leading 1 are ignored
* `EmployeeAddressInput.country` doc now clarifies that only US addresses are supported and the value is ignored
* 🌿 Generated with Fern

## 5.1.0 - 2026-09-28
### Added
* **`PlanYearIchraAffordability`** — new enum with values `Affordable` and `Not Affordable` representing whether an ICHRA plan year was configured as affordable.
* **`MemberEnrollment.plan_year_ichra_affordability`** — new nullable `PlanYearIchraAffordability | null` field indicating the ICHRA affordability setting for the plan year; `null` for non-ICHRA rows or when not configured.
* **`PlanYearEnrollment.plan_year_ichra_affordability`** — new nullable `PlanYearIchraAffordability | null` field with the same semantics as the `MemberEnrollment` counterpart.

## 5.0.0 - 2026-09-24
### Breaking Changes
* **`AccessMethod`** has been removed and replaced by `PayrollAccessMethod`. Update any imports or type annotations from `AccessMethod` to `PayrollAccessMethod`; the string values (`SELF_SETUP`, `NEEDS_HELP`) are unchanged.
* **`AdditionalAccessMethod`** has been removed and replaced by `PayrollAccessMethod`. Update any imports or type annotations from `AdditionalAccessMethod` to `PayrollAccessMethod`.
* **`SubmitPayrollAccessSetupRequest.access_method`** type has changed from `AccessMethod` to `PayrollAccessMethod`. Update usages accordingly.
* **`SubmitPayrollAccessSetupRequest.additional_access_method`** type has changed from `AdditionalAccessMethod` to `PayrollAccessMethod`. Update usages accordingly.
* **`BenefitPlanNetwork.address`** type has changed from `Address` to `DetailedAddress`. Callers that type-annotate this field must update to `DetailedAddress`.
### Added
* **`PayrollAccessMethod`** — new consolidated enum replacing the former `AccessMethod` and `AdditionalAccessMethod` enums, with the same `SELF_SETUP` and `NEEDS_HELP` values.
* **`DetailedAddress`** — new interface extending the address shape with optional `latitude`, `longitude`, `county_fips_code`, and `county_name` fields.

## 4.1.0 - 2026-09-22
### Added
* **`MemberEnrollment.enrolled_date`** — new nullable `string | null` field representing the date a member enrolled (YYYY-MM-DD); returns `null` for rows that are not elections.

## 4.0.0 - 2026-09-16
### Breaking Changes
* **`organizations.create()`** has been removed. The `OrganizationsClient` no longer exposes a method to onboard a new partner organization; callers must remove any invocations of this method.
* **`CreateOrganizationRequest`** interface has been removed. Any imports or type annotations referencing this interface must be deleted.
* **`Organization`** type has been removed. Callers that import or annotate with `Organization` must migrate to `OrganizationMembership`, which is the type now returned by the list endpoint.
### Changed
* **`OrganizationType`** enum value display labels have been updated to title-case (e.g. `BROKERAGE` → `Brokerage`, `GENERAL_AGENT` → `General Agent`). The underlying string values are unchanged.

## 3.0.0 - 2026-09-11
### Breaking Changes
* **`CreateOrganizationRequestType`** has been removed. The `type` field on `CreateOrganizationRequest` now uses `OrganizationType` instead. Update any imports or type annotations from `CreateOrganizationRequestType` to `OrganizationType`; the string values (`BROKERAGE`, `TPA`, etc.) are unchanged.
* **`OrganizationsListResponse.organizations`** element type has changed from `Organization` to `OrganizationMembership`. Callers that type-annotate or destructure elements of this array must update to `OrganizationMembership`.
### Added
* **`OrganizationMembership`** — new interface returned in `OrganizationsListResponse.organizations`, extending the organization shape with a `role` field indicating the caller's role in each organization.
* **`OrganizationUserRole`** — new enum with values `ADMIN`, `OPERATIONS`, `SALES`, and `ENROLLMENT_AGENT`, representing the caller's role within an organization.

## 2.1.0 - 2026-09-08
### Added
* **`XVitableOrganization`** — new string type representing the `X-Vitable-Organization` request header, used to scope requests to a specific organization when credentials span multiple organizations.
* **`"X-Vitable-Organization"` header field** — optional property added to all employer, enrollment, and member request interfaces (e.g. `ListEmployersRequest`, `GetEnrollmentsRequest`, `ListMembersRequest`), allowing callers to target a specific organization per request.
* **`ListHrisProvidersEmployersRequest`** — new request interface for the list HRIS providers endpoint, supporting the optional `X-Vitable-Organization` header; passed as an optional parameter to `employers.listHrisProviders()` with no impact on existing call sites.

## 2.0.0 - 2026-09-08
### Breaking Changes
* **`Operation`** has been removed and replaced by **`GroupMemberSyncFailureOperation`**. Update any imports or references from `Operation` to `GroupMemberSyncFailureOperation`; the values (`add`, `remove`) remain the same.
* **`GroupMemberSyncFailure.operation`** now has type `GroupMemberSyncFailureOperation` instead of `Operation`. Callers that type-annotate this field must update the annotation accordingly.

