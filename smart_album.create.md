Creates a Smart Album by assigning a dynamic set of filters to an existing album (category).  
Images matching the filters will be automatically associated with the album.

## Authentication

This method requires authentication with an administrator user.

This method requires an HTTP POST request.

## Parameters

| Key | Example | Required | Description |
|--|--|--|--|
| category_id | 11344 | True | The ID of the existing album (category) where filters will be applied to create the Smart Album. |
| filter_type | and | True | Only two choices:<br />`and`: Photos must match **all** filters<br />`or`: Photos must match **at least one** filter |
| filters | [{"type":"hit", "cond": "less", "value": 1}, {"type":"date", "cond": "before_post", "value": "2024-12-11"}] | True | A JSON-encoded array of filter objects. Each filter must contain `type`, `cond`, and `value`. Used to define which photos should be included in the Smart Album. |

List of filters parameters
| type          | cond                                                                                      | value                                                                                       |
|---------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| tags          | `all`, `one`, `none`, `only`                                                               | Each value can be either a tag name (creates a new tag) or an existing tag ID wrapped with `~~` (e.g. `"New tag,Another One,~~87~~"`). <br /> This example creates two tags and references one existing tag.                                            |
| date          | `the_post`, `before_post`, `after_post`, `the_taken`, `before_taken`, `after_taken`       | Date string in `YYYY-MM-DD` format                                                         |
| name          | `contain`, `begin`, `end`, `not_contain`, `not_begin`, `not_end`, `regex`                 | A string or regular expression to match photo names                                        |
| album         | `all`, `one`, `none`, `only`                                                               | Comma-separated album IDs (optionally with `true/false` as first value for recursive flag) |
| dimensions    | `width`, `height`, `ratio`                                                                 | JSON object like `{"min": 500, "max": 2000}`|
| author        | `is`, `in`, `not_is`, `not_in`, `regex`                                                    | Single name, comma-separated list, or regex (e.g. `"john,doe"`, `"^admin.*"`)              |
| hit           | `less`, `more`                                                                             | Integer (e.g. `100`)                                                                       |
| rating_score  | `less`, `more`                                                                             | Integer (e.g. `4`)                                                                         |
| level         | `level`                                                                                    | Privacy level ID (only one level filter allowed per album)                                |
| limit         | `file ASC`, `file DESC`, `name ASC`, `name DESC`, `date_creation DESC`, `date_creation ASC`, `date_available DESC`, `date_available ASC`, `rating_score DESC`, `rating_score ASC`, `hit DESC`, `hit ASC`, `id ASC`, `id DESC`| Integer value (maximum number of photos to associate) (only one limit filter allowed)      |

