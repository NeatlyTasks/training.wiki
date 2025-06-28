This guide provides detailed instructions for using the **List** and **List Item** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage lists and their items within their household, including creating, updating, deleting, searching, and managing tags. All endpoints require authentication and are restricted to the user's household.

## Base URL
The base URL for all list-related endpoints is `/lists`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New List
- **Endpoint**: `POST /lists/`
- **Description**: Create a new list within the authenticated user's household. The user is set as the list's author.
- **Request Body**:
  ```json
  {
    "title": "string",
    "private": true, // Optional (default: false)
    "tag_ids": [] // Optional (array of tag IDs)
  }
  ```
- **Response**: The created list's details.
  ```json
  {
    "id": 1,
    "title": "string",
    "private": true,
    "author_id": 1,
    "household_id": 1,
    "datetime_created": "2025-06-22T22:07:00Z",
    "datetime_modified": "2025-06-22T22:07:00Z",
    "active": true,
    "tag_ids": [1, 2]
  }
  ```
- **Status Codes**:
  - `201 Created`: List created successfully.
  - `400 Bad Request`: Invalid `tag_ids`.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/lists/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Groceries", "private": true, "tag_ids": [1]}'
  ```

### 2. Update a List
- **Endpoint**: `PUT /lists/{list_id}`
- **Description**: Update an existing list. Only the list's author can modify it. Only provided fields are updated, and `datetime_modified` is set to the current time.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list to update.
- **Request Body**:
  ```json
  {
    "title": "string", // Optional
    "private": true, // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: Updated list details (same format as creation response).
- **Status Codes**:
  - `200 OK`: List updated successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List not found or not in the user's household.
  - `400 Bad Request`: Invalid `tag_ids`.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/lists/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Groceries", "tag_ids": [1, 3]}'
  ```

### 3. Delete a List
- **Endpoint**: `DELETE /lists/{list_id}`
- **Description**: Delete an existing list. Only the list's author can delete it.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list to delete.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: List deleted successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List not found or not in the user's household.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/lists/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Lists
- **Endpoint**: `POST /lists/search/`
- **Description**: Search for lists within the user's household. If an `id` is provided, returns a single list; otherwise, returns all matching lists. If no filters are provided, returns all lists in the household.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "title": "string", // Optional
    "private": true, // Optional
    "author_id": 1, // Optional
    "household_id": 1, // Optional (must match user's household)
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: List of matching lists (same format as creation response).
- **Status Codes**:
  - `200 OK`: Lists retrieved successfully.
  - `404 Not Found`: List not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/lists/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Groceries", "tag_ids": [1]}'
  ```

### 5. Create a List Item
- **Endpoint**: `POST /lists/{list_id}/items/`
- **Description**: Add a new list item to a specified list. Only the list's author can add items.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list.
- **Request Body**:
  ```json
  {
    "name": "string",
    "description": "string", // Optional
    "quantity": 1, // Optional
    "checked": false, // Optional
    "tag_ids": [] // Optional (array of tag IDs)
  }
  ```
- **Response**: The created list item details.
  ```json
  {
    "id": 1,
    "name": "string",
    "list_id": 1,
    "description": "string",
    "quantity": 1,
    "checked": false,
    "date_created": "2025-06-22T22:07:00Z",
    "date_modified": "2025-06-22T22:07:00Z",
    "tag_ids": [1, 2]
  }
  ```
- **Status Codes**:
  - `201 Created`: List item created successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List not found or not in the user's household.
  - `400 Bad Request`: Invalid `tag_ids`.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/lists/1/items/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Milk", "quantity": 2, "tag_ids": [1]}'
  ```

### 6. Update a List Item
- **Endpoint**: `PUT /lists/{list_id}/items/{item_id}`
- **Description**: Update an existing list item. Only the list's author can modify it. Only provided fields are updated, and `date_modified` is set to the current time.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list.
  - `item_id` (path, integer): The ID of the item to update.
- **Request Body**:
  ```json
  {
    "name": "string", // Optional
    "description": "string", // Optional
    "quantity": 1, // Optional
    "checked": true, // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: Updated list item details (same format as creation response).
- **Status Codes**:
  - `200 OK`: List item updated successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List or item not found or not in the user's household.
  - `400 Bad Request`: Invalid `tag_ids`.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/lists/1/items/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Whole Milk", "checked": true, "tag_ids": [1, 3]}'
  ```

### 7. Delete a List Item
- **Endpoint**: `DELETE /lists/{list_id}/items/{item_id}`
- **Description**: Delete an existing list item. Only the list's author can delete it.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list.
  - `item_id` (path, integer): The ID of the item to delete.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: List item deleted successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List or item not found or not in the user's household.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/lists/1/items/1" \
  -H "Authorization: Bearer <token>"
  ```

### 8. Search List Items
- **Endpoint**: `POST /lists/{list_id}/items/search`
- **Description**: Search for items within a specific list. If an `id` is provided, returns a single item; otherwise, returns all matching items. If no filters are provided, returns all items in the list.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list to search.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "name": "string", // Optional
    "description": "string", // Optional
    "quantity": 1, // Optional
    "checked": true, // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: List of matching list items (same format as creation response).
- **Status Codes**:
  - `200 OK`: List items retrieved successfully.
  - `404 Not Found`: List or item not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/lists/1/items/search" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Milk", "tag_ids": [1]}'
  ```

### 9. Add a Tag to a List
- **Endpoint**: `POST /lists/{list_id}/tags/`
- **Description**: Add a tag to an existing list within the user's household. If the tag does not exist, it is created.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list to which the tag will be added.
- **Request Body**:
  ```json
  {
    "name": "string" // The name of the tag
  }
  ```
- **Response**: Details of the associated tag.
  ```json
  {
    "id": 1,
    "name": "string",
    "active": true
  }
  ```
- **Status Codes**:
  - `201 Created`: Tag added successfully.
  - `400 Bad Request`: Tag name is empty or already associated with the list.
  - `404 Not Found`: List not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/lists/1/tags/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Shopping"}'
  ```

### 10. Remove a Tag from a List
- **Endpoint**: `DELETE /lists/{list_id}/tags/{tag_id}`
- **Description**: Remove a tag from a list. If the tag has no other associations, it is deleted from the database.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list from which the tag will be removed.
  - `tag_id` (path, integer): The ID of the tag to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Tag removed successfully.
  - `404 Not Found`: List or tag not found, or tag not associated with the list.
- **Status Codes**:
  - `204 No Content`: Tag removed successfully.
  - `404 Not Found`: List or tag not found, or tag not associated with the list.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/lists/1/tags/1" \
  -H "Authorization: Bearer <token>"
  ```

### 11. Add a Tag to a List Item
- **Endpoint**: `POST /lists/{list_id}/items/{item_id}/tags/`
- **Description**: Add a tag to an existing list item within the specified list and user's household. If the tag does not exist, it is created.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list containing the item.
  - `item_id` (path, integer): The ID of the list item to which the tag will be added.
- **Request Body**:
  ```json
  {
    "name": "string" // The name of the tag
  }
  ```
- **Response**: Details of the associated tag.
  ```json
  {
    "id": 1,
    "name": "string",
    "active": true
  }
  ```
- **Status Codes**:
  - `201 Created`: Tag added successfully.
  - `400 Bad Request`: Tag name is empty or already associated with the list item.
  - `404 Not Found`: List or list item not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/lists/1/items/1/tags/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Dairy"}'
  ```

### 12. Remove a Tag from a List Item
- **Endpoint**: `DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}`
- **Description**: Remove a tag from a list item. If the tag has no other associations, it is deleted from the database.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list containing the item.
  - `item_id` (path, integer): The ID of the list item from which the tag will be removed.
  - `tag_id` (path, integer): The ID of the tag to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Tag removed successfully.
  - `404 Not Found`: List, list item, or tag not found, or tag not associated with the list item.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/lists/1/items/1/tags/1" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (e.g., list or item updated or searched). |
| `201 Created` | Resource created successfully (e.g., new list, list item, or tag association). |
| `204 No Content` | Resource deleted successfully (e.g., list, list item, or tag association). |
| `400 Bad Request` | Invalid request (e.g., invalid `tag_ids` or tag already associated). |
| `403 Forbidden` | User not authorized (e.g., not the list's author). |
| `404 Not Found` | Resource not found (e.g., list, list item, tag, or specific ID). |

## Notes
- All endpoints are restricted to the authenticated user's household for security.
- The `datetime_created`, `datetime_modified`, and `date_created`, `date_modified` fields use UTC in ISO 8601 format (e.g., `2025-06-22T22:07:00Z`).
- Only the list's author can create, update, or delete lists and their items, ensuring controlled access.
- The `private` flag on lists and the `checked` flag on list items allow for flexible visibility and status tracking.
- Tags associated with lists and list items are managed dynamically; adding a tag creates it if it doesn't exist, and removing a tag deletes it if it has no other associations.
- For further details on authentication or other endpoints, refer to the respective API guides (e.g., [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md), [Task Endpoint Guide](Task_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).