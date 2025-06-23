This guide provides detailed instructions for using the **List** and **List Item** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage lists and their items within their household, including creating, updating, deleting, and searching. All endpoints require authentication and are restricted to the user's household.

## Base URL
The base URL for all list-related endpoints is `/list`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New List
- **Endpoint**: `POST /list/`
- **Description**: Create a new list within the authenticated user's household. The user is set as the list's author.
- **Request Body**:
  ```json
  {
    "title": "string",
    "private": true // Optional (default: false)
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
    "active": true
  }
  ```
- **Status Codes**:
  - `201 Created`: List created successfully.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/list/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Groceries", "private": true}'
  ```

### 2. Update a List
- **Endpoint**: `PUT /list/{list_id}`
- **Description**: Update an existing list. Only the list's author can modify it. Only provided fields are updated, and `datetime_modified` is set to the current time.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list to update.
- **Request Body**:
  ```json
  {
    "title": "string", // Optional
    "private": true // Optional
  }
  ```
- **Response**: Updated list details (same format as creation response).
  ```json
  {
    "id": 1,
    "title": "Updated Groceries",
    "private": false,
    "author_id": 1,
    "household_id": 1,
    "datetime_created": "2025-06-22T22:07:00Z",
    "datetime_modified": "2025-06-22T23:00:00Z",
    "active": true
  }
  ```
- **Status Codes**:
  - `200 OK`: List updated successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/list/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Groceries"}'
  ```

### 3. Delete a List
- **Endpoint**: `DELETE /list/{list_id}`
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
  curl -X DELETE "https://api.neatly.app/list/1" \
  -H "Authorization: Bearer <token>" \
  ```

### 4. Search Lists
- **Endpoint**: `POST /list/search/`
- **Description**: Search for lists within the user's household. If an `id` is provided, returns a single list; otherwise, returns all matching lists. If no filters are provided, returns all lists in the household.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "title": "string", // Optional
    "private": true, // Optional
    "author_id": 1, // Optional
    "household_id": 1 // Optional (must match user's household)
  }
  ```
- **Response**: List of matching lists (same format as creation response).
- **Status Codes**:
  - `200 OK`: Lists retrieved successfully.
  - `404 Not Found`: List not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/list/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Groceries"}'
  ```

### 5. Create a List Item
- **Endpoint**: `POST /list/{list_id}/items/`
- **Description**: Add a new list item to a specified list. Only the list's author can add items.
- **Parameters**:
  - `list_id` (path, integer): The ID of the list.
- **Request Body**:
  ```json
  {
    "name": "string",
    "description": "string", // Optional
    "quantity": 1, // Optional
    "checked": false // Optional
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
    "date_modified": "2025-06-22T22:07:00Z"
  }
  ```
- **Status Codes**:
  - `201 Created`: List item created successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/list/1/items/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Milk", "quantity": 2}'
  ```

### 6. Update a List Item
- **Endpoint**: `PUT /list/{list_id}/items/{item_id}`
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
    "checked": true // Optional
  }
  ```
- **Response**: Updated list item details (same format as creation response).
- **Status Codes**:
  - `200 OK`: List item updated successfully.
  - `403 Forbidden`: User is not the list's author.
  - `404 Not Found`: List or item not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/list/1/items/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Whole Milk", "checked": true}'
  ```

### 7. Delete a List Item
- **Endpoint**: `DELETE /list/{list_id}/items/{item_id}`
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
  curl -X DELETE "https://api.neatly.app/list/1/items/1" \
  -H "Authorization: Bearer <token>"
  ```

### 8. Search List Items
- **Endpoint**: `POST /list/{list_id}/items/search`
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
    "checked": true // Optional
  }
  ```
- **Response**: List of matching list items (same format as creation response).
- **Status Codes**:
  - `200 OK`: List items retrieved successfully.
  - `404 Not Found`: List or item not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/list/1/items/search" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Milk"}'
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (e.g., list or item updated or searched). |
| `201 Created` | Resource created successfully (e.g., new list or list item). |
| `204 No Content` | Resource deleted successfully (e.g., list or list item). |
| `403 Forbidden` | User not authorized (e.g., not the list's author). |
| `404 Not Found` | Resource not found (e.g., list, list item, or specific ID). |

## Notes
- All endpoints are restricted to the authenticated user's household for security.
- The `datetime_created`, `datetime_modified`, and `date_created`, `date_modified` fields use UTC in ISO 8601 format (e.g., `2025-06-22T22:07:00Z`).
- Only the list's author can create, update, or delete lists and their items, ensuring controlled access.
- The `private` flag on lists and the `checked` flag on list items allow for flexible visibility and status tracking.
- For further details on authentication or other endpoints, refer to the respective API guides (e.g., [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md), [Task Endpoint Guide](Task_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).