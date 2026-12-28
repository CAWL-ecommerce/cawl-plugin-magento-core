# Cawl Online Payments

**Payment methods**

Our plugin supports from the most global to very local payment methods to support business all over the world:

- **Credit and debit cards:** Visa, Mastercard, American Express, Carte Bancaire, Diners, JCB, Maestro, Union Pay International
- **Mobile payment methods:** Alipay+, Apple Pay, Google Pay, WeChatPay
- **Buy Now Pay Later:** Klarna, Oney 3x-4x, Oney Financement Long,
- **Alternative payment methods:** iDEAL, Bancontact, PayPal, Bizum, Cpay, Multibanco, Przelewy24, Twint, EPS, Bank Transfer by Cawl
- **Giftcards:** Intersolve gift cards, OneyBrandedGiftCard, Illicado, Giftcard Limonetik

**Process high-conversion payments**

Our Magento plugin makes use of our latest set of API, built specifically to ensure a high conversion rate for anyone using them:

- **Lightning mode:** Simply configure your credentials, and you’re ready to go!
- **Remember me:** use the native vault functionality from Magento to save your customers payment details and facilitate the
  journey of returning customers
- **Auto-format card number:** our payment page ensures that the card number is easily readable by any consumer using it
- **Automatic brand detection:** automatically detect the brand of the card used to avoid any error during the payment
  process.
- **Adaptative keyboard:** display the right keyboard on the right field on the payment page
- **28 supported languages** for the payment page
- **Compatible with advanced fraud solutions:** our plugin is fully compatible with the Cawl fraud solution. Build up your
  custom rules to ensure any legitimate transaction can go through, and block any fraudulent transaction.
- **Fully customizable payment pages:** the payment page is fully customizable through a powerful template builder allowing
  you to have access to both HTML and CSS of the payment page to fully blend in your own website style.
- **Authorize now, capture later:** we support separate authorization and capture, allowing you to manage the payment after
  the shipping while making sure all the necessary checks are performed on the card. We even support pre-authorization for
  sectors that need it!
- **Mobile first experience:** our solution is built to be fully responsive and will adapt to any device the customers may use.

**Provide the best checkout experience**

We made sure your customers remains as long as possible on your website and can retry seamlessly in case of a failed attempt, and
that at any time your Magento is fully up to date with the latest payment information

- **Basket is kept when clicking on “back”:** what is more frustrating that losing your basket when you click on “back” in your
  browser? Our plugin offers a native solution for this problematic!
- **Dynamic feedback:** our plugin will listen to feedback from Cawl to update the transaction status, while
  actively questioning the payment system to make sure no discrepancy occurs on your platform.
- **Submit basket details to the payment page:** on top of providing a best-in-class customer experience, this will also enable
  some specific payment methods like Klarna on your checkout page. The order data from the cart will be displayed on the
  Cawl Payment Page for enhanced buyer experience.
- **Integrate directly with our PWA extension:** we have also made available a Magento PWA extension that will help you build your storefront as easily as possible and introduce you to headless commerce.

**Follow up your transactions**

On top of allowing you to process successful transactions, our plugin will also provide you the tools needed to follow up failed
transactions and take actions accordingly

- **Customizable statuses:** even though we implemented the out-of-the-box Magento native flows, our plugin allow further
  customization to ensure the payments follow your flows and are adapted to any kind of business.
- **Manage maintenance operations:** our plugin allows you to easily maintain your transactions directly from the Magento
  Admin panel, making sure you can process multiple and partial captures and refunds directly from the native Magento
  interface.
- **Advanced logging system:** we have developed an advanced logging system that will allow you to easily retrieve all logs
  related to a specific transaction whenever you need it. This will allow you to further analyze your conversion numbers, and
  take enlightened business decisions accordingly.

## Core extension
[![M2 Coding Standard](https://github.com/Worldline-Plugins/cawl-plugin-magento-core/actions/workflows/coding-standard.yml/badge.svg?branch=develop)](https://github.com/Worldline-Plugins/cawl-plugin-magento-core/actions/workflows/coding-standard.yml)
[![M2 Mess Detector](https://github.com/Worldline-Plugins/cawl-plugin-magento-core/actions/workflows/mess-detector.yml/badge.svg?branch=develop)](https://github.com/Worldline-Plugins/cawl-plugin-magento-core/actions/workflows/mess-detector.yml)

This is a core module that are used with Cawl payment solutions.

To install these solutions from the GitHub:
- [all payment methods](https://github.com/Worldline-Plugins/cawl-plugin-magento) at once
- only [credit card](https://github.com/Worldline-Plugins/cawl-plugin-magento-creditcard)
- only [hosted checkout](https://github.com/Worldline-Plugins/cawl-plugin-magento-hostedcheckout)
- [redirect payments (single payment buttons)](https://github.com/Worldline-Plugins/cawl-plugin-magento-redirect-payments)

### Change log:

### 1.1.51
- Added: BLIK payment method
- Changed: Update the Chèque Vacances Connect payment method and its management
- Changed: Add split between Oney 3x4x and Oney3x & Oney4x
- Changed: Rebrand module labels and descriptions
- Fixed: Update FR translations

### 1.1.50
- Added: MB Way payment method
- Added: in3 payment method
- Added: Dankort payment method
- Added: Discover payment method

### 1.1.49
- Added: PostFinance Pay payment method

### 1.1.48
- Changed: Add Wero payment method

### 1.1.47
- Fixed: Validate checkout addresses before the payment redirect to prevent paid payments without an order
- Fixed: Checkout page breaking when the address could not be saved to the address book

### 1.1.46
- Fixed: Handling and processing Void action from order details page

### 1.1.45
- Changed: Remove constraint to be logged in for Mealvouchers

### 1.1.44
- Fixed: Adjust tax amounts rounding and prevent a validation amount failure
- Fixed: Sending emails with multiple addresses in the CC field

### 1.1.43
- Changed: "Group Cards" is now enabled by default on new installations
- Changed: Card saving now requires an enabled vault and a logged in shopper

### 1.1.42
- Fixed: Connection error when saving API and Webhook credentials on PHP 8.5 and Magento 2.4.9
- Fixed: Order details rendering for split payments
- Changed: Update Sofinco payment method title on the checkout

### 1.1.41
- Fixed: Fixing security issues

### 1.1.40
- Added: New signature types options for SEPA Direct Debit

### 1.1.39
- Added: Soft-delete handling for quote-linked tables

### 1.1.38
- Fixed: Support new PAYID format

### 1.1.37
- Fixed: Fix the issue with cart staying active despite the order being placed
- Fixed: Add check if the store is connected to CAWL before retrieving products from API

### 1.1.36
- Added: Configuration option to skip the CAWL payment confirmation page
- Fixed: Mealvouchers product type mapping and line item adjustments

### 1.1.35
- Added: Support of Illicado payment method
- Upgrade PHP SDK to 8.3 version

### 1.1.34
- Added: Linxo Connect payment method

### 1.1.33
- Fixed: Handle formatting phone number when it is optional

### 1.1.32
- Fixed: Creating an online invoice for orders
- Fixed: Amount discrepancy check for non-worldline methods
- Added: Debug log for API call when the Worldline stored card is deleted
- Fixed: Magento order display for transactions created with other WL account
- Fixed: Create Magento order for GooglePay transaction

### 1.1.31
- Fixed: Prevented cart loss after cancelled or declined payments on the Hosted payment page

### 1.1.30
- Added: Deleting a consumer’s stored token from their account now also deletes the token on the payment platform

### 1.1.29
- Updated: Change iDEAL logo and label
- Updated: Branding of Pledg changed to Sofinco

### 1.1.28
- Fix order creation when 3DS exemption configuration is disabled

### 1.1.27
- Improved order creation process when there is an amount discrepancy 

### 1.1.26
- Added: new 3-D Secure exemption flow (preference for no challenge)

### 1.1.25
- Added: Phone number formatter used when sending API requests to use the international format.

### 1.1.24
- Remove Mealvouchers logo from checkout page when using "Hosted Checkout (redirect to Worldline)"
- Version 1.1.23 is skipped to make the Core version equal to the CAWL module version

#### 1.1.22
- Fix: Do not allow usage of decimals in the object cardPaymentMethodSpecificInput.paymentProduct130SpecificInput.threeDSecure.numberOfItems

#### 1.1.21
- Fix issues with amount discrepancy feature

#### 1.1.20
- Added: Possibility to auto-include primary webhooks URL in the payload of payment request, and to configure up to 4 additional endpoints.
- Fix Worldline Block/Info.php not compatible with Magento core Payment/Block/Info.php.

#### 1.1.19
- Improved: Data mapping to flag correctly exemptions requests to 3-D Secure.

#### 1.1.18
- Add new payment method: Pledg

#### 1.1.17
- Remove MealVouchers configuration from hosted checkout
- Fix mobile payment method information not being shown in order details

#### 1.1.16
- Fix print invoice issue
- Update payment brand logos

#### 1.1.15
- Allow order creation on amount discrepancies

#### 1.1.14
- Add quote ID to request payload
- Fix wrong IP address being sent on checkout
- Decrease maximum payment method logos
- Add compatibility with 2.4.8-p2

#### 1.1.13
- Fix issue with sending email

#### 1.1.12
- Fix wrong handling of payment specific information on order page

#### 1.1.11
- Fix comma separated email validation in notification settings

#### 1.1.10
- Fix issue with showing split payment amounts on order details page for Mealvoucher transactions
- Fix issue with showing Mealvoucher in full redirect

#### 1.1.9
- Fix logo issue for CB on checkout page
- Fix PHP >= 8.2 issue with not sending parameter by reference

#### 1.1.8
- Add Mealvoucher payment product
- Add CVCO (Cheque Vacances Connect Online) payment product

#### 1.1.7
- Add compatibility with PHP 8.4
- Update SDK version

#### 1.1.6
- Fixed 3ds exemption default values

#### 1.1.5
- Fixed failed payment log table name

#### 1.1.4
- Update plugin translations

#### 1.1.3
- Added 3DS exemption types to the plugin

#### 1.1.2
- Fixed SQL error on the debug dashboards.

#### 1.1.1
- Updated payment gateway API base URL.

#### 1.1.0
- Fixed validation for HTML template ID configuration. It is no longer required to have extension on HTML templates.
- Fixed issue where items quantities in decimals were not taken into account.
- Improved handling of orders where the total amount does not match the sum of line items amount due to the rounding.

#### 1.0.0
- Initial version.
