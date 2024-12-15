# Purpose
This page provides detailed information about the Web APIs and cloud functions used by the app. It includes descriptions of the API endpoints, request methods, request and response formats, and authentication mechanisms.

## API Endpoints

### 1. OpenFoodFact API

**Base URL:**  
`https://world.openfoodfacts.org`

**Endpoint:**  
`/api/v0/product/[productnum].json`

**Full Path:**  
`https://world.openfoodfacts.org/api/v0/product/[productnum].json`

**Request Method:**  
`GET`

**Purpose:**  
This endpoint retrieves data on a product corresponding to the provided barcode (`productnum`).

#### Request Format
- **Headers:**
  - `User-Agent`: `{app name} - Android - {app version} - {app URL}`

- **Parameters:**
  - `productnum`: A string representing the barcode of the product.

#### Response Format
- **Body:**  
The API returns a large JSON object with various product details. Below is a partial example focusing on the data used by the app:

    ```json
    {
      "product": {
        "allergens": "en:gluten,en:peanuts,en:milk",
        "image_url": "https://static.openfoodfacts.org/images/products/12345/front.jpg",
        "product_name_en": "Organic Granola Bar",
        "nova_groups": 4,
        "ecoscore_grade": "B",
        "nutriscore_grade": "A",
        "product_name": "Granola Bar",
        "_id": "123456789",
        "ecoscore_data": {
          "scores": {
            "world": 85
          }
        }
      }
    }
    ```

#### Authentication
This API does not require any authentication other than the `User-Agent` HTTP header, which is necessary to avoid being blocked by the server.

---

### 2. Cloud Function - `getRandomTip`

**Base URL:**  
`https://<region>-<project-id>.cloudfunctions.net`

**Endpoint:**  
`/getRandomTip`

**Full Path:**  
`https://<region>-<project-id>.cloudfunctions.net/getRandomTip`

**Request Method:**  
`GET`

**Purpose:**  
This cloud function provides a random tip for reducing environmental impacts.

#### Request Format
- **Headers:**
  - No headers are required.

- **Parameters:**
  - No parameters are used.

#### Response Format
- **Body:**

    ```json
    {
      "text": "Make veggie stock from leftover vegetable scraps!"
    }
    ```

#### Authentication
No authentication is required for this cloud function.

---

## Request and Response Formats

- **Request Headers:**
  - For the OpenFoodFact API, the `User-Agent` header is mandatory to ensure the request is properly identified.
  
- **Request Parameters:**
  - For the OpenFoodFact API, the `productnum` parameter (barcode) is required in the request path.

- **Response Body:**
  - For the OpenFoodFact API, the response includes product details in a JSON format, including product name, allergens, image URL, and scores.
  - For the `getRandomTip` function, the response includes a simple JSON with a "text" field containing the environmental tip.

---

## Authentication
- **OpenFoodFact API:**  
  No formal authentication is required, but requests must include a `User-Agent` header to avoid being blocked by the server.

- **Cloud Function - `getRandomTip`:**  
  No authentication mechanism is required.
