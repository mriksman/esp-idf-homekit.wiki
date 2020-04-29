Events, Queues, Tasks
=====================
Event Loops
-----------
### Legacy Event Loop
In the legacy event loop, all possible event types and event data structures had to be defined in `system_event_id_t` enumeration and `system_event_info_t` union, which made it impossible to send custom events to the event loop, and use the event loop for other kinds of events. 

This event loop implementation is started using `esp_event_loop_init()` function. Application typically supplies an _event handler_.
```
esp_event_loop_init(event_handler, NULL);
```
Event handler receives a pointer to the event `structure system_event_t` which describes current event. This structure follows a tagged union pattern: `event_id` member indicates the type of event, and `event_info` member is a union of description structures. Application event handler will typically use `switch(event->event_id)` to handle different kinds of events.
```
static esp_err_t event_handler(void *ctx, system_event_t *event) {
    switch(event->event_id) {
    case SYSTEM_EVENT_STA_START:
```

### New Event Loop
New event loop implementation uses esp_event library. In the examples, the default event loop is used, which is a special type of loop used for system events (WiFi events, for example). The handle for this loop is hidden from the user. 
```
ESP_ERROR_CHECK(esp_event_loop_create_default());
ESP_ERROR_CHECK(esp_event_handler_register(WIFI_EVENT, ESP_EVENT_ANY_ID, &event_handler, NULL));
ESP_ERROR_CHECK(esp_event_handler_register(IP_EVENT, IP_EVENT_STA_GOT_IP, &event_handler, NULL));
```
```
static void event_handler(void* arg, esp_event_base_t event_base, 
int32_t event_id, void* event_data) {
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
```
System events are only posted to the default event loop. You cannot try and create your own event loop and register System events to it. You can, however, register multiple callback handlers in response to a System Event – each handler will be called in the order they were registered.

### Issues with mDNS
In ESP-IDF, the mDNS component has been updated to automatically register a handler with the new event loop.
In the old mDNS code, the user was required to call the following function from within the legacy event loop;
```
esp_err_t legacy_event_handler(void *ctx, system_event_t *event) {
    mdns_handle_system_event(ctx, event);
    return ESP_OK;
}
```

Task Events
-----------
Events can be sent to a task using an intermediary object. Examples of such objects are queues, semaphores, mutexes and event groups. Task notifications are a method of sending an event directly to a task without the need for such an intermediary object.
```
static void retry_connect_task(void * arg)
{
    uint32_t ul_notifiction_value = 0;
    while(!ul_notifiction_value) {
        esp_wifi_connect();

        // Wait here (like vTaskDelay) and check for an external event notification.
        // If set exit while() loop and delete task
        ul_notifiction_value = ulTaskNotifyTake(pdTRUE, 10000/portTICK_PERIOD_MS); 
    }
    vTaskDelete(NULL);
}
```
`pdTRUE` will clear the incremented notification value, thus making it act like a binary semaphore.

In another task, you send the command
```
// This sends a notification to the task which will increment the 'notification value'
xTaskNotifyGive(retry_connect_task_handle);
```