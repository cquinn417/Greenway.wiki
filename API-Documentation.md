## Purpose
Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.

## API Endpoints
List of API endpoints with descriptions of their purpose.


### OpenFoodFact API
* **Base URL:** https://world.openfoodfacts.org/api/v0/product/
* **Endpoint path:** item barcode.
* **HTTP Method: GET**
  * **Full URL:** https://world.openfoodfacts.org/api/v0/product/barcode
  * **Purpose:** To retrieve data on the item with the corresponding barcode.

## Request and Response Formats
**Purpose:** Details of the expected request and response formats, including headers, parameters, and body content.

### Request Format
* **API URL:** https://world.openfoodfacts.org/api/v0/product/[productnum].json
* **HTTP method:** GET
* **header:** User-Agent: `appname` - Android - 0.1 - `Flutterflow app link`

### Response Format


## Authentication
**Purpose:** Description of any authentication mechanisms used (e.g. API keys and how they are managed).

**Authentication mechanisms:** GreenWay does not use any API keys; thus, no authentication mechanisms are used at the moment. 
