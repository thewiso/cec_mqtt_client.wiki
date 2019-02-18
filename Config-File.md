In the _cec_mqtt_client.conf_ file, following settings can be set:

|===
| Setting name | Mandatory | Description | Possible values | Default value

| MQTT_BROKER_ADRESS | true | Address of MQTTbroker (must not be using SSL!) | any | 127.0.0.1:1883
| MQTT_CLIENT_ID | false | Name, which the client should be using when connecting to the MQTT broker | any | TV_CEC_CLIENT
| MQTT_TOPIC_PREFIX | false | Prefix  which is put before the published topics | any | livingRoom/devices/TV
| CEC_DEVICE_NAME | false | OSD name of the CEC device, on which the client is running | ASCII string, maximum 13 characters | MqttCecClient
| LOGGER_LOG_TO_CONSOLE | false | Decides if log output is display in the console | true, false | false
| LOGGER_LEVEL | false | Log level | trace, debug, info, warning, error, crititcal, off | info|===
|===