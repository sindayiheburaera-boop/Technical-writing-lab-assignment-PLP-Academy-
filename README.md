# TECHNICAL WRITING LAB

Student: Sindayihebura Eraste
Course: Technical Writing
Institution: Power Learn Project (PLP) Academy

---

Exercise A: User Manual Procedure

Task: Setting Up a GitHub Repository and Making Your First Commit

1. Introduction

GitHub is an online platform that allows developers to store, manage, and collaborate on software projects. A repository is a storage location for project files, including source code and documentation.

This procedure explains how a beginner can create a GitHub repository and make their first commit using the GitHub website.

2. Prerequisites

Before starting, the user needs:

1. A computer, laptop, or smartphone with internet access.
2. A working web browser such as Google Chrome or Firefox.
3. An active GitHub account.
4. A valid email address registered with GitHub.
5. Basic computer skills, including opening websites and typing information.

3. Step-by-Step Procedure

Step 1: Open GitHub

Action: Open your web browser and visit https://github.com.

Expected result: The GitHub homepage appears.

Step 2: Sign in to GitHub

Action: Enter your registered email or username and password in the login form.

Expected result: Your GitHub dashboard appears.

Step 3: Start creating a repository

Action: Click the plus (+) icon and select New repository.

Expected result: The Create a new repository page appears.

Step 4: Enter the repository name

Action: Type a suitable project name in the Repository name field.

Expected result: The repository name appears in the field.

Step 5: Add a project description

Action: Enter a short explanation of your project in the Description field.

Expected result: The project description appears in the field.

Step 6: Choose repository visibility

Action: Select Public or Private.

Expected result: Your preferred repository visibility option is selected.

Step 7: Initialize the repository

Action: Select the Add a README file checkbox.

Expected result: The README option is enabled.

Step 8: Create the repository

Action: Click Create repository.

Expected result: Your new repository opens and displays its README.md file.

Step 9: Edit the README file

Action: Click the pencil icon next to the README file.

Expected result: The README editing interface appears.

Step 10: Enter project information.

Action: Type a short introduction explaining the purpose of your project.

Expected result: Your project information appears in the README editor.

Step 11: Save the changes

Action: Click Commit changes.

Expected result: The commit confirmation window appears.

Step 12: Confirm the first commit

Action: Click Commit changes in the confirmation window.

Expected result: GitHub saves the README file and displays the updated repository.

4. Screenshot Description

Screenshot 1: GitHub Repository Creation Page

The screenshot should show:

- Repository name field.
- Project description field.
- Public and Private visibility options.
- Add a README file checkbox.
- Create repository button.

Screenshot 2: Successful Repository Creation

The screenshot should show:

- The repository name.
- The README.md file.
- The project description.
- The commit history showing the initial commit.

These screenshots will help beginners understand what each stage of the process should look like.

5. Troubleshooting

Common problem: Repository name already exists or is unavailable.

Cause: The user may be trying to create a repository name that is already being used within their GitHub account.

Solution:

1. Choose a different repository name.
2. Check that the new name contains only supported characters.
3. Try creating the repository again.

6. Conclusion

Creating a GitHub repository is an important first step in software development. Following these instructions allows beginners to create a repository, add project documentation, and save their first commit successfully.

---

Exercise B: API Reference Entry

API Documentation: Create a New Task

1. Endpoint Overview

Endpoint Name: Create Task

HTTP Method: POST

Endpoint Path:

"/api/v1/projects/{projectId}/tasks"

2. Description

This endpoint allows an authenticated user to create a new task within a specific project management project.

The user must provide a task title, an assignee user ID, a due date, and a priority level. A task description is optional.

When the task is successfully created, the API returns the newly created task, including its unique ID, project ID, task details, and creation timestamp.

3. Request Parameters

A. Path Parameters

Parameter| Data Type| Required| Description
projectId| String (UUID)| Yes| Unique identifier of the project where the task will be created.

B. Query Parameters

No query parameters are required for this endpoint.

C. Request Body Parameters

Parameter| Data Type| Required| Description
title| String| Yes| Name or title of the task.
description| String| No| Additional information about the task.
assigneeId| String (UUID)| Yes| Unique ID of the user assigned to the task.
dueDate| String (ISO 8601 date)| Yes| Date when the task should be completed.
priority| String (Enum)| Yes| Priority level: low, medium, or high.

4. Required Request Headers

Header| Required| Description
Authorization| Yes| Contains the user's access token using Bearer authentication.
Content-Type| Yes| Specifies that the request body is JSON.
Accept| Yes| Indicates that the client expects a JSON response.

Example:

"Authorization: Bearer YOUR_ACCESS_TOKEN"

"Content-Type: application/json"

"Accept: application/json"

5. Example Request Body

{
  "title": "Complete project documentation",
  "description": "Prepare and review the project technical documentation.",
  "assigneeId": "550e8400-e29b-41d4-a716-446655440001",
  "dueDate": "2027-01-15",
  "priority": "high"
}

6. Example Successful Response

HTTP Status Code: 201 Created

{
  "success": true,
  "message": "Task created successfully.",
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440002",
    "projectId": "770e8400-e29b-41d4-a716-446655440003",
    "title": "Complete project documentation",
    "description": "Prepare and review the project technical documentation.",
    "assigneeId": "550e8400-e29b-41d4-a716-446655440001",
    "dueDate": "2027-01-15",
    "priority": "high",
    "status": "pending",
    "createdAt": "2026-12-22T10:30:00Z"
  }
}

7. HTTP Response Codes

Status Code| Name| Explanation
201| Created| The task was successfully created.
400| Bad Request| The request contains invalid JSON or malformed parameters.
401| Unauthorized| The user is not authenticated or the access token is invalid.
403| Forbidden| The authenticated user does not have permission to create tasks in the project.
404| Not Found| The specified project or assignee does not exist.
409| Conflict| The request conflicts with an existing resource or project constraint.
415| Unsupported Media Type| The request does not use the supported JSON content type.
422| Unprocessable Entity| One or more fields contain invalid values, such as an unsupported priority level or invalid due date.
429| Too Many Requests| The user has exceeded the API request limit.
500| Internal Server Error| An unexpected server error occurred while processing the request.
503| Service Unavailable| The API service is temporarily unavailable.

8. Validation Rules

The API must validate the following information before creating a task:

1. The title must not be empty.
2. The description is optional.
3. The assignee ID must identify an existing user who can be assigned to the project.
4. The due date must use the YYYY-MM-DD format.
5. The priority must be one of three accepted values: low, medium, or high.
6. The project must exist.
7. The authenticated user must have permission to create tasks in the project.

9. Example Error Response

HTTP Status Code: 422 Unprocessable Entity

{
  "success": false,
  "message": "Task validation failed.",
  "errors": {
    "priority": "Priority must be low, medium, or high.",
    "title": "Task title is required."
  }
}

10. Conclusion

The Create Task API endpoint provides a structured way for authenticated users to create and manage tasks within a project management application.

This documentation explains the endpoint, request parameters, authentication requirements, JSON examples, validation rules, and possible HTTP response codes. Clear API documentation helps developers understand how to integrate and use the endpoint correctly.-