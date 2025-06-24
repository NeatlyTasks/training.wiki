This guide provides detailed instructions for using the **Reminders** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage reminders within their household, including creating, updating, deleting, searching, and managing tags associated with reminders. All endpoints require authentication and are restricted to the user's household.

## Base URL
The base URL for all reminder-related endpoints is `/reminders`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Reminder
- **Endpoint**: `POST /reminders/`
- **Description**: Create a new reminder for a specific member within the authenticated user's household. The reminder can be linked to an event or task and associated with tags.
- **Request Body**:
  ```json
  {
    "household_id": 1,
    "member_id": 1,
    "title": "string",
    "datetime": "2025-06-23T15:00:00Z",
    "delivery_method": "string",
    "description": "string", // Optional
    "event_id": 1, // Optional
    "task_id": 1, // Optional
    "tag_ids": [] // Optional (array of tag IDs)
  }
  ```
- **Response**: The created reminder's details, including associated tag IDs.
  ```json
  {
    "id": 1,
    "household_id": 1,
    "member_id": 1,
    "title": "string",
    "datetime": "2025-06-23T15:00:00Z",
    "delivery_method": "string",
    "description": "string",
    "event_id": 1,
    "task_id": 1,
    "tag_ids": [1, 2]
  }
  ```
- **Status Codes**:
  - `201 Created`: Reminder created successfully.
  - `400 Bad Request`: Invalid `household_id`, `member_id`, or `tag_ids`.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/reminders/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"household_id": 1, "member_id": 1, "title": "Doctor Appointment", "datetime": "2025-06-23T15:00:00Z", "delivery_method": "email", "tag_ids": [1]}'
  ```

### 2. Update a Reminder
- **Endpoint**: `PUT /reminders/{reminder_id}`
- **Description**: Update an existing reminder. Only the provided fields are modified, and only reminders within the user's household can be updated.
- **Parameters**:
  - `reminder_id` (path, integer): The ID of the reminder to update.
- **Request Body**:
  ```json
  {
    "title": "string", // Optional
    "datetime": "2025-06-23T16:00:00Z", // Optional
    "delivery_method": "string", // Optional
    "description": "string", // Optional
    "member_id": 2, // Optional
    "event_id": 1, // Optional
    "task_id": 1, // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: Updated reminder details (same format as creation response).
- **Status Codes**:
  - `200 OK`: Reminder updated successfully.
  - `400 Bad Request`: Invalid `member_id` or `tag_ids`.
  - `404 Not Found`: Reminder not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/reminders/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Appointment", "tag_ids": [1, 3]}'
  ```

### 3. Delete a Reminder
- **Endpoint**: `DELETE /reminders/{reminder_id}`
- **Description**: Delete an existing reminder from the user's household.
- **Parameters**:
  - `reminder_id` (path, integer): The ID of the reminder to delete.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Reminder deleted successfully.
  - `404 Not Found`: Reminder not found or not in the user's household.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/reminders/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Reminders
- **Endpoint**: `POST /reminders/search/`
- **Description**: Search for reminders within the user's household. If an `id` is provided, returns a single reminder; otherwise, returns all matching reminders. If no filters are provided, returns all reminders in the household.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "household_id": 1, // Optional (must match user's household)
    "member_id": 1, // Optional
    "title": "string", // Optional
    "datetime": "2025-06-23T15:00:00Z", // Optional
    "delivery_method": "string", // Optional
    "event_id": 1, // Optional
    "task_id": 1 // Optional
  }
  ```
- **Response**: List of matching reminders (same format as creation response).
- **Status Codes**:
  - `200 OK`: Reminders retrieved successfully.
  - `404 Not Found`: Reminder not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/reminders/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Appointment"}'
  ```

### 5. Add a Tag to a Reminder
- **Endpoint**: `POST /reminders/{reminder_id}/tags/`
- **Description**: Add a tag to an existing reminder within the user's household. If the tag does not exist, it is created.
- **Parameters**:
  - `reminder_id` (path, integer): The ID of the reminder to which the tag will be added.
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
  - `400 Bad Request`: Tag name is empty or already associated with the reminder.
  - `404 Not Found`: Reminder not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/reminders/1/tags/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Urgent"}'
  ```

### 6. Remove a Tag from a Reminder
- **Endpoint**: `DELETE /reminders/{reminder_id}/tags/{tag_id}`
- **Description**: Remove a tag from a reminder. If the tag has no other associations, it is deleted from the database.
- **Parameters**:
  - `reminder_id` (path, integer): The ID of the reminder from which the tag will be removed.
  - `tag_id` (path, integer): The ID of the tag to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Tag removed successfully.
  - `404 Not Found`: Reminder or tag not found, or tag not associated with the reminder.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/reminders/1/tags/1" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (e.g., reminder updated or searched). |
| `201 Created` | Resource created successfully (e.g., new reminder or tag association). |
| `204 No Content` | Resource deleted successfully (e.g., reminder or tag association). |
| `400 Bad Request` | Invalid request (e.g., invalid `household_id`, `member_id`, `tag_ids`, or tag already associated). |
| `404 Not Found` | Resource not found (e.g., reminder, tag, or specific ID). |

## Notes
- All endpoints are restricted to the authenticated user's household for security.
- The `datetime` field uses UTC in ISO 8601 format (e.g., `2025-06-23T15:00:00Z`).
- The `household_id` in the request must match the user's selected household, enforced by the JWT token.
- Reminders can be linked to events or tasks via `event_id` or `task_id`, but these are optional.
- The `delivery_method` field specifies how the reminder is sent (e.g., "email", "push"), but its implementation depends on the application's configuration.
- Tags associated with reminders are managed dynamically; adding a tag creates it if it doesn't exist, and removing a tag deletes it if it has no other associations.
- For further details on authentication or other endpoints, refer to the respective API guides (e.g., [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md), [Event Endpoint Guide](Event_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).