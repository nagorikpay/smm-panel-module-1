<p align="center">
  <img src="https://raw.githubusercontent.com/nagorikpay/nagorikpay/main/assets/logo.png" alt="NagorikPay" width="340" />
</p>

# NagorikPay SMM Panel Module 1

Accept payments in your SMM panel through [NagorikPay](https://nagorikpay.com) (bKash, Nagad, Rocket, Upay and bank).

## Files

| File | Purpose |
| --- | --- |
| `app/controller/addfunds/Initiators/nagorikpay.php` | Creates the NagorikPay payment when a user adds funds |
| `app/controller/payment/nagorikpay.php` | Callback handler — verifies the payment and credits the user balance |
| `app/controller/addfunds.php`, `app/controller/payment.php`, `app/controller/addfunds/getForm.php` | Panel controllers with the NagorikPay method wired in |
| `admin/controller/settings/paymentMethods.php` and `admin/controller/settings/paymentMethods/` | Admin payment-method settings (API key, exchange rate) |
| `db.sql` | Registers the NagorikPay payment method in the database |

## Installation

1. Back up your panel files and database first.
2. Import `db.sql` into your panel database. This adds the `NagorikPay` payment method.
3. Copy the `app/` and `admin/` files into the matching folders of your SMM panel, merging with your existing code where needed.
4. In the admin panel, open **Settings > Payment Methods > NagorikPay** and enter:
   - **API Key** — your NagorikPay brand API key
   - **Exchange Rate** — panel currency to BDT rate
   - Minimum / maximum payment amounts
5. Activate the payment method.

## How it works

- The user enters an amount on the Add Funds page and is redirected to NagorikPay to pay.
- NagorikPay sends a webhook to `payment/nagorikpay`.
- The callback verifies the transaction server-to-server with NagorikPay, checks the paid amount, and only then credits the user balance (including any configured fee/bonus).

## Support

- Website: https://nagorikpay.com
- Email: support@nagorikpay.com
- Developer docs: https://nagorikpay.com/developers
