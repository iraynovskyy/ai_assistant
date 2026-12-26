# SaaS Service Demo Documentation

## Account Management

Users can change their name and interface language in “Account Settings.” Changes take effect after clicking “Save.” To change an email address, open the “Security” tab and confirm the new address using the link in the email. If the email does not arrive, check your Spam folder. If you cannot access the account, contact support.

Two-factor authentication is set up using an authenticator app. After setting it up, save the recovery codes in a safe place. Each recovery code can be used only once. If you lose your device, you can restore access using one of the saved codes.

## Project Management

The project owner can invite members by email and assign them roles. An administrator manages project settings, an editor creates and modifies tasks, and a viewer has read-only access. A role change takes effect immediately after it is saved. Removing a member does not delete the tasks they created.

Archiving a project hides it from the list of active projects but preserves its tasks and comments. The owner can restore an archived project by opening the list of archived projects and selecting “Restore.”

## Notification Settings

Notifications about new comments and task status changes can be enabled separately. To do this, open the project settings and go to the “Notifications” tab. Users can choose to receive notifications by email or in the app. These settings apply only to the current user.

Do Not Disturb mode lets you temporarily turn off notifications. Set the start and end times for the quiet period in your time zone. Critical account security notifications will still be delivered when Do Not Disturb mode is on.

## Webhook Event Delivery

To set up webhooks, open “Project Settings” → “Integrations” → “Webhooks.” Click “Add subscription,” enter the handler's HTTPS URL, and select the event types. After saving, send a test event using the “Test connection” button.

When a task is created or modified, the service sends a webhook to the subscriber's URL. The handler must return HTTP 2xx within five seconds. If the request fails or times out, the service makes up to three retry attempts. Use `event_id` to prevent the same event from being processed more than once.

## Data Export

The project owner can download all tasks in CSV or JSON format. To do this, open “Project Settings” → “Export” and select a format. When the file is ready, a download link will appear in notifications. A member without the owner role cannot start an export.

## Working with the API

An API key is created in the integration settings. Store the key on the server and do not expose it in client-side JavaScript. If the key is compromised, revoke it and create a new one. The API allows up to 60 requests per minute per key. Exceeding the limit returns HTTP 429. Check the `Retry-After` header before retrying.

## Contacting Support

When submitting a support request, include the project name, a description of the problem, and the steps to reproduce it. Do not attach passwords, API keys, or recovery codes. You can view your request history in the “Support” section. The support agent's reply will appear in the request.
