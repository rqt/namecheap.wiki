Methods related to the user and allowing to fetch the price for a given user, since after a number of purchases, the price can decrease.

<a name="table-of-contents"></a>

- [`async getPricing(options: GetPricing): Pricing`](#async-getpricingoptions-getpricing-pricing)
  * [`GetPricing`](#type-getpricing)
  * [`Pricing`](#type-pricing)
  * [`Product`](#type-product)
  * [`Price`](#type-price)
  * [`DomainPricing`](#type-domainpricing)
  * [`SSLPricing`](#type-sslpricing)
  * [`SSLPurchase`](#type-sslpurchase)
  * [`SSLRenew`](#type-sslrenew)
  * [`WhoisPricing`](#type-whoispricing)
  * [`WhoisPurchase`](#type-whoispurchase)
  * [`WhoisRenew`](#type-whoisrenew)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg|width=25]]
</a></p>

## `async getPricing(`<br/>&nbsp;&nbsp;`options: GetPricing,`<br/>`): Pricing`

Returns pricing information for a requested product type.

__<a name="type-getpricing">`GetPricing`</a>__: Options to get pricing info. https://www.namecheap.com/support/api/methods/users/get-pricing.aspx

|   Name    |      Type       |                                                 Description                                                  |
| --------- | --------------- | ------------------------------------------------------------------------------------------------------------ |
| __type*__ | <em>string</em> | Product Type to get pricing information.<br/>One of `DOMAIN`, `SSLCERTIFICATE`, `WHOISGUARD`.                |
| category  | <em>string</em> | Specific category within a product type, e.g., `DOMAINS`, `COMODO`, `WHOISGUARD`.                            |
| promoCode | <em>string</em> | Promotional (coupon) code for the user.                                                                      |
| action    | <em>string</em> | Specific action within a product type.<br/>One of `REGISTER`, `PURCHASE`, `RENEW`, `REACTIVATE`, `TRANSFER`. |
| product   | <em>string</em> | The name of the product within a product type, e.g., `COM`, `INSTANTSSL`, `WHOISGUARD-PROTECT-ONE`.          |

The returned object will contain data according to requested types, categories, actions and products.

```js
/**
 * @param {NameCheap} client
 */
const GetPricing = async (client, options = {
  type: 'DOMAIN',
  action: 'REGISTER',
  product: 'COM',
}) => {
  const res = await client.users.getPricing(options)
  return res
}
```

__<a name="type-pricing">`Pricing`</a>__: The pricing information returned as an object. The data is split into 3 types: `Domain`, `SSL` and `Whois`.

|      Name       |                                                                   Type                                                                   |           Description           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| __domains*__    | <em><a href="#type-domainpricing" title="The pricing of domains as an object, where the requested zone is a key.">DomainPricing</a></em> | The pricing of domains.         |
| __ssl*__        | <em><a href="#type-sslpricing" title="The pricing of certificates.">SSLPricing</a></em>                                                  | The pricing of certificates.    |
| __whoisguard*__ | <em><a href="#type-whoispricing" title="The pricing of the Whois Guard.">WhoisPricing</a></em>                                           | The pricing of the Whois Guard. |

<code>!Array&lt;<a href="#type-price" title="Price data for a product accoding to the duration of an action.">!Price</a>&gt;</code> __<a name="type-product">`Product`</a>__: A product consists of an array of prices for different durations.

__<a name="type-price">`Price`</a>__: Price data for a product accoding to the duration of an action.

|           Name            |      Type       |                                                   Description                                                    |
| ------------------------- | --------------- | ---------------------------------------------------------------------------------------------------------------- |
| __Duration*__             | <em>number</em> | The duration of the product, e.g., `1`.                                                                          |
| __DurationType*__         | <em>string</em> | The duration type of the product, e.g., `YEAR`.                                                                  |
| __Price*__                | <em>string</em> | Indicates Final price (it can be from regular, userprice, special price,promo price, tier price), e.g., `20.88`. |
| __PricingType*__          | <em>string</em> | Either `MULTIPLE` or `ABSOULTE`.                                                                                 |
| AdditionalCost            | <em>string</em> | Any additional costs, such as ICANN fee for a domain registration, e.g., `0.18`.                                 |
| __RegularPrice*__         | <em>string</em> | Indicates regular price, e.g., `39.00`.                                                                          |
| __RegularPriceType*__     | <em>string</em> | Either `MULTIPLE` or `ABSOULTE`.                                                                                 |
| RegularAdditionalCost     | <em>string</em> | Any additional costs, such as ICANN fee for a domain registration, e.g., `0.18`.                                 |
| RegularAdditionalCostType | <em>string</em> | Either `MULTIPLE` or `ABSOULTE`.                                                                                 |
| __YourPrice*__            | <em>string</em> | The user’s price for the product, e.g., `20.88`.                                                                 |
| __YourPriceType*__        | <em>string</em> | Either `MULTIPLE` or `ABSOULTE`.                                                                                 |
| YourAdditonalCost         | <em>string</em> | Any additional costs, such as ICANN fee for a domain registration, e.g., `0.18`.                                 |
| YourAdditonalCostType     | <em>string</em> | Either `MULTIPLE` or `ABSOULTE`.                                                                                 |
| __PromotionPrice*__       | <em>string</em> | Price with coupon enabled.                                                                                       |
| __Currency*__             | <em>string</em> | Currency in which the price is listed, e.g., `USD`.                                                              |

__<a name="type-domainpricing">`DomainPricing`</a>__: The pricing of domains as an object, where the requested zone is a key.

|      Name       |                                                                     Type                                                                     |            Description             |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| __register*__   | <em>Object&lt;string, <a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a>&gt;</em> | The pricing to register domains.   |
| __renew*__      | <em>Object&lt;string, <a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a>&gt;</em> | The pricing to renew domains.      |
| __reactivate*__ | <em>Object&lt;string, <a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a>&gt;</em> | The pricing to reactivate domains. |
| __transfer*__   | <em>Object&lt;string, <a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a>&gt;</em> | The pricing to transfer domains.   |

__<a name="type-sslpricing">`SSLPricing`</a>__: The pricing of certificates.

|     Name      |                                                Type                                                |              Description              |
| ------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------- |
| __purchase*__ | <em><a href="#type-sslpurchase" title="The pricing to purchase certificates.">SSLPurchase</a></em> | The pricing to purchase certificates. |
| __renew*__    | <em><a href="#type-sslrenew" title="The pricing to renew certificates.">SSLRenew</a></em>          | The pricing to renew certificates.    |

<details>
<summary>Show SSL Product Pricing</summary>

__<a name="type-sslpurchase">`SSLPurchase`</a>__: The pricing to purchase certificates.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>instantssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>InstantSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/instantssl.aspx. 1-year purchase: <code>20.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivessl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PositiveSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/positivessl.aspx. 1-year purchase: <code>8.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivesslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PositiveSSL Wildcard</em> https://www.namecheap.com/security/ssl-certificates/comodo/positivessl-wildcard.aspx. 1-year purchase: <code>76.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>premiumssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PremiumSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/premiumssl.aspx. 1-year purchase: <code>79.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>quicksslPremium*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>56.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>rapidssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>10.95 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>rapidsslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>148.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSite*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>285.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSitePro*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>675.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteProWithEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>961.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteWithEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>666.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessid*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>98.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>389.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWithEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>179.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>premiumsslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PremiumSSL Wildcard</em> https://www.namecheap.com/security/ssl-certificates/comodo/premiumssl-wildcard.aspx. 1-year purchase: <code>169.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>essentialssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EssentialSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/essentialssl.aspx. 1-year purchase: <code>18.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>essentialsslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EssentialSSL Wildcard</em> https://www.namecheap.com/security/ssl-certificates/comodo/essentialssl-wildcard.aspx. 1-year purchase: <code>74.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>evSsl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EV SSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/ev.aspx. 1-year purchase: <code>78.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>instantsslPro*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>InstantSSL Pro</em> https://www.namecheap.com/security/ssl-certificates/comodo/instantssl-pro.aspx. 1-year purchase: <code>38.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ssl123*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>39.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sslWebServer*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>88.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sslWebserverEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>163.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodossl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>35.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>170.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslMultiDomainSsl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>Multi-Domain SSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/multi-domain-ssl.aspx. 1-year purchase: <code>89.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslMultiDomainSslMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslEvMultiDomainSsl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EV Multi-Domain SSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/ev-multi-domain-ssl.aspx. 1-year purchase: <code>168.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslEvMultiDomainSslMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivesslMultiDomain*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PositiveSSL Multi-Domain</em> https://www.namecheap.com/security/ssl-certificates/comodo/positivessl-multi-domain.aspx. 1-year purchase: <code>29.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivesslMultiDomainMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidMultiDomain*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>179.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidMultiDomainMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWithEvMultiDomain*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>237.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWithEvMultiDomainMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>unifiedCommunications*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>Unified Communications</em> https://www.namecheap.com/security/ssl-certificates/comodo/unified-communications.aspx. 1-year purchase: <code>89.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>unifiedCommunicationsMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>quicksslPremiumMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteProMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteProWithEvMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteWithEvMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sgcSuperCertsMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sslWebServerMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sslWebserverEvMoresans*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
</table>


__<a name="type-sslrenew">`SSLRenew`</a>__: The pricing to renew certificates.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>instantssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>InstantSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/instantssl.aspx. 1-year renewal: <code>31.98 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivessl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PositiveSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/positivessl.aspx. 1-year renewal: <code>7.28 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivesslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PositiveSSL Wildcard</em> https://www.namecheap.com/security/ssl-certificates/comodo/positivessl-wildcard.aspx. 1-year renewal: <code>77.08 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>premiumssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PremiumSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/premiumssl.aspx. 1-year renewal: <code>64.78 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>quicksslPremium*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>46.64 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>rapidssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>8.98 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>rapidsslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>122.08 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSite*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>234.42 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSitePro*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>554.22 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteProWithEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>788.74 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secureSiteWithEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>546.84 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessid*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>80.36 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>318.98 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWithEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>146.78 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ssl123*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>31.98 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sslWebServer*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>72.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>sslWebserverEv*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>134.38 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>essentialssl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EssentialSSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/essentialssl.aspx. 1-year renewal: <code>18.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>essentialsslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EssentialSSL Wildcard</em> https://www.namecheap.com/security/ssl-certificates/comodo/essentialssl-wildcard.aspx. 1-year renewal: <code>74.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>evSsl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EV SSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/ev.aspx. 1-year renewal: <code>118.90 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>instantsslPro*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>InstantSSL Pro</em> https://www.namecheap.com/security/ssl-certificates/comodo/instantssl-pro.aspx. 1-year renewal: <code>48.38 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>premiumsslWildcard*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PremiumSSL Wildcard</em> https://www.namecheap.com/security/ssl-certificates/comodo/premiumssl-wildcard.aspx. 1-year renewal: <code>138.58 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodossl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>28.70 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslMultiDomainSsl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>Multi-Domain SSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/multi-domain-ssl.aspx. 1-year renewal: <code>73.70 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>comodosslEvMultiDomainSsl*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>EV Multi-Domain SSL</em> https://www.namecheap.com/security/ssl-certificates/comodo/ev-multi-domain-ssl.aspx. 1-year renewal: <code>203.26 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>positivesslMultiDomain*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>PositiveSSL Multi-Domain</em> https://www.namecheap.com/security/ssl-certificates/comodo/positivessl-multi-domain.aspx. 1-year renewal: <code>24.50 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidMultiDomain*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>147.50 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>trueBusinessidWithEvMultiDomain*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>195.06 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>unifiedCommunications*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><em>Unified Communications</em> https://www.namecheap.com/security/ssl-certificates/comodo/unified-communications.aspx. 1-year renewal: <code>73.70 USD</code></td>
 </tr>
</table>
</details>
<br/>

__<a name="type-whoispricing">`WhoisPricing`</a>__: The pricing of the Whois Guard.

|     Name      |                                                  Type                                                  |              Description              |
| ------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| __purchase*__ | <em><a href="#type-whoispurchase" title="The pricing to purchase WHOIS guards.">WhoisPurchase</a></em> | The pricing to purchase WHOIS guards. |
| __renew*__    | <em><a href="#type-whoisrenew" title="The pricing to renew WHOIS guards.">WhoisRenew</a></em>          | The pricing to renew WHOIS guards.    |

<details>
<summary>Show Whois Product Pricing</summary>

__<a name="type-whoispurchase">`WhoisPurchase`</a>__: The pricing to purchase WHOIS guards.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>whoisguard5Pack*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>7.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>whoisguardDualPack*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>4.88 USD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>whoisguardProtectOne*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year purchase: <code>0.00 USD</code></td>
 </tr>
</table>


__<a name="type-whoisrenew">`WhoisRenew`</a>__: The pricing to renew WHOIS guards.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>whoisguardProtectOne*</strong></td>
  <td><em><a href="#type-product" title="A product consists of an array of prices for different durations.">Product</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1-year renewal: <code>0.00 USD</code></td>
 </tr>
</table>
</details>
<br/>

<details>
<summary>Show Example COM Domain Registration Pricing Output</summary>

```json5
{
  "domains": {
    "register": {
      "com": [
        {
          "Duration": 1,
          "DurationType": "YEAR",
          "Price": "8.88",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.98",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "8.88",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 2,
          "DurationType": "YEAR",
          "Price": "10.88",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.88",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.88",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 3,
          "DurationType": "YEAR",
          "Price": "10.78",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.78",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.78",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 4,
          "DurationType": "YEAR",
          "Price": "10.68",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.68",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.68",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 5,
          "DurationType": "YEAR",
          "Price": "10.58",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.58",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.58",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 6,
          "DurationType": "YEAR",
          "Price": "10.58",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.58",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.58",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 7,
          "DurationType": "YEAR",
          "Price": "10.58",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.58",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.58",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 8,
          "DurationType": "YEAR",
          "Price": "10.58",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.58",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.58",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 9,
          "DurationType": "YEAR",
          "Price": "10.58",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.58",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.58",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        },
        {
          "Duration": 10,
          "DurationType": "YEAR",
          "Price": "10.58",
          "PricingType": "MULTIPLE",
          "AdditionalCost": "0.18",
          "RegularPrice": "10.58",
          "RegularPriceType": "MULTIPLE",
          "RegularAdditionalCost": "0.18",
          "RegularAdditionalCostType": "MULTIPLE",
          "YourPrice": "10.58",
          "YourPriceType": "MULTIPLE",
          "YourAdditonalCost": "0.18",
          "YourAdditonalCostType": "MULTIPLE",
          "PromotionPrice": "0.0",
          "Currency": "USD"
        }
      ]
    }
  }
}
```
</details>

[Show Example SSL Purchase Pricing Output](https://github.com/rqt/namecheap/blob/master/doc/ssl-pricing.md)

