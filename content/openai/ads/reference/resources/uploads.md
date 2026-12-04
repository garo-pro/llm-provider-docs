# Uploads

## Upload Blob

**post** `/uploads`

Upload a file and return a file id.

Upload a UTF-8 CSV or TXT customer list with the dedicated `POST /uploads`
endpoint. Set `purpose` to `custom_audience` and save the returned `file_id`.

Use the file ID, original filename, MIME type, and exact file size to
[create a custom audience](https://developers.openai.com/ads/custom-audiences#create-the-custom-audience).
You can also use an uploaded file to
[add, remove, or replace audience members](https://developers.openai.com/ads/custom-audiences#add-or-remove-using-a-file).
CSV files can combine email, phone, GAID, and hashed identifier columns when the
audience request sets `identifier_resolution` to `auto`. See
[audience file requirements](https://developers.openai.com/ads/custom-audiences#prepare-an-audience-file).

### Body Parameters

Content type: `multipart/form-data`

- `file: string`

  UTF-8 CSV or TXT audience file sent as multipart/form-data. Retain the returned file ID and the original filename, MIME type and exact byte size for the audience operation.

- `purpose: optional UploadBlobPurposeParam`

  The upload's intended use. This field is required unless the authenticated ad account is enrolled in the custom-audience compatibility rollout. For enrolled accounts, an omitted value defaults to `custom_audience`.

  - `"custom_audience"`

### Returns

- `UploadBlobResource object { file_id }`

  - `file_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/uploads \
    -H 'Content-Type: multipart/form-data' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -F 'file=@/path/to/file'
```

#### 200 — Example

```json
{
  "file_id": "file_id"
}
```
