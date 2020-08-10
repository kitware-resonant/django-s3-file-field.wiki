## Current upload workflow:
* Define a `forms.S3FormFileField` on a `Form`
* `forms.S3FormFileField` automatically contains a `widgets.S3FileInput`
* `widgets.S3FileInput`, when rendered as HTML, includes a TypeScript library
* The TS code runs when a file is added to the HTML element
* The TS code makes an API call to `api/s3-upload/upload-prepare/`
  * This call contains `name` (not totally sure what this is)
* `api/s3-upload/upload-prepare/` returns S3 credentials and a Django-signed S3-key
* The TS code does the upload directly to S3
* The TS code makes an API call to `api/s3-upload/upload-finalize/`
  * This call contains:
    * `name`
    * `status`
    * `id`
    * `signature` (probably the Django-signed S3-key)
* `api/s3-upload/upload-finalize/` validates the signature and fires an internal Django signal `s3_file_field_upload_finalize`
* `api/s3-upload/upload-finalize/` returns the same data as it was passed, but resigns the signature
* The TS code takes some data (maybe what was returned by finalize), and attaches it to the HTML file widget
* When the form is submitted, `widgets.S3FileInput` deserializes the JSON, wraps it with an `widgets.S3FakeFile`, then makes that the value of the widget
* When the `forms.S3FormFileField` validates, it ensures that the `widgets.S3FakeFile.signature` is valid
* When a model instance's `fields.S3FieldFile` is assigned an `widgets.S3FakeFile` as a value, it sets the `widgets.S3FakeFile.name` as the `fields.S3FieldFile.name`
  * `fields.S3FieldFile.name` is what gets saved to the database
  * `fields.S3FieldFile.name` is probably the full S3 key