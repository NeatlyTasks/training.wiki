## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Note](#1-create-note)
  - [2. Update Note](#2-update-note)
  - [3. Delete Note](#3-delete-note)
  - [4. Search Notes](#4-search-notes)
  - [5. Add Contributor to Note](#5-add-contributor-to-note)
  - [6. Remove Contributor from Note](#6-remove-contributor-from-note)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Notes endpoint enables users to manage notes within their household in the Neatly system. Notes support collaboration through features like contributors and tags, helping users organize information, track details, and share knowledge efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Note

Description: This endpoint allows users to create a new note associated with their household. The note can include details such as title, visibility, and optional elements like contributors and tags.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:

```http
POST /notes
```

Request body example:

```jsonc
{
  "title":        "Meeting Notes",              // Required, string with a minimum length of 1
  "visibility":   "PUBLIC",                     // Optional, defaults to PUBLIC; possible values include PUBLIC, PRIVATE (check system enums)
  "description":  "Notes from the weekly meeting", // Optional, string
  "content":      "Detailed content here",      // Optional, string
  "project_id":   123,                          // Optional, positive integer representing a project ID
  "contributors": [1, 2, 3],                    // Optional, list of positive integers representing member IDs
  "tags":         [101, 102]                    // Optional, list of positive integers representing tag IDs
}
```

HTTP Responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Note successfully created. |
| 400  | Bad Request   | Invalid input data, such as non-existent contributor or tag IDs. |

### 2. Update Note

Description: This endpoint enables users to update an existing note's details, such as title or contributors. Only the note's author can make changes, and updates are partial, meaning only provided fields are modified.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:

```http
PUT /notes/{note_id}
```

Request body example:

```jsonc
{
  "title":        "Updated Meeting Notes",      // Optional, string with a minimum length of 1
  "visibility":   "PRIVATE",                    // Optional, possible values include PUBLIC, PRIVATE (check system enums)
  "description":  "Revised description",        // Optional, string
  "content":      "Updated detailed content",   // Optional, string
  "project_id":   456,                          // Optional, positive integer representing a project ID
  "contributors": [2, 3],                       // Optional, list of positive integers representing member IDs
  "tags":         [102, 103]                    // Optional, list of positive integers representing tag IDs
}
```

HTTP Responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Note successfully updated. |
| 400  | Bad Request   | Invalid input data, such as non-existent contributor or tag IDs. |
| 403  | Forbidden     | User is not authorized to update the note. |
| 404  | Not Found     | The specified note does not exist. |

### 3. Delete Note

Description: This endpoint allows users to delete an existing note from their household. Only the note's author has permission to perform this action.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:

```http
DELETE /notes/{note_id}
```

Request body: No request body is needed for this endpoint, as all necessary information is provided in the path.

HTTP Responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Note successfully deleted. |
| 403  | Forbidden     | User is not authorized to delete the note. |
| 404  | Not Found     | The specified note does not exist. |

### 4. Search Notes

Description: This endpoint facilitates searching for notes within the user's household based on various filters. If no filters are provided, it returns all notes in the household. A specific note ID can be used to retrieve a single note.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:

```http
POST /notes/search/
```

Request body example:

```jsonc
{
  "id":          123,                           // Optional, positive integer representing a specific note ID
  "title":       "Meeting",                     // Optional, string with a minimum length of 1
  "visibility":  "PUBLIC",                      // Optional, possible values include PUBLIC, PRIVATE (check system enums)
  "project_id":  456,                           // Optional, positive integer representing a project ID
  "author_id":   789,                           // Optional, positive integer representing a member ID
  "active":      true                           // Optional, boolean indicating if the note is active
}
```

HTTP Responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | List of notes matching the search criteria returned. |
| 404  | Not Found     | The specified note ID does not exist. |

### 5. Add Contributor to Note

Description: This endpoint allows users to add a contributor to an existing note. The note's author or the contributor themselves can perform this action, and the member must exist in the household.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:

```http
POST /notes/{note_id}/contributors/
```

Request body example:

```jsonc
{
  "member_id":  2                               // Required, positive integer representing the member ID to add
}
```

HTTP Responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Contributor successfully added to the note. |
| 400  | Bad Request   | The member is already a contributor or invalid input. |
| 403  | Forbidden     | User is not authorized to add contributors. |
| 404  | Not Found     | The note or member does not exist. |

### 6. Remove Contributor from Note

Description: This endpoint enables users to remove a contributor from an existing note. The note's author or the contributor themselves can perform this action, and the member must be a current contributor.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:

```http
DELETE /notes/{note_id}/contributors/{member_id}
```

Request body: No request body is needed for this endpoint, as all necessary information is provided in the path.

HTTP Responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Contributor successfully removed from the note. |
| 400  | Bad Request   | The member is not a contributor. |
| 403  | Forbidden     | User is not authorized to remove contributors. |
| 404  | Not Found     | The note or member does not exist. |

## Error Handling

When using the Notes endpoints, common errors may occur due to invalid input or permission issues. Here are some frequent HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This error typically arises from invalid data, such as non-existent IDs for contributors, tags, or members. To troubleshoot, verify that all IDs provided in the request body or path are correct and exist in the system. Check the request body for required fields and constraints.

- **403 Forbidden**: Indicates that the user lacks permission to perform the action, such as editing or deleting a note not owned by them. Ensure the user is the note's author or has the appropriate rights. Review authentication status and household selection.

- **404 Not Found**: Occurs when the specified resource, like a note or member, does not exist. Confirm that the IDs used in the endpoint paths or request bodies are accurate and that the resources are part of the user's household.

- **401 Unauthorized**: May happen if the user is not authenticated. Refer to the Security Guide for steps to ensure proper login and household selection before making requests.

Always inspect the error response details for specific messages that can guide troubleshooting.

## Tips and Tricks

To make the most of the Notes endpoints, consider the following best practices:

- Use the search endpoint with an empty request body to retrieve all notes in the household, which is useful for initial data retrieval or audits.
- When creating or updating notes, specify visibility to control access within the household, ensuring sensitive information is appropriately shared.
- Validate member and tag IDs before sending requests to avoid common 400 errors; this can be done by first using the search endpoint or other system queries if available.
- For collaborative workflows, add contributors during note creation or use the dedicated add contributor endpoint to manage access dynamically.
- Handle partial updates efficiently with the update endpoint by only including fields that need to change, reducing unnecessary data transfer.