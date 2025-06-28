This guide provides detailed instructions for using the **Event** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage events within their household, including creating, updating, deleting, searching, managing attendees, and tags. All endpoints require authentication.

## Base URL
The base URL for all event-related endpoints is `/events`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide-%E2%80%90-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Event
- **Endpoint**: `POST /events/`
- **Description**: Create a new event associated with the authenticated user's household. The user is set as the event's author.
- **Request Body**:
  ```json
  {
    "title": "string",
    "start_time": "2025-06-21T15:00:00Z",
    "description": "string", // Optional
    "end_time": "2025-06-21T16:00:00Z", // Optional
    "location": "string", // Optional
    "recurrence_unit": "string", // Optional (e.g., "daily", "weekly")
    "recurrence_interval": 1, // Optional
    "visibility": "string", // Optional (e.g., "public", "private")
    "project_id": 1, // Optional
    "attendee_ids": [1, 2], // Optional
    "tag_ids": [1, 2] // Optional (array of tag IDs)
  }
  ```
- **Response**: The created event's details, including attendees and tags.
  ```json
  {
    "id": 1,
    "title": "string",
    "start_time": "2025-06-21T15:00:00Z",
    "description": "string",
    "end_time": "2025-06-21T16:00:00Z",
    "location": "string",
    "recurrence_unit": "string",
    "recurrence_interval": 1,
    "visibility": "string",
    "project_id": 1,
    "author_id": 1,
    "household_id": 1,
    "attendees": [
      {"id": 1, "username": "john_doe", "email": "john@example.com", ...},
      {"id": 2, "username": "jane_doe", "email": "jane@example.com", ...}
    ],
    "tag_ids": [1, 2]
  }
  ```
- **Status Codes**:
  - `201 Created`: Event created successfully.
  - `400 Bad Request`: Invalid attendee or tag IDs.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/events/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Team Meeting", "start_time": "2025-06-21T15:00:00Z", "attendee_ids": [1, 2], "tag_ids": [1]}'
  ```

### 2. Update an Event
- **Endpoint**: `PUT /events/{event_id}`
- **Description**: Update an existing event. Only the event's author can modify it. Only provided fields are updated.
- **Request Parameters**:
  - `event_id` (path, integer): The ID of the event to update.
- **Request Body**:
  ```json
  {
    "title": "string", // Optional
    "start_time": "2025-06-21T15:00:00Z", // Optional
    "description": "string", // Optional
    "end_time": "2025-06-21T16:00:00Z", // Optional
    "location": "string", // Optional
    "recurrence_unit": "string", // Optional
    "recurrence_interval": 1, // Optional
    "visibility": "string", // Optional
    "project_id": 1, // Optional
    "attendee_ids": [1, 2], // Optional
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: Updated event details (same format as creation response).
- **Status Codes**:
  - `200 OK`: Event updated successfully.
  - `400 Bad Request`: Invalid attendee or tag IDs.
  - `403 Forbidden`: User is not the event's author.
  - `404 Not Found`: Event not found or not in the user's household.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/events/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Meeting", "attendee_ids": [1, 3], "tag_ids": [1, 3]}'
  ```

### 3. Delete an Event
- **Endpoint**: `DELETE /events/{event_id}`
- **Description**: Delete an existing event. Only the event's author can delete it.
- **Request Parameters**:
  - `event_id` (path, integer): The ID of the event to delete.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Event deleted successfully.
  - `403 Forbidden`: User is not the event's author.
  - `404 Not Found`: Event not found or not in the user's household.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/events/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Events
- **Endpoint**: `POST /events/search/`
- **Description**: Search for events within the user's household. If an `id` is provided, returns a single event; otherwise, returns all matching events.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "title": "string", // Optional
    "start_time": "2025-06-21T15:00:00Z", // Optional
    "description": "string", // Optional
    "end_time": "2025-06-21T16:00:00Z", // Optional
    "location": "string", // Optional
    "recurrence_unit": "string", // Optional
    "recurrence_interval": 1, // Optional
    "visibility": "string", // Optional
    "project_id": 1, // Optional
    "author_id": 1, // Optional
    "household_id": 1, // Optional (must match user's household)
    "tag_ids": [1, 2] // Optional
  }
  ```
- **Response**: List of matching events (same format as creation response).
- **Status Codes**:
  - `200 OK`: Events retrieved successfully.
  - `404 Not Found`: Event not found (when searching by ID).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/events/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Meeting", "tag_ids": [1]}'
  ```

### 5. Add an Attendee to an Event
- **Endpoint**: `POST /events/{event_id}/attendees`
- **Description**: Add a member to an event's attendees. Only the event's author or the member themselves can add the attendee.
- **Request Parameters**:
  - `event_id` (path, integer): The ID of the event.
- **Request Body**:
  ```json
  {
    "member_id": 1
  }
  ```
- **Response**:
  ```json
  {"message": "Attendee added"}
  ```
- **Status Codes**:
  - `201 Created`: Attendee added successfully.
  - `400 Bad Request`: Member is already an attendee.
  - `403 Forbidden`: User is neither the author nor the attendee.
  - `404 Not Found`: Event or member not found.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/events/1/attendees" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"member_id": 2}'
  ```

### 6. Remove an Attendee from an Event
- **Endpoint**: `DELETE /events/{event_id}/attendees/{member_id}`
- **Description**: Remove a member from an event's attendees. Only the event's author or the member themselves can remove the attendee.
- **Request Parameters**:
  - `event_id` (path, integer): The ID of the event.
  - `member_id` (path, integer): The ID of the member to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Attendee removed successfully.
  - `400 Bad Request`: Member is not an attendee.
  - `403 Forbidden`: User is neither the author nor the attendee.
  - `404 Not Found`: Event or member not found.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/events/1/attendees/2" \
  -H "Authorization: Bearer <token>"
  ```

### 7. Add a Tag to an Event
- **Endpoint**: `POST /events/{event_id}/tags/`
- **Description**: Add a tag to an existing event within the user's household. If the tag does not exist, it is created.
- **Parameters**:
  - `event_id` (path, integer): The ID of the event to which the tag will be added.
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
  - `400 Bad Request`: Tag name is empty or already associated with the event.
  - `404 Not Found`: Event not found or not in the user's household.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/events/1/tags/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Urgent"}'
  ```

### 8. Remove a Tag from an Event game
- **Endpoint**: `DELETE /events/{event_id}/tags/{tag_id}`
- **Description**: Remove a tag from an event. If the tag has no other associations, it is deleted from the database.
- **Parameters**:
  - `event_id` (path, integer): The ID of the event from which the tag will be removed.
  - `tag_id` (path, integer): The ID of the tag to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Tag removed successfully.
  - `404 Not Found`: Event or tag not found, or tag not associated with the event.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/events/1/tags/1" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful. |
| `201 Created` | Resource created successfully (e.g., new event, attendee, or tag association). |
| `204 No Content` | Resource deleted successfully (e.g., event or tag association). |
| `400 Bad Request` | Invalid request (e.g., invalid attendee/tag IDs or member already an attendee). |
| `403 Forbidden` | User not authorized (e.g., not the event's author or attendee). |
| `404 Not Found` | Resource not found (e.g., event, member, tag, or specific event ID). |

## Notes
- All endpoints are restricted to the authenticated user's household for security.
- The `start_time` and `end_time` fields use UTC in ISO 8601 format (e.g., `2025-06-21T15:00:00Z`).
- Only the event's author can update or delete an event, but attendees can add or remove themselves.
- Tags associated with events are managed dynamically; adding a tag creates it if it doesn't exist, and removing a tag deletes it if it has no other associations.
- For further details on authentication or other endpoints, refer to the respective API guides (e.g., [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md), [Task Endpoint Guide](Task_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).