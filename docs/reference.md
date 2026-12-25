# Nagad integration reference

Package version 1.0.1. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `nagad`
- Class: `Modules\PaymentGateways\Nagad\NagadGateway`
- Installed path: `modules/payment-gateways/nagad/NagadGateway.php`

## Settings

- `merchant_id` (text), required — Merchant ID
- `merchant_number` (text) — Merchant Account Number. Optional. The Nagad merchant wallet number.
- `private_key` (password), required — Merchant Private Key. Your RSA private key. Paste it with or without the BEGIN/END lines.
- `public_key` (password), required — Nagad Public Key. The payment gateway public key Nagad gave you.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
