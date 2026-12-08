# StudentPlacements

## Overview

### Available Operations

* [list](#list) - List StudentPlacements
* [create](#create) - Create a new StudentPlacement
* [search](#search) - Search StudentPlacements
* [get](#get) - Get a StudentPlacement
* [delete](#delete) - Delete a StudentPlacement
* [update](#update) - Update a StudentPlacement
* [archive](#archive) - Archive a student placement
* [restore](#restore) - Restore an archived student placement

## list

Returns a paginated list of all `StudentPlacements` in your organization.

### Example Usage

<!-- UsageSnippet language="python" operationID="StudentPlacementList" method="get" path="/student-placement" example="responseExample" -->
```python
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.list(limit=1, offset=0)

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           | Example                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `limit`                                                                                                               | *Optional[int]*                                                                                                       | :heavy_minus_sign:                                                                                                    | The maximum number of StudentPlacements to return (default: 50) when listing StudentPlacements                        | 1                                                                                                                     |
| `offset`                                                                                                              | *Optional[int]*                                                                                                       | :heavy_minus_sign:                                                                                                    | The number of StudentPlacements to skip before starting to return results (default: 0) when listing StudentPlacements | 0                                                                                                                     |
| `retries`                                                                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                      | :heavy_minus_sign:                                                                                                    | Configuration to override the default retry behavior of the client.                                                   |                                                                                                                       |

### Response

**[models.StudentPlacementListResponse](../../models/studentplacementlistresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.Error400ResponseBody | 400                         | application/json            |
| errors.Error401ResponseBody | 401                         | application/json            |
| errors.Error403ResponseBody | 403                         | application/json            |
| errors.Error404ResponseBody | 404                         | application/json            |
| errors.Error409ResponseBody | 409                         | application/json            |
| errors.Error429ResponseBody | 429                         | application/json            |
| errors.Error500ResponseBody | 500                         | application/json            |
| errors.MeitnerDefaultError  | 4XX, 5XX                    | \*/\*                       |

## create

Create a new StudentPlacement

### Example Usage: errorExample

<!-- UsageSnippet language="python" operationID="StudentPlacementCreate" method="post" path="/student-placement" example="errorExample" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.create(student_id="123e4567-e89b-12d3-a456-426614174000", school_id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="SWE", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="deu", modern_language_in_language_choice="fra", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```
### Example Usage: requestExample

<!-- UsageSnippet language="python" operationID="StudentPlacementCreate" method="post" path="/student-placement" example="requestExample" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.create(student_id="123e4567-e89b-12d3-a456-426614174000", school_id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="ARA", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="DEU", modern_language_in_language_choice="FRA", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```
### Example Usage: responseExample

<!-- UsageSnippet language="python" operationID="StudentPlacementCreate" method="post" path="/student-placement" example="responseExample" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.create(student_id="123e4567-e89b-12d3-a456-426614174000", school_id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="SWE", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="deu", modern_language_in_language_choice="fra", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```
### Example Usage: validationError

<!-- UsageSnippet language="python" operationID="StudentPlacementCreate" method="post" path="/student-placement" example="validationError" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.create(student_id="123e4567-e89b-12d3-a456-426614174000", school_id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="SWE", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="deu", modern_language_in_language_choice="fra", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                 | Type                                                                                                                                                                                      | Required                                                                                                                                                                                  | Description                                                                                                                                                                               | Example                                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `student_id`                                                                                                                                                                              | *str*                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                        | The ID of the student the placement belongs to                                                                                                                                            | 123e4567-e89b-12d3-a456-426614174000                                                                                                                                                      |
| `school_id`                                                                                                                                                                               | *str*                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                        | The ID of the school the student is placed in                                                                                                                                             | 123e4567-e89b-12d3-a456-426614174000                                                                                                                                                      |
| `school_type`                                                                                                                                                                             | [models.StudentPlacementCreateSchoolType](../../models/studentplacementcreateschooltype.md)                                                                                               | :heavy_check_mark:                                                                                                                                                                        | The school type for the student, if not provided on Create, the school type will be fetched from the school.                                                                              | GR                                                                                                                                                                                        |
| `start_date`                                                                                                                                                                              | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                                                                                              | :heavy_check_mark:                                                                                                                                                                        | The start date of the placement                                                                                                                                                           | 2024-08-01                                                                                                                                                                                |
| `external`                                                                                                                                                                                | [Optional[models.StudentPlacementCreateExternal]](../../models/studentplacementcreateexternal.md)                                                                                         | :heavy_minus_sign:                                                                                                                                                                        | ExternalRequest is the External-object used on Update and Create operations, since it should only be allowed to set SourceID for the student placement, the Source-field is not included. | {<br/>"sourceID": "12345678"<br/>}                                                                                                                                                        |
| `school_year`                                                                                                                                                                             | [OptionalNullable[models.StudentPlacementCreateSchoolYear]](../../models/studentplacementcreateschoolyear.md)                                                                             | :heavy_minus_sign:                                                                                                                                                                        | The school year the student is placed in                                                                                                                                                  | **Example 1:** 1<br/>**Example 2:** null                                                                                                                                                  |
| `has_childcare`                                                                                                                                                                           | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student has childcare                                                                                                                                                         | true                                                                                                                                                                                      |
| `childcare_max_hours`                                                                                                                                                                     | *OptionalNullable[int]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The maximum number of childcare hours per week for the student at this school                                                                                                             | **Example 1:** 15<br/>**Example 2:** null                                                                                                                                                 |
| `mother_tongue`                                                                                                                                                                           | *OptionalNullable[str]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The mother tongue of the student. Language codes follow the ISO 639-3 standard (three-letter codes).                                                                                      | **Example 1:** ARA<br/>**Example 2:** null                                                                                                                                                |
| `modern_language_alternative`                                                                                                                                                             | [OptionalNullable[models.StudentPlacementCreateModernLanguageAlternative]](../../models/studentplacementcreatemodernlanguagealternative.md)                                               | :heavy_minus_sign:                                                                                                                                                                        | The modern language alternative for the student                                                                                                                                           | **Example 1:** EN<br/>**Example 2:** null                                                                                                                                                 |
| `swedish_as_second_language`                                                                                                                                                              | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student has Swedish as their second language                                                                                                                                  | false                                                                                                                                                                                     |
| `mother_tongue_entitled`                                                                                                                                                                  | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student is entitled to mother tongue education. Setting this to false also sets MotherTongueParticipates to false.                                                            | false                                                                                                                                                                                     |
| `mother_tongue_participates`                                                                                                                                                              | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student participates in mother tongue education. Setting this to true also sets MotherTongueEntitled to true.                                                                 | false                                                                                                                                                                                     |
| `modern_language_in_school_choice`                                                                                                                                                        | *OptionalNullable[str]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The language code for the student's modern language in school choice (Skolans val, M1, C-språk). Language codes follow the ISO 639-3 standard (three-letter codes).                       | **Example 1:** DEU<br/>**Example 2:** null                                                                                                                                                |
| `modern_language_in_language_choice`                                                                                                                                                      | *OptionalNullable[str]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The language code for the student's modern language in language choice (Språkval, M2, B-språk). Language codes follow the ISO 639-3 standard (three-letter codes).                        | **Example 1:** FRA<br/>**Example 2:** null                                                                                                                                                |
| `end_date`                                                                                                                                                                                | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                                                                                              | :heavy_minus_sign:                                                                                                                                                                        | The end date of the placement                                                                                                                                                             | **Example 1:** 2025-08-01<br/>**Example 2:** null                                                                                                                                         |
| `retries`                                                                                                                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Configuration to override the default retry behavior of the client.                                                                                                                       |                                                                                                                                                                                           |

### Response

**[models.StudentPlacementCreateResponse](../../models/studentplacementcreateresponse.md)**

### Errors

| Error Type                                        | Status Code                                       | Content Type                                      |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| errors.Error400ResponseBody                       | 400                                               | application/json                                  |
| errors.Error401ResponseBody                       | 401                                               | application/json                                  |
| errors.Error403ResponseBody                       | 403                                               | application/json                                  |
| errors.Error404ResponseBody                       | 404                                               | application/json                                  |
| errors.Error409ResponseBody                       | 409                                               | application/json                                  |
| errors.StudentPlacementCreate422ResponseBodyError | 422                                               | application/json                                  |
| errors.Error429ResponseBody                       | 429                                               | application/json                                  |
| errors.Error500ResponseBody                       | 500                                               | application/json                                  |
| errors.MeitnerDefaultError                        | 4XX, 5XX                                          | \*/\*                                             |

## search

Search for `StudentPlacements` with filtering capabilities.

### Example Usage: errorExample

<!-- UsageSnippet language="python" operationID="StudentPlacementSearch" method="post" path="/student-placement/_search" example="errorExample" -->
```python
from datetime import date
from meitner import Meitner, models
from meitner.utils import parse_datetime
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.search(filter_={
        "equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "not_equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "not_contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "not_like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "not_null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "or_condition": True,
    }, limit=1, offset=0)

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: requestExample

<!-- UsageSnippet language="python" operationID="StudentPlacementSearch" method="post" path="/student-placement/_search" example="requestExample" -->
```python
from datetime import date
from meitner import Meitner, models
from meitner.utils import parse_datetime
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.search(filter_={
        "equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "not_equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "not_contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "not_like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "not_null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "or_condition": True,
    }, limit=1, offset=0)

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: responseExample

<!-- UsageSnippet language="python" operationID="StudentPlacementSearch" method="post" path="/student-placement/_search" example="responseExample" -->
```python
from datetime import date
from meitner import Meitner, models
from meitner.utils import parse_datetime
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.search(filter_={
        "equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "not_equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "not_contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "not_like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "not_null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "or_condition": True,
    }, limit=1, offset=0)

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: validationError

<!-- UsageSnippet language="python" operationID="StudentPlacementSearch" method="post" path="/student-placement/_search" example="validationError" -->
```python
from datetime import date
from meitner import Meitner, models
from meitner.utils import parse_datetime
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.search(filter_={
        "equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "not_equals": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "created_by": "123e4567-e89b-12d3-a456-426614174000",
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_by": "123e4567-e89b-12d3-a456-426614174000",
            },
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "student_id": "123e4567-e89b-12d3-a456-426614174000",
            "school_id": "123e4567-e89b-12d3-a456-426614174000",
            "has_childcare": True,
            "childcare_max_hours": 42,
            "mother_tongue": "example",
            "swedish_as_second_language": True,
            "mother_tongue_entitled": True,
            "mother_tongue_participates": True,
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archive_year": "example",
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_than": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "greater_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "smaller_or_equal": {
            "meta": {
                "created_at": parse_datetime("2024-01-15T10:30:00Z"),
                "updated_at": parse_datetime("2024-01-15T10:30:00Z"),
            },
            "childcare_max_hours": 42,
            "start_date": date.fromisoformat("2024-01-15"),
            "end_date": date.fromisoformat("2024-01-15"),
            "archived_at": parse_datetime("2024-01-15T10:30:00Z"),
            "attendance_minutes_ht": 42,
            "attendance_minutes_vt": 42,
            "absence_unreported_minutes_ht": 42,
            "absence_unreported_minutes_vt": 42,
            "absence_reported_minutes_ht": 42,
            "absence_reported_minutes_vt": 42,
            "absence_partial_unreported_minutes_ht": 42,
            "absence_partial_unreported_minutes_vt": 42,
            "absence_partial_reported_minutes_ht": 42,
            "absence_partial_reported_minutes_vt": 42,
        },
        "contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "not_contains": {
            "id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "meta": {
                "created_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
                "updated_by": [
                    "123e4567-e89b-12d3-a456-426614174000",
                ],
            },
            "external": {
                "source_id": [
                    "example",
                ],
                "source": [
                    "example",
                ],
            },
            "student_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "school_id": [
                "123e4567-e89b-12d3-a456-426614174000",
            ],
            "has_childcare": [
                True,
            ],
            "childcare_max_hours": [
                42,
            ],
            "mother_tongue": [
                "example",
            ],
            "swedish_as_second_language": [
                True,
            ],
            "mother_tongue_entitled": [
                True,
            ],
            "mother_tongue_participates": [
                True,
            ],
            "modern_language_in_school_choice": [
                "example",
            ],
            "modern_language_in_language_choice": [
                "example",
            ],
            "start_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "end_date": [
                date.fromisoformat("2024-01-15"),
            ],
            "archive_year": [
                "example",
            ],
            "attendance_minutes_ht": [
                42,
            ],
            "attendance_minutes_vt": [
                42,
            ],
            "absence_unreported_minutes_ht": [
                42,
            ],
            "absence_unreported_minutes_vt": [
                42,
            ],
            "absence_reported_minutes_ht": [
                42,
            ],
            "absence_reported_minutes_vt": [
                42,
            ],
            "absence_partial_unreported_minutes_ht": [
                42,
            ],
            "absence_partial_unreported_minutes_vt": [
                42,
            ],
            "absence_partial_reported_minutes_ht": [
                42,
            ],
            "absence_partial_reported_minutes_vt": [
                42,
            ],
        },
        "like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "not_like": {
            "external": {
                "source_id": "example",
                "source": "example",
            },
            "mother_tongue": "example",
            "modern_language_in_school_choice": "example",
            "modern_language_in_language_choice": "example",
            "archive_year": "example",
        },
        "null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "not_null": {
            "meta": {
                "created_by": True,
                "updated_at": True,
                "updated_by": True,
            },
            "external": {
                "source_id": True,
                "source": True,
            },
            "school_year": True,
            "childcare_max_hours": True,
            "mother_tongue": True,
            "modern_language_alternative": True,
            "modern_language_in_school_choice": True,
            "modern_language_in_language_choice": True,
            "end_date": True,
            "archive_year": True,
            "archived_at": True,
            "attendance_minutes_ht": True,
            "attendance_minutes_vt": True,
            "absence_unreported_minutes_ht": True,
            "absence_unreported_minutes_vt": True,
            "absence_reported_minutes_ht": True,
            "absence_reported_minutes_vt": True,
            "absence_partial_unreported_minutes_ht": True,
            "absence_partial_unreported_minutes_vt": True,
            "absence_partial_reported_minutes_ht": True,
            "absence_partial_reported_minutes_vt": True,
        },
        "or_condition": True,
    }, limit=1, offset=0)

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Required                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `filter_`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | [models.StudentPlacementSearchFilter](../../models/studentplacementsearchfilter.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Filter criteria to search for specific records                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | {<br/>"equals": {<br/>"id": "123e4567-e89b-12d3-a456-426614174000",<br/>"meta": {<br/>"createdAt": "2024-01-15T10:30:00Z",<br/>"createdBy": "123e4567-e89b-12d3-a456-426614174000",<br/>"updatedAt": "2024-01-15T10:30:00Z",<br/>"updatedBy": "123e4567-e89b-12d3-a456-426614174000"<br/>},<br/>"external": {<br/>"sourceID": "example",<br/>"source": "example"<br/>},<br/>"studentID": "123e4567-e89b-12d3-a456-426614174000",<br/>"schoolID": "123e4567-e89b-12d3-a456-426614174000",<br/>"hasChildcare": true,<br/>"childcareMaxHours": 42,<br/>"motherTongue": "example",<br/>"swedishAsSecondLanguage": true,<br/>"motherTongueEntitled": true,<br/>"motherTongueParticipates": true,<br/>"modernLanguageInSchoolChoice": "example",<br/>"modernLanguageInLanguageChoice": "example",<br/>"startDate": "2024-01-15",<br/>"endDate": "2024-01-15",<br/>"archiveYear": "example",<br/>"archivedAt": "2024-01-15T10:30:00Z",<br/>"attendanceMinutesHT": 42,<br/>"attendanceMinutesVT": 42,<br/>"absenceUnreportedMinutesHT": 42,<br/>"absenceUnreportedMinutesVT": 42,<br/>"absenceReportedMinutesHT": 42,<br/>"absenceReportedMinutesVT": 42,<br/>"absencePartialUnreportedMinutesHT": 42,<br/>"absencePartialUnreportedMinutesVT": 42,<br/>"absencePartialReportedMinutesHT": 42,<br/>"absencePartialReportedMinutesVT": 42<br/>},<br/>"notEquals": {<br/>"id": "123e4567-e89b-12d3-a456-426614174000",<br/>"meta": {<br/>"createdAt": "2024-01-15T10:30:00Z",<br/>"createdBy": "123e4567-e89b-12d3-a456-426614174000",<br/>"updatedAt": "2024-01-15T10:30:00Z",<br/>"updatedBy": "123e4567-e89b-12d3-a456-426614174000"<br/>},<br/>"external": {<br/>"sourceID": "example",<br/>"source": "example"<br/>},<br/>"studentID": "123e4567-e89b-12d3-a456-426614174000",<br/>"schoolID": "123e4567-e89b-12d3-a456-426614174000",<br/>"hasChildcare": true,<br/>"childcareMaxHours": 42,<br/>"motherTongue": "example",<br/>"swedishAsSecondLanguage": true,<br/>"motherTongueEntitled": true,<br/>"motherTongueParticipates": true,<br/>"modernLanguageInSchoolChoice": "example",<br/>"modernLanguageInLanguageChoice": "example",<br/>"startDate": "2024-01-15",<br/>"endDate": "2024-01-15",<br/>"archiveYear": "example",<br/>"archivedAt": "2024-01-15T10:30:00Z",<br/>"attendanceMinutesHT": 42,<br/>"attendanceMinutesVT": 42,<br/>"absenceUnreportedMinutesHT": 42,<br/>"absenceUnreportedMinutesVT": 42,<br/>"absenceReportedMinutesHT": 42,<br/>"absenceReportedMinutesVT": 42,<br/>"absencePartialUnreportedMinutesHT": 42,<br/>"absencePartialUnreportedMinutesVT": 42,<br/>"absencePartialReportedMinutesHT": 42,<br/>"absencePartialReportedMinutesVT": 42<br/>},<br/>"greaterThan": {<br/>"meta": {<br/>"createdAt": "2024-01-15T10:30:00Z",<br/>"updatedAt": "2024-01-15T10:30:00Z"<br/>},<br/>"childcareMaxHours": 42,<br/>"startDate": "2024-01-15",<br/>"endDate": "2024-01-15",<br/>"archivedAt": "2024-01-15T10:30:00Z",<br/>"attendanceMinutesHT": 42,<br/>"attendanceMinutesVT": 42,<br/>"absenceUnreportedMinutesHT": 42,<br/>"absenceUnreportedMinutesVT": 42,<br/>"absenceReportedMinutesHT": 42,<br/>"absenceReportedMinutesVT": 42,<br/>"absencePartialUnreportedMinutesHT": 42,<br/>"absencePartialUnreportedMinutesVT": 42,<br/>"absencePartialReportedMinutesHT": 42,<br/>"absencePartialReportedMinutesVT": 42<br/>},<br/>"smallerThan": {<br/>"meta": {<br/>"createdAt": "2024-01-15T10:30:00Z",<br/>"updatedAt": "2024-01-15T10:30:00Z"<br/>},<br/>"childcareMaxHours": 42,<br/>"startDate": "2024-01-15",<br/>"endDate": "2024-01-15",<br/>"archivedAt": "2024-01-15T10:30:00Z",<br/>"attendanceMinutesHT": 42,<br/>"attendanceMinutesVT": 42,<br/>"absenceUnreportedMinutesHT": 42,<br/>"absenceUnreportedMinutesVT": 42,<br/>"absenceReportedMinutesHT": 42,<br/>"absenceReportedMinutesVT": 42,<br/>"absencePartialUnreportedMinutesHT": 42,<br/>"absencePartialUnreportedMinutesVT": 42,<br/>"absencePartialReportedMinutesHT": 42,<br/>"absencePartialReportedMinutesVT": 42<br/>},<br/>"greaterOrEqual": {<br/>"meta": {<br/>"createdAt": "2024-01-15T10:30:00Z",<br/>"updatedAt": "2024-01-15T10:30:00Z"<br/>},<br/>"childcareMaxHours": 42,<br/>"startDate": "2024-01-15",<br/>"endDate": "2024-01-15",<br/>"archivedAt": "2024-01-15T10:30:00Z",<br/>"attendanceMinutesHT": 42,<br/>"attendanceMinutesVT": 42,<br/>"absenceUnreportedMinutesHT": 42,<br/>"absenceUnreportedMinutesVT": 42,<br/>"absenceReportedMinutesHT": 42,<br/>"absenceReportedMinutesVT": 42,<br/>"absencePartialUnreportedMinutesHT": 42,<br/>"absencePartialUnreportedMinutesVT": 42,<br/>"absencePartialReportedMinutesHT": 42,<br/>"absencePartialReportedMinutesVT": 42<br/>},<br/>"smallerOrEqual": {<br/>"meta": {<br/>"createdAt": "2024-01-15T10:30:00Z",<br/>"updatedAt": "2024-01-15T10:30:00Z"<br/>},<br/>"childcareMaxHours": 42,<br/>"startDate": "2024-01-15",<br/>"endDate": "2024-01-15",<br/>"archivedAt": "2024-01-15T10:30:00Z",<br/>"attendanceMinutesHT": 42,<br/>"attendanceMinutesVT": 42,<br/>"absenceUnreportedMinutesHT": 42,<br/>"absenceUnreportedMinutesVT": 42,<br/>"absenceReportedMinutesHT": 42,<br/>"absenceReportedMinutesVT": 42,<br/>"absencePartialUnreportedMinutesHT": 42,<br/>"absencePartialUnreportedMinutesVT": 42,<br/>"absencePartialReportedMinutesHT": 42,<br/>"absencePartialReportedMinutesVT": 42<br/>},<br/>"contains": {<br/>"id": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"meta": {<br/>"createdBy": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"updatedBy": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>]<br/>},<br/>"external": {<br/>"sourceID": [<br/>"example"<br/>],<br/>"source": [<br/>"example"<br/>]<br/>},<br/>"studentID": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"schoolID": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"hasChildcare": [<br/>true<br/>],<br/>"childcareMaxHours": [<br/>42<br/>],<br/>"motherTongue": [<br/>"example"<br/>],<br/>"swedishAsSecondLanguage": [<br/>true<br/>],<br/>"motherTongueEntitled": [<br/>true<br/>],<br/>"motherTongueParticipates": [<br/>true<br/>],<br/>"modernLanguageInSchoolChoice": [<br/>"example"<br/>],<br/>"modernLanguageInLanguageChoice": [<br/>"example"<br/>],<br/>"startDate": [<br/>"2024-01-15"<br/>],<br/>"endDate": [<br/>"2024-01-15"<br/>],<br/>"archiveYear": [<br/>"example"<br/>],<br/>"attendanceMinutesHT": [<br/>42<br/>],<br/>"attendanceMinutesVT": [<br/>42<br/>],<br/>"absenceUnreportedMinutesHT": [<br/>42<br/>],<br/>"absenceUnreportedMinutesVT": [<br/>42<br/>],<br/>"absenceReportedMinutesHT": [<br/>42<br/>],<br/>"absenceReportedMinutesVT": [<br/>42<br/>],<br/>"absencePartialUnreportedMinutesHT": [<br/>42<br/>],<br/>"absencePartialUnreportedMinutesVT": [<br/>42<br/>],<br/>"absencePartialReportedMinutesHT": [<br/>42<br/>],<br/>"absencePartialReportedMinutesVT": [<br/>42<br/>]<br/>},<br/>"notContains": {<br/>"id": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"meta": {<br/>"createdBy": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"updatedBy": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>]<br/>},<br/>"external": {<br/>"sourceID": [<br/>"example"<br/>],<br/>"source": [<br/>"example"<br/>]<br/>},<br/>"studentID": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"schoolID": [<br/>"123e4567-e89b-12d3-a456-426614174000"<br/>],<br/>"hasChildcare": [<br/>true<br/>],<br/>"childcareMaxHours": [<br/>42<br/>],<br/>"motherTongue": [<br/>"example"<br/>],<br/>"swedishAsSecondLanguage": [<br/>true<br/>],<br/>"motherTongueEntitled": [<br/>true<br/>],<br/>"motherTongueParticipates": [<br/>true<br/>],<br/>"modernLanguageInSchoolChoice": [<br/>"example"<br/>],<br/>"modernLanguageInLanguageChoice": [<br/>"example"<br/>],<br/>"startDate": [<br/>"2024-01-15"<br/>],<br/>"endDate": [<br/>"2024-01-15"<br/>],<br/>"archiveYear": [<br/>"example"<br/>],<br/>"attendanceMinutesHT": [<br/>42<br/>],<br/>"attendanceMinutesVT": [<br/>42<br/>],<br/>"absenceUnreportedMinutesHT": [<br/>42<br/>],<br/>"absenceUnreportedMinutesVT": [<br/>42<br/>],<br/>"absenceReportedMinutesHT": [<br/>42<br/>],<br/>"absenceReportedMinutesVT": [<br/>42<br/>],<br/>"absencePartialUnreportedMinutesHT": [<br/>42<br/>],<br/>"absencePartialUnreportedMinutesVT": [<br/>42<br/>],<br/>"absencePartialReportedMinutesHT": [<br/>42<br/>],<br/>"absencePartialReportedMinutesVT": [<br/>42<br/>]<br/>},<br/>"like": {<br/>"external": {<br/>"sourceID": "example",<br/>"source": "example"<br/>},<br/>"motherTongue": "example",<br/>"modernLanguageInSchoolChoice": "example",<br/>"modernLanguageInLanguageChoice": "example",<br/>"archiveYear": "example"<br/>},<br/>"notLike": {<br/>"external": {<br/>"sourceID": "example",<br/>"source": "example"<br/>},<br/>"motherTongue": "example",<br/>"modernLanguageInSchoolChoice": "example",<br/>"modernLanguageInLanguageChoice": "example",<br/>"archiveYear": "example"<br/>},<br/>"null": {<br/>"meta": {<br/>"createdBy": true,<br/>"updatedAt": true,<br/>"updatedBy": true<br/>},<br/>"external": {<br/>"sourceID": true,<br/>"source": true<br/>},<br/>"schoolYear": true,<br/>"childcareMaxHours": true,<br/>"motherTongue": true,<br/>"modernLanguageAlternative": true,<br/>"modernLanguageInSchoolChoice": true,<br/>"modernLanguageInLanguageChoice": true,<br/>"endDate": true,<br/>"archiveYear": true,<br/>"archivedAt": true,<br/>"attendanceMinutesHT": true,<br/>"attendanceMinutesVT": true,<br/>"absenceUnreportedMinutesHT": true,<br/>"absenceUnreportedMinutesVT": true,<br/>"absenceReportedMinutesHT": true,<br/>"absenceReportedMinutesVT": true,<br/>"absencePartialUnreportedMinutesHT": true,<br/>"absencePartialUnreportedMinutesVT": true,<br/>"absencePartialReportedMinutesHT": true,<br/>"absencePartialReportedMinutesVT": true<br/>},<br/>"notNull": {<br/>"meta": {<br/>"createdBy": true,<br/>"updatedAt": true,<br/>"updatedBy": true<br/>},<br/>"external": {<br/>"sourceID": true,<br/>"source": true<br/>},<br/>"schoolYear": true,<br/>"childcareMaxHours": true,<br/>"motherTongue": true,<br/>"modernLanguageAlternative": true,<br/>"modernLanguageInSchoolChoice": true,<br/>"modernLanguageInLanguageChoice": true,<br/>"endDate": true,<br/>"archiveYear": true,<br/>"archivedAt": true,<br/>"attendanceMinutesHT": true,<br/>"attendanceMinutesVT": true,<br/>"absenceUnreportedMinutesHT": true,<br/>"absenceUnreportedMinutesVT": true,<br/>"absenceReportedMinutesHT": true,<br/>"absenceReportedMinutesVT": true,<br/>"absencePartialUnreportedMinutesHT": true,<br/>"absencePartialUnreportedMinutesVT": true,<br/>"absencePartialReportedMinutesHT": true,<br/>"absencePartialReportedMinutesVT": true<br/>},<br/>"orCondition": true<br/>} |
| `limit`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *Optional[int]*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | The maximum number of StudentPlacements to return (default: 50) when searching StudentPlacements                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `offset`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | *Optional[int]*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | The number of StudentPlacements to skip before starting to return results (default: 0) when searching StudentPlacements                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `retries`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

### Response

**[models.StudentPlacementSearchResponseResponse](../../models/studentplacementsearchresponseresponse.md)**

### Errors

| Error Type                                        | Status Code                                       | Content Type                                      |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| errors.Error400ResponseBody                       | 400                                               | application/json                                  |
| errors.Error401ResponseBody                       | 401                                               | application/json                                  |
| errors.Error403ResponseBody                       | 403                                               | application/json                                  |
| errors.Error404ResponseBody                       | 404                                               | application/json                                  |
| errors.Error409ResponseBody                       | 409                                               | application/json                                  |
| errors.StudentPlacementSearch422ResponseBodyError | 422                                               | application/json                                  |
| errors.Error429ResponseBody                       | 429                                               | application/json                                  |
| errors.Error500ResponseBody                       | 500                                               | application/json                                  |
| errors.MeitnerDefaultError                        | 4XX, 5XX                                          | \*/\*                                             |

## get

Retrieves the `StudentPlacement` with the given ID.

### Example Usage

<!-- UsageSnippet language="python" operationID="StudentPlacementGet" method="get" path="/student-placement/{id}" example="responseExample" -->
```python
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.get(id="123e4567-e89b-12d3-a456-426614174000")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The unique identifier of the StudentPlacement to retrieve           | 123e4567-e89b-12d3-a456-426614174000                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.StudentPlacementGetResponse](../../models/studentplacementgetresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.Error400ResponseBody | 400                         | application/json            |
| errors.Error401ResponseBody | 401                         | application/json            |
| errors.Error403ResponseBody | 403                         | application/json            |
| errors.Error404ResponseBody | 404                         | application/json            |
| errors.Error409ResponseBody | 409                         | application/json            |
| errors.Error429ResponseBody | 429                         | application/json            |
| errors.Error500ResponseBody | 500                         | application/json            |
| errors.MeitnerDefaultError  | 4XX, 5XX                    | \*/\*                       |

## delete

Delete a StudentPlacement

### Example Usage

<!-- UsageSnippet language="python" operationID="StudentPlacementDelete" method="delete" path="/student-placement/{id}" -->
```python
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.delete(id="123e4567-e89b-12d3-a456-426614174000")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The unique identifier of the StudentPlacement to delete             | 123e4567-e89b-12d3-a456-426614174000                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.StudentPlacementDeleteResponse](../../models/studentplacementdeleteresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.Error400ResponseBody | 400                         | application/json            |
| errors.Error401ResponseBody | 401                         | application/json            |
| errors.Error403ResponseBody | 403                         | application/json            |
| errors.Error404ResponseBody | 404                         | application/json            |
| errors.Error409ResponseBody | 409                         | application/json            |
| errors.Error429ResponseBody | 429                         | application/json            |
| errors.Error500ResponseBody | 500                         | application/json            |
| errors.MeitnerDefaultError  | 4XX, 5XX                    | \*/\*                       |

## update

Update a StudentPlacement

### Example Usage: errorExample

<!-- UsageSnippet language="python" operationID="StudentPlacementUpdate" method="patch" path="/student-placement/{id}" example="errorExample" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.update(id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="SWE", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="deu", modern_language_in_language_choice="fra", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```
### Example Usage: requestExample

<!-- UsageSnippet language="python" operationID="StudentPlacementUpdate" method="patch" path="/student-placement/{id}" example="requestExample" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.update(id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="ARA", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="DEU", modern_language_in_language_choice="FRA", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```
### Example Usage: responseExample

<!-- UsageSnippet language="python" operationID="StudentPlacementUpdate" method="patch" path="/student-placement/{id}" example="responseExample" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.update(id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="SWE", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="deu", modern_language_in_language_choice="fra", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```
### Example Usage: validationError

<!-- UsageSnippet language="python" operationID="StudentPlacementUpdate" method="patch" path="/student-placement/{id}" example="validationError" -->
```python
from datetime import date
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.update(id="123e4567-e89b-12d3-a456-426614174000", school_type="GR", start_date=date.fromisoformat("2024-08-01"), external={
        "source_id": "12345678",
    }, school_year="1", has_childcare=True, childcare_max_hours=15, mother_tongue="SWE", modern_language_alternative="EN", swedish_as_second_language=False, mother_tongue_entitled=False, mother_tongue_participates=False, modern_language_in_school_choice="deu", modern_language_in_language_choice="fra", end_date=date.fromisoformat("2025-08-01"))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                 | Type                                                                                                                                                                                      | Required                                                                                                                                                                                  | Description                                                                                                                                                                               | Example                                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                      | *str*                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                        | The unique identifier of the StudentPlacement to update                                                                                                                                   | 123e4567-e89b-12d3-a456-426614174000                                                                                                                                                      |
| `school_type`                                                                                                                                                                             | [models.StudentPlacementUpdateSchoolType](../../models/studentplacementupdateschooltype.md)                                                                                               | :heavy_check_mark:                                                                                                                                                                        | The school type for the student, if not provided on Create, the school type will be fetched from the school.                                                                              | GR                                                                                                                                                                                        |
| `start_date`                                                                                                                                                                              | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                                                                                              | :heavy_check_mark:                                                                                                                                                                        | The start date of the placement                                                                                                                                                           | 2024-08-01                                                                                                                                                                                |
| `external`                                                                                                                                                                                | [Optional[models.StudentPlacementUpdateExternal]](../../models/studentplacementupdateexternal.md)                                                                                         | :heavy_minus_sign:                                                                                                                                                                        | ExternalRequest is the External-object used on Update and Create operations, since it should only be allowed to set SourceID for the student placement, the Source-field is not included. | {<br/>"sourceID": "12345678"<br/>}                                                                                                                                                        |
| `school_year`                                                                                                                                                                             | [OptionalNullable[models.StudentPlacementUpdateSchoolYear]](../../models/studentplacementupdateschoolyear.md)                                                                             | :heavy_minus_sign:                                                                                                                                                                        | The school year the student is placed in                                                                                                                                                  | **Example 1:** 1<br/>**Example 2:** null                                                                                                                                                  |
| `has_childcare`                                                                                                                                                                           | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student has childcare                                                                                                                                                         | true                                                                                                                                                                                      |
| `childcare_max_hours`                                                                                                                                                                     | *OptionalNullable[int]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The maximum number of childcare hours per week for the student at this school                                                                                                             | **Example 1:** 15<br/>**Example 2:** null                                                                                                                                                 |
| `mother_tongue`                                                                                                                                                                           | *OptionalNullable[str]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The mother tongue of the student. Language codes follow the ISO 639-3 standard (three-letter codes).                                                                                      | **Example 1:** ARA<br/>**Example 2:** null                                                                                                                                                |
| `modern_language_alternative`                                                                                                                                                             | [OptionalNullable[models.StudentPlacementUpdateModernLanguageAlternative]](../../models/studentplacementupdatemodernlanguagealternative.md)                                               | :heavy_minus_sign:                                                                                                                                                                        | The modern language alternative for the student                                                                                                                                           | **Example 1:** EN<br/>**Example 2:** null                                                                                                                                                 |
| `swedish_as_second_language`                                                                                                                                                              | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student has Swedish as their second language                                                                                                                                  | false                                                                                                                                                                                     |
| `mother_tongue_entitled`                                                                                                                                                                  | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student is entitled to mother tongue education. Setting this to false also sets MotherTongueParticipates to false.                                                            | false                                                                                                                                                                                     |
| `mother_tongue_participates`                                                                                                                                                              | *Optional[bool]*                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Whether the student participates in mother tongue education. Setting this to true also sets MotherTongueEntitled to true.                                                                 | false                                                                                                                                                                                     |
| `modern_language_in_school_choice`                                                                                                                                                        | *OptionalNullable[str]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The language code for the student's modern language in school choice (Skolans val, M1, C-språk). Language codes follow the ISO 639-3 standard (three-letter codes).                       | **Example 1:** DEU<br/>**Example 2:** null                                                                                                                                                |
| `modern_language_in_language_choice`                                                                                                                                                      | *OptionalNullable[str]*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                        | The language code for the student's modern language in language choice (Språkval, M2, B-språk). Language codes follow the ISO 639-3 standard (three-letter codes).                        | **Example 1:** FRA<br/>**Example 2:** null                                                                                                                                                |
| `end_date`                                                                                                                                                                                | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                                                                                              | :heavy_minus_sign:                                                                                                                                                                        | The end date of the placement                                                                                                                                                             | **Example 1:** 2025-08-01<br/>**Example 2:** null                                                                                                                                         |
| `retries`                                                                                                                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                        | Configuration to override the default retry behavior of the client.                                                                                                                       |                                                                                                                                                                                           |

### Response

**[models.StudentPlacementUpdateResponse](../../models/studentplacementupdateresponse.md)**

### Errors

| Error Type                                        | Status Code                                       | Content Type                                      |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| errors.Error400ResponseBody                       | 400                                               | application/json                                  |
| errors.Error401ResponseBody                       | 401                                               | application/json                                  |
| errors.Error403ResponseBody                       | 403                                               | application/json                                  |
| errors.Error404ResponseBody                       | 404                                               | application/json                                  |
| errors.Error409ResponseBody                       | 409                                               | application/json                                  |
| errors.StudentPlacementUpdate422ResponseBodyError | 422                                               | application/json                                  |
| errors.Error429ResponseBody                       | 429                                               | application/json                                  |
| errors.Error500ResponseBody                       | 500                                               | application/json                                  |
| errors.MeitnerDefaultError                        | 4XX, 5XX                                          | \*/\*                                             |

## archive

Archive a student placement.

**Recommended usage:**
We recommend only archiving student placements that have a passed end date. When building syncs from external systems and a studentPlacement is removed, we recommend the following workflow:

1. Set the `endDate` to the date when the studentPlacement was removed from the external system
2. Wait approximately 5 days before archiving the student placement

This grace period allows time to correct any mistakes made by administrators in the external system before the placement is permanently archived.


### Example Usage

<!-- UsageSnippet language="python" operationID="StudentPlacementArchive" method="patch" path="/student-placement/{id}/archive" example="responseExample" -->
```python
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.archive(id="123e4567-e89b-12d3-a456-426614174000")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the student placement to archive                          | 123e4567-e89b-12d3-a456-426614174000                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.StudentPlacementArchiveResponse](../../models/studentplacementarchiveresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.Error400ResponseBody | 400                         | application/json            |
| errors.Error401ResponseBody | 401                         | application/json            |
| errors.Error403ResponseBody | 403                         | application/json            |
| errors.Error404ResponseBody | 404                         | application/json            |
| errors.Error409ResponseBody | 409                         | application/json            |
| errors.Error429ResponseBody | 429                         | application/json            |
| errors.Error500ResponseBody | 500                         | application/json            |
| errors.MeitnerDefaultError  | 4XX, 5XX                    | \*/\*                       |

## restore

Restore an archived student placement

### Example Usage

<!-- UsageSnippet language="python" operationID="StudentPlacementRestore" method="patch" path="/student-placement/{id}/restore" example="responseExample" -->
```python
from meitner import Meitner, models
import os


with Meitner(
    security=models.Security(
        option1=models.SecurityOption1(
            client_credentials=os.getenv("MEITNER_CLIENT_CREDENTIALS", ""),
            client_secret=os.getenv("MEITNER_CLIENT_SECRET", ""),
        ),
    ),
) as m_client:

    res = m_client.student_placements.restore(id="123e4567-e89b-12d3-a456-426614174000")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the student placement to restore                          | 123e4567-e89b-12d3-a456-426614174000                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.StudentPlacementRestoreResponse](../../models/studentplacementrestoreresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.Error400ResponseBody | 400                         | application/json            |
| errors.Error401ResponseBody | 401                         | application/json            |
| errors.Error403ResponseBody | 403                         | application/json            |
| errors.Error404ResponseBody | 404                         | application/json            |
| errors.Error409ResponseBody | 409                         | application/json            |
| errors.Error429ResponseBody | 429                         | application/json            |
| errors.Error500ResponseBody | 500                         | application/json            |
| errors.MeitnerDefaultError  | 4XX, 5XX                    | \*/\*                       |