# Webhook Event Delivery

When a task is created or modified, the service sends a webhook to the subscriber's URL. The handler must return HTTP 2xx within five seconds. If the request fails or times out, the service makes up to three retry attempts. Use `event_id` to prevent the same event from being processed more than once.
