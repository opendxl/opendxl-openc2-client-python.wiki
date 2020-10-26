For the PlugFest, three different DXL services supporting the OpenC2 language have been made available via the [PlugFest OpenDXL Broker](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md):

* **VirusTotal**
  * Topic: `/openc2-virustotal/service/api`
  * Description: Supports querying for file, URL, domain, and IP address reports.
* **MaxMind (GeoLocation)**
  * Topic: `/openc2-maxmind/service/api`
  * Description: Supports querying for GeoLocation reports.
* **OpenWeatherMap**
  * Topic: `/openc2-openweathermap/service/api`
  * Description: Supports querying for Weather forecasts.

## Querying Services

The following sections walk through the steps necessary to query the services over the [PlugFest OpenDXL Broker](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md). The first section queries the services directly from the OpenDXL Console. The second sections demonstrates querying the services via the [OpenC2 DXL Python Client](https://github.com/opendxl/opendxl-openc2-client-python).

### OpenDXL Console

TODO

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

5. Change directory to the root of the distribution:
   ```
   cd dxlopenc2client-python-dist-0.1.0
   ```

6. Provision the client configuration files used to connect to the [PlugFest OpenDXL Broker](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md). The following demonstrates provisioning the configuration files via the command line. Alternatively, they can be provisioned via the OpenDXL Console (see this [Wiki Page](https://github.com/oasis-tcs/openc2-usecases/blob/master/SBOM-PoC/OpenDXLBroker.md) more information).