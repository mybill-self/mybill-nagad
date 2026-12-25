# Nagad for MyBill

Nagad merchant payments through the Nagad payment gateway API, verified with Nagad before the invoice is marked paid.

This is the official Nagad payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Nagad website: https://nagad.com.bd
- Nagad API documentation: https://nagad.com.bd/merchant

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Nagad** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Nagad credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID | text | Yes |
| Merchant Account Number | text | No |
| Merchant Private Key | password | Yes |
| Nagad Public Key | password | Yes |

- **Merchant Account Number** — Optional. The Nagad merchant wallet number.
- **Merchant Private Key** — Your RSA private key. Paste it with or without the BEGIN/END lines.
- **Nagad Public Key** — The payment gateway public key Nagad gave you.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.1**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-nagad/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
