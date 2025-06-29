- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Reminder](#1-create-a-reminder)
  - [2. Update a Reminder](#2-update-a-reminder)
  - [3. Delete a Reminder](#3-delete-a-reminder)
  - [4. Search Reminders](#4-search-reminders)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Reminders endpoint allows users to manage reminders associated with their households and members. This functionality helps in organizing tasks, events, and notifications, ensuring important activities are tracked and delivered effectively.

For authentication details, please refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with reminders. Each endpoint requires proper authentication to ensure data security and relevance to the user's household.

### 1. Create a Reminder

- **Description**: Creates a new reminder for a specific member within the user's household. This endpoint is useful for setting up notifications for tasks or events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body**: The request body must include JSON data with the reminder details. Below is an example with all possible attributes, including comments on whether they are required or optional and any constraints.
  ```jsonc
  {
    "household_id":    123,          // Required: Positive integer ID of the household
    "member_id":       456,          // Required: Positive integer ID of the member
    "title":           "Buy milk",   // Required: String with at least one character
    "datetime":        "2023-12-31T23:59:59Z", // Required: ISO 8601 datetime string
    "delivery_method": "email",      // Required: String indicating delivery method (e.g., "email", "sms")
    "event_id":        789,          // Optional: Positive integer ID of an associated event
    "task_id":         null,         // Optional: Positive integer ID of an associated task
    "description":     "Don't forget", // Optional: String with at least one character
    "tag_ids":         [1, 2],       // Optional: List of positive integer IDs of tags
  }
  ```
- **Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Reminder was successfully created. |
  | 400  | Bad Request | Invalid input data, such as mismatched household ID or invalid member ID. |

### 2. Update a Reminder

- **Description**: Updates an existing reminder in the user's household. This endpoint supports partial updates, allowing only specific fields to be modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body**: The request body is optional but can include JSON data with fields to update. All fields are optional. Below is an example with all possible attributes.
  ```jsonc
  {
    "title":           "Updated title",  // Optional: String with at least one character
    "datetime":        "2024-01-01T00:00:00Z", // Optional: ISO 8601 datetime string
    "delivery_method": "sms",            // Optional: String indicating delivery method (e.g., "email", "sms")
    "event_id":        789,              // Optional: Positive integer ID of an associated event
    "task_id":         null,             // Optional: Positive integer ID of an associated task
    "description":     "Updated description", // Optional: String with at least one character
    "active":          true,             // Optional: Boolean indicating if the reminder is active
    "member_id":       456,              // Optional: Positive integer ID of the member
    "tag_ids":         [1, 2, 3],        // Optional: List of positive integer IDs of tags
  }
  ```
- **Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Reminder was successfully updated. |
  | 400  | Bad Request | Invalid input data, such as invalid member ID or tag IDs. |
  | 404  | Not Found | The specified reminder does not exist in the user's household. |

### 3. Delete a Reminder

- **Description**: Deletes a specific reminder from the user's household. This endpoint is used to remove reminders that are no longer needed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the reminder is identified by the ID in the path.
- **Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Reminder was successfully deleted. |
  | 404  | Not Found | The specified reminder does not exist in the user's household. |

### 4. Search Reminders

- **Description**: Searches for reminders in the user's household based on provided criteria. This can return a list of matching reminders or a single reminder if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search/
  ```
- **Request Body**: The request body can include JSON data with search criteria. All fields are optional. Below is an example with all possible attributes.
  ```jsonc
  {
    "id":           123,          // Optional: Positive integer ID of the reminder
    "household_id": 456,          // Optional: Positive integer ID of the household (typically not needed as it's user-specific)
    "member_id":    789,          // Optional: Positive integer ID of the member
    "event_id":     101,          // Optional: Positive integer ID of an associated event
    "task_id":      null,         // Optional: Positive integer ID of an associated task
    "title":        "Groceries",  // Optional: String with at least one character for title matching
    "datetime":     "2023-12-31T23:59:59Z", // Optional: ISO 8601 datetime string for date matching
    "active":       true,         // Optional: Boolean to filter active reminders
  }
  ```
- **Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Returns a list of reminders matching the search criteria. |
  | 400  | Bad Request | Invalid input data in the search criteria. |
  | 404  | Not Found | No reminders found, such as when searching for a specific ID that does not exist. |

## Error Handling

When using the Reminders endpoint, common errors may occur due to invalid input or access issues. Here are some typical error codes and troubleshooting steps:

- **400 Bad Request**: This error indicates that the request data is invalid or missing required fields. To troubleshoot, verify that all required fields are provided, IDs are correct and positive integers, and strings meet minimum length requirements. Check the response detail for specific error messages.
  
- **404 Not Found**: This occurs when attempting to access, update, or delete a reminder that does not exist in the user's household. Ensure the reminder ID is correct and that it belongs to the currently selected household. If using search, confirm the criteria match existing reminders.

In general, always review the response details for clues, and ensure authentication is properly set up by referring to the security guide.

## Tips and Tricks

To make the most of the Reminders endpoint, consider the following best practices:

- Use the ISO 8601 format (e.g., "2023-12-31T23:59:59Z") for all datetime fields to ensure consistent parsing and avoid errors.
- When updating reminders, only include the fields you want to change in the request body to minimize data transfer and reduce the risk of accidental modifications.
- Leverage the search endpoint effectively by combining multiple criteria (e.g., member ID and date) to retrieve specific subsets of reminders, which can help in building efficient applications or scripts.
- Regularly validate household and member IDs before making requests to prevent common 400 or 404 errors.
- For bulk operations, consider using the search endpoint first to identify relevant reminders, then perform updates or deletes as needed.