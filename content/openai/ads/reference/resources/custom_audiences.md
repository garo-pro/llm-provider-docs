# Custom Audiences

## Add Custom Audience Members

**post** `/custom_audiences/{custom_audience_id}/add`

Add uploaded or inline identifiers to an existing custom audience.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `custom_audience_id: string`

### Body Parameters

Content type: `application/json`

- `expected_revision: optional integer`

  `minimum: 0`

- `file_id: optional string`

- `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

  - `"auto"`

- `identifier_type: optional CustomAudienceIdentifierTypeParam`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

- `identifiers: optional array of CustomAudienceInlineIdentifierParams`

  - `identifier: string`

    `minLength: 1`

  - `identifier_type: CustomAudienceIdentifierTypeParam`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/add \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```

## Archive Custom Audience

**post** `/custom_audiences/{custom_audience_id}/archive`

Archive a custom audience for the authenticated ad account.

### Path Parameters

- `custom_audience_id: string`

### Returns

- `CustomAudienceItemBody object { id, created_at, description, 9 more }`

  - `id: string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `hash_spec_version: string`

  - `invalid_identifier_count_range: string`

  - `matched_identifier_count_range: string`

  - `matched_user_count_range: string`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `uploaded_identifier_count_range: string`

  - `membership_revision: optional integer`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/archive \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "description": "description",
  "hash_spec_version": "hash_spec_version",
  "invalid_identifier_count_range": "invalid_identifier_count_range",
  "matched_identifier_count_range": "matched_identifier_count_range",
  "matched_user_count_range": "matched_user_count_range",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "uploaded_identifier_count_range": "uploaded_identifier_count_range",
  "membership_revision": 0
}
```

## Cancel Custom Audience Operation

**post** `/custom_audiences/{custom_audience_id}/operations/{operation_id}/cancel`

Cancel an accepted ADD or REMOVE operation before membership changes begin. Operations already applying changes cannot be canceled.

### Path Parameters

- `custom_audience_id: string`

- `operation_id: string`

  `minLength: 1`, `maxLength: 128`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/operations/$OPERATION_ID/cancel \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```

## Create Custom Audience

**post** `/custom_audiences`

Create a custom audience from an uploaded file, or without a file when small audiences are enabled for the account. Processing and publication are asynchronous.

### Body Parameters

Content type: `application/json`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `description: optional string`

- `file_id: optional string`

  Uploaded file ID. Omit all file fields to create an empty audience when small audiences are enabled for the account.

- `file_size: optional integer`

  `minimum: 1`, `maximum: 500000000`

- `filename: optional string`

  `minLength: 1`, `maxLength: 255`

- `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

  - `"auto"`

- `identifier_type: optional CustomAudienceIdentifierTypeParam`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

- `mimetype: optional string`

  `minLength: 1`, `maxLength: 255`

### Returns

- `CustomAudienceItemBody object { id, created_at, description, 9 more }`

  - `id: string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `hash_spec_version: string`

  - `invalid_identifier_count_range: string`

  - `matched_identifier_count_range: string`

  - `matched_user_count_range: string`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `uploaded_identifier_count_range: string`

  - `membership_revision: optional integer`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "name": "xxx"
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "description": "description",
  "hash_spec_version": "hash_spec_version",
  "invalid_identifier_count_range": "invalid_identifier_count_range",
  "matched_identifier_count_range": "matched_identifier_count_range",
  "matched_user_count_range": "matched_user_count_range",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "uploaded_identifier_count_range": "uploaded_identifier_count_range",
  "membership_revision": 0
}
```

## Get Custom Audience

**get** `/custom_audiences/{custom_audience_id}`

Get a custom audience for the authenticated ad account.

### Path Parameters

- `custom_audience_id: string`

### Query Parameters

- `matched_count_granularity: optional CustomAudienceMatchedCountGranularityParam`

  - `"granular"`

### Returns

- `CustomAudienceItemBody object { id, created_at, description, 9 more }`

  - `id: string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `hash_spec_version: string`

  - `invalid_identifier_count_range: string`

  - `matched_identifier_count_range: string`

  - `matched_user_count_range: string`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `uploaded_identifier_count_range: string`

  - `membership_revision: optional integer`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "description": "description",
  "hash_spec_version": "hash_spec_version",
  "invalid_identifier_count_range": "invalid_identifier_count_range",
  "matched_identifier_count_range": "matched_identifier_count_range",
  "matched_user_count_range": "matched_user_count_range",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "uploaded_identifier_count_range": "uploaded_identifier_count_range",
  "membership_revision": 0
}
```

## Get Custom Audience Operation

**get** `/custom_audiences/{custom_audience_id}/operations/{operation_id}`

Retrieve the privacy-safe lifecycle state of a custom audience operation.

### Path Parameters

- `custom_audience_id: string`

- `operation_id: string`

  `minLength: 1`, `maxLength: 128`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/operations/$OPERATION_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```

## List Custom Audience Operations

**get** `/custom_audiences/{custom_audience_id}/operations`

List accepted custom audience operations for the authenticated ad account.

### Path Parameters

- `custom_audience_id: string`

### Query Parameters

- `cursor: optional string`

  `minLength: 1`

- `limit: optional integer`

  `minimum: 1`, `maximum: 100`

### Returns

- `CustomAudienceMembershipOperationsResource object { data, has_more, next_cursor, object }`

  - `data: array of CustomAudienceMembershipOperationBody`

    - `custom_audience_id: string`

    - `operation: string`

    - `operation_id: string`

    - `status: string`

    - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

      Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

      - `code: string`

        Stable code for an advertiser-actionable failure.

      - `message: string`

        Safe explanation and suggested corrective action.

  - `has_more: boolean`

  - `next_cursor: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/operations \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "custom_audience_id": "custom_audience_id",
      "operation": "operation",
      "operation_id": "operation_id",
      "status": "status",
      "failure_reason": {
        "code": "code",
        "message": "message"
      }
    }
  ],
  "has_more": true,
  "next_cursor": "next_cursor",
  "object": "object"
}
```

## List Custom Audiences

**get** `/custom_audiences`

List custom audiences for the authenticated ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `custom_audience_ids: optional array of string`

  `maxItems: 500`

- `intended_use: optional CustomAudienceIntendedUseParam`

  - `"inclusion"`

  - `"exclusion"`

  - `"bid_multiplier"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `matched_count_granularity: optional CustomAudienceMatchedCountGranularityParam`

  - `"granular"`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

- `policy_revision: optional string`

  `minLength: 64`, `maxLength: 64`

### Returns

- `CustomAudiencesResource object { data, first_id, has_more, 3 more }`

  - `data: array of CustomAudienceItemBody`

    - `id: string`

    - `created_at: integer`

      `format: unixtime`

    - `description: string or null`

    - `hash_spec_version: string`

    - `invalid_identifier_count_range: string`

    - `matched_identifier_count_range: string`

    - `matched_user_count_range: string`

    - `name: string`

    - `status: string`

    - `updated_at: integer`

      `format: unixtime`

    - `uploaded_identifier_count_range: string`

    - `membership_revision: optional integer`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

  - `policy_revision: optional string`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "created_at": 0,
      "description": "description",
      "hash_spec_version": "hash_spec_version",
      "invalid_identifier_count_range": "invalid_identifier_count_range",
      "matched_identifier_count_range": "matched_identifier_count_range",
      "matched_user_count_range": "matched_user_count_range",
      "name": "name",
      "status": "status",
      "updated_at": 0,
      "uploaded_identifier_count_range": "uploaded_identifier_count_range",
      "membership_revision": 0
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object",
  "policy_revision": "policy_revision"
}
```

## Merge Custom Audiences

**post** `/custom_audiences/merge`

Create an independent custom audience containing all matched source members.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Body Parameters

Content type: `application/json`

- `custom_audience_ids: array of string`

  `maxItems: 64`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/merge \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "custom_audience_ids": [
            "string"
          ],
          "name": "xxx"
        }'
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```

## Remove Custom Audience Members

**post** `/custom_audiences/{custom_audience_id}/remove`

Remove uploaded or inline identifiers from an existing custom audience.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `custom_audience_id: string`

### Body Parameters

Content type: `application/json`

- `expected_revision: optional integer`

  `minimum: 0`

- `file_id: optional string`

- `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

  - `"auto"`

- `identifier_type: optional CustomAudienceIdentifierTypeParam`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

- `identifiers: optional array of CustomAudienceInlineIdentifierParams`

  - `identifier: string`

    `minLength: 1`

  - `identifier_type: CustomAudienceIdentifierTypeParam`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/remove \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```

## Replace Custom Audience Members

**post** `/custom_audiences/{custom_audience_id}/replace`

Replace an existing audience using an uploaded file and its current revision.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `custom_audience_id: string`

### Body Parameters

Content type: `application/json`

- `expected_revision: integer`

  `minimum: 0`

- `file_id: string`

- `file_size: optional integer`

  `minimum: 1`, `maximum: 500000000`

- `filename: optional string`

  `minLength: 1`, `maxLength: 255`

- `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

  - `"auto"`

- `identifier_type: optional CustomAudienceIdentifierTypeParam`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

- `mimetype: optional string`

  `minLength: 1`, `maxLength: 255`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/replace \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "expected_revision": 0,
          "file_id": "file_id"
        }'
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```

## Resume Custom Audience Operation

**post** `/custom_audiences/{custom_audience_id}/operations/{operation_id}/resume`

Resume an existing ADD or REMOVE operation using its original inputs and checkpoints. No request body or Idempotency-Key is required.

### Path Parameters

- `custom_audience_id: string`

- `operation_id: string`

  `minLength: 1`, `maxLength: 128`

### Returns

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/operations/$OPERATION_ID/resume \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```
