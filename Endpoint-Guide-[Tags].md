## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
Based on the analysis of the last 3 commits affecting the Tags API, only one commit included minor changes. No changes were made to the schema files in the last 5 commits.

- **July 11, 2025**:
  - Minor update to internal documentation; no changes to API endpoints, schemas, or behaviors.

## Overview
The Tags endpoint in the Neatly backend API allows users to manage tags for organizing and categorizing various entities, such as reminders, tasks, lists, and events. Tags help improve item discoverability, enable efficient filtering, and support better data management within a household.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. All endpoints operate on entities within a household context.

### 1. Add a tag to an entity (generic)
- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID. Supported entity types include reminders, tasks, lists, and events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
- **Request body example** (JSON required for tag creation):
  ```jsonc
  {
    "name": "work" // Required; string with a minimum length of 1
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or tag already associated |
  | 404  | Not Found     | Entity not found or inaccessible |

### 2. Remove a tag from an entity (generic)
- **Description**: Removes a specified tag from an entity and deletes the tag if it has no other associations. Supported entity types include reminders, tasks, lists, and events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request body**: No JSON body is needed, as the tag ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed |
  | 404  | Not Found     | Tag or entity not found or not associated |

### 3. Add a tag to a list item (specific)
- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring it belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
- **Request body example** (JSON required for tag creation):
  ```jsonc
  {
    "name": "urgent" // Required; string with a minimum length of 1
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or tag already associated |
  | 404  | Not Found     | List item not found or inaccessible |

### 4. Remove a tag from a list item (specific)
- **Description**: Removes a specified tag from a list item and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request body**: No JSON body is needed, as the tag ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed |
  | 404  | Not Found     | Tag or list item not found or not associated |

## Error Handling
Common errors when using the Tags endpoints can be handled as follows:
- **400 Bad Request**: This occurs if the tag name is invalid (e.g., empty) or if the tag is already associated with the entity. Ensure the tag name meets the minimum length requirement and check for existing associations before submitting the request.
- **404 Not Found**: This error indicates that the specified entity, tag, or list item does not exist or is not accessible within the user's household. Verify the entity ID, type, and household context are correct.
- **401 Unauthorized**: May occur if the user is not logged in or lacks proper authentication. Refer to the Security Guide for troubleshooting authentication issues.
- **General Advice**: Always validate inputs on the client side to reduce error rates. If errors persist, confirm that the household is selected and the user has the necessary permissions.

## Tips and Tricks
- Use the generic endpoints for entities like reminders and tasks to handle multiple types with a single implementation, reducing redundancy in your application.
- For list items, prefer the specific endpoints to ensure accurate association and avoid potential errors from mismatched list IDs.
- Handle potential 400 or 404 responses gracefully in your code, such as by providing user-friendly messages or retry logic.
- When designing tag-based features, consider caching tag lists to improve performance for frequent queries.
- Test tag additions and removals in a non-production environment to understand household-specific constraints.