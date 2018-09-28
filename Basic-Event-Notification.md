This sample registers a callback to receive event notifications from the DXL
fabric when new MISP events are created. The sample creates a new event on a
MISP server via the MISP _Events_ API. The sample waits for a corresponding
event notification from the DXL fabric via the MISP ZeroMQ plugin. The sample
displays the contents of the payload from the event notification that it
receives.

For more information on the MISP _Events_ API, see the
[PyMISP new_event API](https://media.readthedocs.org/pdf/pymisp/master/pymisp.pdf)
and [MISP Event API](https://misp.gitbooks.io/misp-book/content/automation/#post-events)
documentation. For more information on the ZeroMQ plugin, see the documentation
for the
[MISP ZeroMQ plugin](https://misp.gitbooks.io/misp-book/misp-zmq/#misp-zeromq-configuration).

### Sample Code

The code for the sample is broken into two main sections.

The first section is responsible for registering a callback to receive
notifications for ``misp_json`` MISP ZeroMQ notifications:

```python
EVENT_TOPIC = "/opendxl-misp/event/zeromq-notifications/misp_json"

...

# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    # Create and add event listener
    class MyEventCallback(EventCallback):
        def on_event(self, event):
            event_payload_dict = MessageUtils.json_payload_to_dict(event)
            # Check the event payload to see if the OpenDXL event was triggered
            # by the new MISP event that the sample created.
            if "Event" in event_payload_dict and \
                "info" in event_payload_dict["Event"] and \
                event_payload_dict["Event"]["info"] == \
                    "OpenDXL MISP event notification example":
                # Print the payload for the received event
                print("Received event:\n{}".format(
                    MessageUtils.dict_to_json(event_payload_dict,
                                              pretty_print=True)))

    # Register the callback with the client
    client.add_event_callback(EVENT_TOPIC, MyEventCallback())
```

When a notification is received, the contents of the event are displayed.

The second section is responsible for creating the MISP event which triggers the
MISP ZeroMQ event notification.

```python
# Create the new event request
request_topic = "/opendxl-misp/service/misp-api/new_event"
new_event_request = Request(request_topic)

# Set the payload for the new event request
MessageUtils.dict_to_json_payload(new_event_request, {
    "distribution": 3,
    "info": "OpenDXL MISP event notification example",
    "analysis": 1,
    "threat_level_id": 3
})

print("Create new MISP event and wait for notification via ZeroMQ ...")

# Send the new event request
new_event_response = client.sync_request(new_event_request, timeout=30)

if new_event_response.message_type == Message.MESSAGE_TYPE_ERROR:
    print("Error invoking service with topic '{}': {} ({})".format(
        request_topic, new_event_response.error_message,
        new_event_response.error_code))
    exit(1)

# Wait a few seconds for the new MISP event notification to be delivered
# to the DXL fabric
time.sleep(5)
```

After connecting to the DXL fabric, a request message is created with a topic
that targets the "new_event" method of the MISP API DXL service.

The next step is to set the `payload` of the request message. The contents of
the payload include information to store in the MISP event.

The next step is to perform a synchronous request via the DXL fabric. The
presence of the new MISP event on the server should trigger the receipt of
the event notification above.

### Output

The output should appear similar to the following:

```
Create new MISP event and wait for notification via ZeroMQ ...
Received event:
{
    "Event": {
        "Attribute": [],
        "Galaxy": [],
        "Object": [],
        "Org": {
            "id": "1",
            "name": "ORGNAME",
            "uuid": "5ad76731-5170-4bda-88fe-0179ac110002"
        },
        "Orgc": {
            "id": "1",
            "name": "ORGNAME",
            "uuid": "5ad76731-5170-4bda-88fe-0179ac110002"
        },
        "RelatedEvent": [],
        "ShadowAttribute": [],
        "analysis": "1",
        "attribute_count": "0",
        "date": "2018-09-27",
        "disable_correlation": false,
        "distribution": "3",
        "extends_uuid": "",
        "id": "175",
        "info": "OpenDXL MISP event notification example",
        "locked": false,
        "org_id": "1",
        "orgc_id": "1",
        "proposal_email_lock": false,
        "publish_timestamp": "1538008974",
        "published": true,
        "sharing_group_id": "0",
        "threat_level_id": "3",
        "timestamp": "1538008973",
        "uuid": "5bac278d-b910-4912-9b3f-03f7ac110005"
    }
}
```
