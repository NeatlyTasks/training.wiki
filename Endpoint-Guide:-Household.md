This guide provides detailed instructions for using the **Household** endpoints of the Neatly backend API. These endpoints allow authenticated users to manage households, including creating, updating, deleting, searching, and managing household members. All endpoints require authentication.

## Base URL
The base URL for all household-related endpoints is `/households`.

## Authentication
All endpoints require a valid JWT token obtained via the authentication process (see [Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Household
- **Endpoint**: `POST /households/`
- **Description**: Create a new household with a unique name. The authenticated user is automatically added as a member.
- **Request Body**:
  ```json
  {
    "name": "string"
  }
  ```
- **Response**: The created household's details.
  ```json
  {
    "id": 1,
    "name": "string",
    "date_created": "2025-06-23T12:52:00Z",
    "date_modified": "2025-06-23T12:52:00Z",
    "active": true,
    "members": [
      {
        "id": 1,
        "username": "john_doe",
        "email": "john@example.com",
        "datetime_created": "2025-06-23T12:00:00Z",
        "datetime_modified": "2025-06-23T12:00:00Z"
      }
    ]
  }
  ```
- **Status Codes**:
  - `201 Created`: Household created successfully.
  - `400 Bad Request`: Household name already exists.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/households/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Smith Family"}'
  ```

### 2. Update a Household
- **Endpoint**: `PUT /households/{household_id}`
- **Description**: Update an existing household's name or active status. Only household members can update it. Only provided fields are updated.
- **Parameters**:
  - `household_id` (path, integer): The ID of the household to update.
- **Request Body**:
  ```json
  {
    "name": "string", // Optional
    "active": true // Optional
  }
  ```
- **Response**: Updated household details (same format as creation response).
- **Status Codes**:
  - `200 OK`: Household updated successfully.
  - `400 Bad Request`: New household name already exists.
  - `403 Forbidden`: User is not a member of the household.
  - `404 Not Found`: Household not found.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/households/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Updated Smith Family"}'
  ```

### 3. Delete a Household
- **Endpoint**: `DELETE /households/{household_id}`
- **Description**: Delete an existing household. Only household members can delete it.
- **Parameters**:
  - `household_id` (path, integer): The ID of the household to delete.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Household deleted successfully.
  - `403 Forbidden`: User is not a member of the household.
  - `404 Not Found`: Household not found.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/households/1" \
  -H "Authorization: Bearer <token>"
  ```

### 4. Search Households
- **Endpoint**: `POST /households/search/`
- **Description**: Search for households the authenticated user is a member of. If an `id` is provided, returns a single household; otherwise, returns all matching households. If no filters are provided, returns all households the user belongs to.
- **Request Body** (optional):
  ```json
  {
    "id": 1, // Optional
    "name": "string", // Optional
    "active": true // Optional
  }
  ```
- **Response**: List of matching households (same format as creation response).
- **Status Codes**:
  - `200 OK`: Households retrieved successfully.
  - `404 Not Found`: Household not found (when searching by `id`).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/households/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Smith"}'
  ```

### 5. Add a Member to a Household
- **Endpoint**: `POST /households/{household_id}/members/`
- **Description**: Add a member to a household. If no `member_id` is provided, the authenticated user is added; otherwise, the specified member is added.
- **Parameters**:
  - `household_id` (path, integer): The ID of the household.
- **Request Body** (optional):
  ```json
  {
    "member_id": 2 // Optional
  }
  ```
- **Response**:
  ```json
  {
    "message": "Member added to household"
  }
  ```
- **Status Codes**:
  - `201 Created`: Member added successfully.
  - `400 Bad Request`: Member is already in the household.
  - `404 Not Found`: Household or member not found.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/households/1/members/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"member_id": 2}'
  ```

### 6. Remove a Member from a Household
- **Endpoint**: `DELETE /households/{household_id}/members/{member_id}`
- **Description**: Remove a member from a household. Only household members can remove other members.
- **Parameters**:
  - `household_id` (path, integer): The ID of the household.
  - `member_id` (path, integer): The ID of the member to remove.
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Member removed successfully.
  - `400 Bad Request`: Member is not in the household.
  - `403 Forbidden`: User is not a member of the household.
  - `404 Not Found`: Household or member not found.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/households/1/members/2" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (e.g., household updated or searched). |
| `201 Created` | Resource created successfully (e.g., new household or member added). |
| `204 No Content` | Resource deleted successfully (e.g., household or member removed). |
| `400 Bad Request` | Invalid request (e.g., duplicate household name or member already in household). |
| `403 Forbidden` | User not authorized (e.g., not a household member). |
| `404 Not Found` | Resource not found (e.g., household or member). |

## Notes
- All endpoints require a valid JWT token, and operations are restricted to the authenticated user's context.
- The `date_created` and `date_modified` fields use UTC in ISO 8601 format (e.g., `2025-06-23T12:52:00Z`).
- Household names must be unique across the system.
- The `add_member_to_household` endpoint defaults to adding the authenticated user if no `member_id` is provided.
- For household-specific operations (e.g., managing tasks or events), users must select a household using the `/security/select-household/{household_id}` endpoint (see [Authentication Endpoint Guide](Authentication_Endpoint_Guide.md)).
- For further details on other endpoints, refer to the respective API guides (e.g., [Member Endpoint Guide](Member_Endpoint_Guide.md), [Event Endpoint Guide](Event_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).