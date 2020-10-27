For the PlugFest, three different DXL services supporting the OpenC2 language have been made available via the [PlugFest OpenDXL Broker](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md):

* **VirusTotal** (https://www.virustotal.com)
  * **Request Topic:** `/openc2-virustotal/service/api`
  * Supports querying for file, URL, domain, and IP address reports.

* **MaxMind (GeoLocation)** (https://www.maxmind.com)
  * **Request Topic:** `/openc2-maxmind/service/api`
  * Supports querying for GeoLocation reports.

* **OpenWeatherMap** (https://openweathermap.org)
  * **Request Topic:** `/openc2-openweathermap/service/api`
  * Supports querying for Weather forecasts.

## Querying Services

The following sections walk through the steps necessary to query the services over the [PlugFest OpenDXL Broker](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md). The first section queries the services directly from the OpenDXL Console. The second section demonstrates querying the services via the [OpenC2 DXL Python Client](https://github.com/opendxl/opendxl-openc2-client-python).

### OpenDXL Console

This section walks through the steps to interactively perform an OpenC2 query over OpenDXL via the OpenDXL console.

1. Login to the [PlugFest OpenDXL Console](https://34.86.49.40:8443):
   ```
   https://34.86.49.40:8443
   ```
2. When prompted, provide the following credentials:
   ```
   username: plug
   password: fest
   ``` 

   > Due to using test certificates, most browsers will display a warning when attempting to connect to the 
   > OpenDXL Console. If the browser provides the option to proceed, you can click the appropriate button 
   > to continue to the console.
   >
   > Recent versions of Chrome do not allow you to proceed by simply clicking an accept button. For Chrome, you must
   > click into a blank area of the warning page and type, `thisisunsafe`. This is a very strange process,
   > but it does indeed work.
3. Once logged in, select the `Fabric Monitor` page (top left tool icon), should be the default page.
4. In the `Send Message` pane, switch the `type` of message to `Request` (via the `type` pull-down control).
5. Find one of the **Example Payloads** listed below to test with.
6. Copy the **Request Topic** from the example payload below into the `Topic` text field in the `Send Message` pane.
7. Copy the **Payload** (OpenC2 formatted JSON) portion from the example below into the `Payload` text area of the `Send Message` pane. 
8. Click the `Send Message` button in the `Send Message` pane.
9. The response to the query should be displayed as a new row in the `Received Messages` pane.
10. Double-click on the new row to see the details of the received response. The details include the response payload which is OpenC2 formatted JSON. 

* **Example Payloads**

  * **VirusTotal**

    * File Report (Request Topic: `/openc2-virustotal/service/api`)

      ```
      {
          "action": "query",
          "target": {
              "properties": ["file-report"]
          },
          "actuator": {
              "x-virustotal": {
                  "resource": "7657fcb7d772448a6d8504e4b20168b8"
              }
          }
      }
      ```
    * URL Report (Request Topic: `/openc2-virustotal/service/api`)

      ```
      {
          "action": "query",
          "target": {
              "properties": ["url-report"]
          },
          "actuator": {
              "x-virustotal": {
                  "resource": "https://www.opendxl.com/forum/"
              }
          }
      }
      ```

    * Domain Report (Request Topic: `/openc2-virustotal/service/api`)

      ```
      {
          "action": "query",
          "target": {
              "properties": ["domain-report"]
          },
          "actuator": {
              "x-virustotal": {
                  "domain": "opendxl.com"
              }
          }
      }
      ```

    * IP Address Report (Request Topic: `/openc2-virustotal/service/api`)

      ```
      {
          "action": "query",
          "target": {
              "properties": ["ip-address-report"]
          },
          "actuator": {
              "x-virustotal": {
                  "ip": "34.223.189.43"
              }
          }
      }
      ```

  * **MaxMind** 
 
    * GeoLocation (Request Topic: `/openc2-maxmind/service/api`)

      ```
      {
          "action": "query",
          "target": {
              "properties": ["geolocation"]
          },
          "actuator": {
              "x-maxmind": {
                  "host": "opendxl.com"
              }
          }
      }
      ```
  * **OpenWeatherMap** 

    * Forecast (Request Topic: `/openc2-openweathermap/service/api`)

      ```
      {
          "action": "query",
          "target": {
              "properties": ["forecast"]
          },
          "actuator": {
              "x-openweathermap": {
                  "zip": "97140"
              }
          }
      }
      ```

### OpenC2 DXL Python Client

The following steps walk through querying the services via the the [OpenC2 DXL Python Client](https://github.com/opendxl/opendxl-openc2-client-python).

1. Make sure you have satisfied all of the [Prerequisites](https://github.com/opendxl/opendxl-client-python/wiki/Prerequisites).

2. Open a shell (or command prompt) and install the ``dxlopenc2client`` via ``pip``:
   ```
   pip install dxlopenc2client
   ```

3. Download the latest version of the [OpenC2 DXL distribution package](https://github.com/opendxl/opendxl-openc2-client-python/releases/download/0.1.0/dxlopenc2client-python-dist-0.1.0.zip) which contains the samples that will be executed.
   ```
   wget https://github.com/opendxl/opendxl-openc2-client-python/releases/download/0.1.0/dxlopenc2client-python-dist-0.1.0.zip
   ```

4. Extract the distribution:
   ```
   unzip dxlopenc2client-python-dist-0.1.0.zip
   ```

5. Change to the root directory of the distribution:
   ```
   cd dxlopenc2client-python-dist-0.1.0
   ```

6. Provision the client configuration files used to connect to the [PlugFest OpenDXL Broker](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md). The following demonstrates provisioning the configuration files via the command line. Alternatively, they can be provisioned via the OpenDXL Console (see this [Wiki Page](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md) more information).
   ```
   dxlclient provisionconfig sample 34.86.49.40 test-cn
   ```
   When prompted, enter `plug` for the user name, and `fest` for the password.

7. Run one of the samples in the `sample` directory:
   ```
   python sample/basic/basic_maxmind.py
   ```
   The output should appear similar to the following:
   ```json
   {
       "results": {
           "x-maxmind": {
               "geolocation": {
                   "city": "Boardman",
                   "country_code": "US",
                   "country_name": "United States",
                   "ip": "52.34.87.30",
                   "latitude": 45.8491,
                   "longitude": -119.7143,
                   "metro_code": 810,
                   "region_code": "OR",
                   "region_name": "Oregon",
                   "time_zone": "America/Los_Angeles",
                   "zip_code": "97818"
               },
               "host": "opendxl.com"
           }
       },
       "status": 200
   }
   ```
