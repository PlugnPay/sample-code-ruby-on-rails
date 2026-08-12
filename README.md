# sample-code-ruby-on-rails
Ruby / Ruby on Rails API (3rd party / Remote Client)

**************************************************************************
** This code is NOT officially supported by Plug 'n Pay Technologies Inc. **
**************************************************************************

This repository does **not** vendor the library. It points to the community
[VenueDriver/ruby-plugnpay](https://github.com/VenueDriver/ruby-plugnpay)
gem — a Ruby client for PlugnPay payment authorizations (Remote Client /
`pnpremote.cgi`). The gem uses HTTParty and can be used from Rails apps or
standalone Ruby programs.

The library was originally written by Ryan Porter (VenueDriver.com) and
released on GitHub under the MIT License. It is a community project, not a
PlugnPay product. As of its initial release it implemented authorization
(`auth`) mode; refer to the gem project for what it supports today.

You will need to understand the Remote Client Specification documentation
in order to use this module. It is located in the Documentation/FAQ section
of the admin area.

## Requirements

* Ruby (and optionally Ruby on Rails)
* The [ruby-plugnpay](https://github.com/VenueDriver/ruby-plugnpay) gem /
  plugin and its dependencies (notably HTTParty)
* HTTPS outbound access to `https://pay1.plugnpay.com/payment/pnpremote.cgi`
* A live PlugnPay gateway account
* Your account's **Remote Client Password** (sent as `publisher-password`,
  next to `publisher-name` in the request)

## Installation

1. Install the gem/plugin from
   [VenueDriver/ruby-plugnpay](https://github.com/VenueDriver/ruby-plugnpay)
   (see that project's README for current install steps; older docs used
   `script/plugin install`).
2. Configure your PlugnPay gateway credentials (`publisher-name`, and
   `publisher-password` for the Remote Client Password). Do not leave
   sample placeholders in production.
3. Follow the usage examples and unit tests in that project.

## Usage

The gem exposes `PlugNPay::Service` for authorizations. Example from the
upstream README:

```ruby
response = PlugNPay::Service.new(
  'publisher-name' => publisher_name
).authorize(
  'card-number' => '4111111111111111',
  'card-name'   => 'cardtest',
  'card-amount' => '1.00',
  'card-exp'    => '12/30'
)
puts "Your order ID is: " + response['orderID']
```

Required / common fields:

* `publisher-name` — your PlugnPay gateway account username
* `publisher-password` — your Remote Client Password (same place/manner as
  `publisher-name`)
* `publisher-email` — contact email for the transaction
* `card-name`, `card-number`, `card-exp`, `card-amount`, and other Remote
  Client fields as needed

Check the gateway response (for example `FinalStatus`: `success`,
`badcard`, `fraud`, `problem`). The upstream project also has `doc/` and
`test/` with further examples.

New integrations that do not need this gem can POST Remote Client fields
directly to `pnpremote.cgi` with any current HTTPS client library.

### Troubleshooting

| Message / symptom | Cause |
| --- | --- |
| Gem / plugin not found | Install path or Gemfile does not reference ruby-plugnpay |
| HTTParty / SSL errors | Missing dependency or CA certs; cannot reach `pay1.plugnpay.com` |
| Blank / missing auth fields | Missing `publisher-name` or `publisher-password` |
| Unexpected mode errors | Mode not implemented by the gem, or server IP not registered for non-`auth` modes |

Common problems: see the API FAQ in Merchant Admin.

## Repository layout

```
sample-code-ruby-on-rails/
  README.md    # this file (pointer to the 3rd-party ruby-plugnpay gem)
```

The gem itself is not stored here. Get it from
[VenueDriver/ruby-plugnpay](https://github.com/VenueDriver/ruby-plugnpay).

## Support

Provided AS IS. This 3rd-party library is not supported by PlugnPay.
Limited technical support for the Remote API itself may be available via
PlugnPay's Online Helpdesk after checking this README and the API FAQ.
See [PlugnPay docs](https://docs.plugnpay.com/) and the Remote Client
Specification in Merchant Admin for field details.

For issues with the `ruby-plugnpay` gem, use that project's GitHub page —
not PlugnPay support.

Customized versions of this sample are not supported.
