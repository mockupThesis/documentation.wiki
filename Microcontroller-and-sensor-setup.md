# Adafruit HUZZAH ESP8266 microcontroller and Adafruit BNO055 sensor setup
### ESP8266 allows you to partition the system flash where you can store infrequently changing data in key-value pairs such as
 * configurations
 * sensor calibrations
 * etc...

The microcontroller stores a WiFi SSID and a password. It tries to connect with the given data, if connection failed three times in a row it starts an AP (Access Point) client with a default SSID and password. The microcontroller also runs an API where you can read or modify the stored settings on different endpoints.
### API endpoints
 * {sensor_IP_address}/api/status - HTTP GET - Read WiFi settings
 * {sensor_IP_address}/api/reboot - HTTP POST - Reboot the sensor
 * {sensor_IP_address}/api/wifi - HTTP POST - Modify WiFi settings
 * {sensor_IP_address}/api/save - HTTP POST - Save current settings
 * {sensor_IP_address}/api/reconnect - HTTP POST - Reconnect to the saved WiFi

### Steps when AP mode is created
 1. Connect to the created Access Point with the default SSID and password
 2. Send a HTTP POST request to the {sensor_IP_address}/api/wifi endpoint
    * MAC/LINUX: curl -X POST {sensor_IP_address}/api/wifi -d ``` '{"ssid":"_ssid_","pass":"_password_","ap":false}' ```
    * Windows: curl -X POST {sensor_IP_address}/api/wifi -d ```{\"ssid\":\"_ssid_\",\"pass\":\"_password_\",\"ap\":false} ```
 3. Send a HTTP POST request to the {sensor_IP_address}/api/save endpoint to save the settings
 4. Send a HTTP POST request to the {sensor_IP_address}/api/reconnect endpoint to reconnect the sensor with the saved parameters
 5. You can reach the sensor on the saved WiFi network 

