![SharpAPI GitHub cover](https://sharpapi.com/sharpapi-github-laravel-bg.jpg "SharpAPI PHP Client")

# Travel Hospitality Categorization API for PHP

## ✈️ Categorize hospitality products using AI - hotels, resorts with relevance scores

[![Latest Version on Packagist](https://img.shields.io/packagist/v/sharpapi/php-travel-hospitality-categorization.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-travel-hospitality-categorization)
[![Total Downloads](https://img.shields.io/packagist/dt/sharpapi/php-travel-hospitality-categorization.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-travel-hospitality-categorization)

Check the full documentation on the [Travel Hospitality Categorization API for PHP API](https://sharpapi.com/en/catalog/ai/travel-tourism-hospitality/hospitality-product-categorization) page.

---

## Quick Links

| Resource | Link |
|----------|------|
| **Main API Documentation** | [Authorization, Webhooks, Polling & More](https://documenter.getpostman.com/view/31106842/2s9Ye8faUp) |
| **Postman Documentation** | [View Docs](https://documenter.getpostman.com/view/31106842/2sBXVeGseX) |
| **Product Details** | [SharpAPI.com](https://sharpapi.com/en/catalog/ai/travel-tourism-hospitality/hospitality-product-categorization) |
| **SDK Libraries** | [GitHub - SharpAPI SDKs](https://github.com/sharpapi) |

---

## Requirements

- PHP >= 8.0

---

## Installation

### Step 1. Install the package via Composer:

```bash
composer require sharpapi/php-travel-hospitality-categorization
```

### Step 2. Visit [SharpAPI](https://sharpapi.com/) to get your API key.

---
## Laravel Integration

Building a Laravel application? Check the Laravel package version for better integration.

---

## What it does

Categorize hospitality products using AI - hotels, resorts with relevance scores

---

## Usage
```php
<?php

require __DIR__ . '/vendor/autoload.php';

use SharpAPI\TravelHospitality\HospitalityCategorizationClient;
use GuzzleHttp\Exception\GuzzleException;

$apiKey = 'your_api_key_here';
$client = new HospitalityCategorizationClient(apiKey: $apiKey);

try {
    $statusUrl = $client->categorizeHospitalityProduct(
        productName: 'Luxury Beach Resort',
        city: 'Miami',
        country: 'United States',
        language: 'English'
    );

    // Optional: Configure polling
    $client->setApiJobStatusPollingInterval(10);
    $client->setApiJobStatusPollingWait(180);

    // Fetch results (polls automatically)
    $result = $client->fetchResults($statusUrl);
    $resultData = $result->getResultJson();

    echo $resultData;
} catch (GuzzleException $e) {
    echo "API error: " . $e->getMessage();
}
```

---

## Example Response
```json

{
    "data": {
        "type": "api_job_result",
        "id": "afb7cc23-23a5-479c-92a9-be983792dabc",
        "attributes": {
            "status": "success",
            "type": "tth_hospitality_product_categories",
            "result": [
                {
                    "name": "Adult Only Hotels",
                    "weight": 10
                },
                {
                    "name": "Luxury Hotels",
                    "weight": 8.5
                },
                {
                    "name": "Boutique Hotels",
                    "weight": 7.5
                },
                {
                    "name": "Romantic Getaways",
                    "weight": 7
                },
                {
                    "name": "City Hotels",
                    "weight": 6.5
                },
                {
                    "name": "Couples Retreats",
                    "weight": 6
                }
            ]
        }
    }
}

```
---

## Links

The endpoint behind this package is retired on 2027-06-16. Learn more about [all SharpAPI APIs](https://sharpapi.com/en/catalog) on SharpAPI.com.

Related APIs on SharpAPI.com:

- [Product Categorization API](https://sharpapi.com/en/catalog/ai/e-commerce/product-categorization)
- [Keywords/Tags Generator API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/keywords-tags-generator)
- [Product Description Generator API](https://sharpapi.com/en/catalog/ai/e-commerce/product-description-generator)

SharpAPI is a product of [A2Z WEB PTE. LTD.](https://a2zweb.co/).

---

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

---

## Credits

- [A2Z WEB LTD](https://github.com/a2zwebltd)
- [Dawid Makowski](https://github.com/makowskid)
- Boost your [PHP AI](https://sharpapi.com/) capabilities!

---

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

> **Deprecated:** the SharpAPI endpoint behind this package stops working on **2027-06-16**. Until then `categorizeHospitalityProduct()` keeps working and raises an `E_USER_DEPRECATED` notice. Plan a replacement before that date.

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.

---

## Social Media

🚀 For the latest news, tutorials, and case studies, don't forget to follow us on:
- [SharpAPI X (formerly Twitter)](https://x.com/SharpAPI)
- [SharpAPI YouTube](https://www.youtube.com/@SharpAPI)
- [SharpAPI Vimeo](https://vimeo.com/SharpAPI)
- [SharpAPI LinkedIn](https://www.linkedin.com/products/a2z-web-ltd-sharpapicom-automate-with-aipowered-api/)
- [SharpAPI Facebook](https://www.facebook.com/profile.php?id=61554115896974)
