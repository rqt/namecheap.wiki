Methods to check availability, register and retrieve account domains' info.

<a name="table-of-contents"></a>

- [`async create(options: Create): RegistrationResult`](#async-createoptions-create-registrationresult)
  * [`Create`](#type-create)
  * [`PremiumInfo`](#type-premiuminfo)
  * [`RegistrationResult`](#type-registrationresult)
- [`async check(options: string|Check): DomainCheck[]`](#async-checkoptions-stringcheck-domaincheck)
  * [`Check`](#type-check)
  * [`DomainCheck`](#type-domaincheck)
- [`async getInfo(options: string|GetInfo): DomainInfo`](#async-getinfooptions-stringgetinfo-domaininfo)
  * [`GetInfo`](#type-getinfo)
  * [`DomainInfo`](#type-domaininfo)
  * [<code>DomainDetails</code>](#type-domaindetails)
  * [`LockDetails`](#type-lockdetails)
  * [<code>Whoisguard</code>](#type-whoisguard)
  * [<code>EmailDetails</code>](#type-emaildetails)
  * [<code>PremiumDnsSubscription</code>](#type-premiumdnssubscription)
  * [<code>DnsDetails</code>](#type-dnsdetails)
  * [<code>ModificationRights</code>](#type-modificationrights)
- [`async getList(options?: GetList): { domains, TotalItems, CurrentPage, PageSize }`](#async-getlistoptions-getlist--domains-totalitems-currentpage-pagesize-)
  * [`GetList`](#type-getlist)
  * [`Domain`](#type-domain)

<p align="center"><a href="#table-of-contents">
[[/.documentary/section-breaks/0.svg|width=25]]
</a></p>

## `async create(`<br/>&nbsp;&nbsp;`options: Create,`<br/>`): RegistrationResult`

Register a domain.

__<a name="type-create">`Create`</a>__: Options to register a domain. https://www.namecheap.com/support/api/methods/domains/create.aspx
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>domain*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The domain name to register.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">years</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>1</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The number of years to register.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">promo</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Promotional (coupon) code for the domain. Check https://www.namecheap.com/promos/coupons/ for this month's offers.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">nameservers</td>
  <td><em>!Array&lt;string&gt;</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The comma-separated list of custom nameservers to be associated with the domain name.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">whois</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Adds free WhoisGuard for the domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>address*</strong></td>
  <td><em><a href="Address#type-addressdetail">!AddressDetail</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>A single address to use for <code>Registrant</code>, <code>Tech</code>, <code>Admin</code>, and <code>AuxBilling</code>. Saved addresses can be found out with <code>namecheap.address.getList</code> and <code>namecheap.address.getInfo</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">billingAddress</td>
  <td><em><a href="Address#type-addressdetail">!AddressDetail</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>An address to use for <code>AuxBilling</code> address details.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">registrantAddress</td>
  <td><em><a href="Address#type-addressdetail">!AddressDetail</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>An address to use for <code>Registrant</code> address details.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">techAddress</td>
  <td><em><a href="Address#type-addressdetail">!AddressDetail</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>An address to use for <code>Tech</code> address details.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">adminAddress</td>
  <td><em><a href="Address#type-addressdetail">!AddressDetail</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>An address to use for <code>Admin</code> address details.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">premium</td>
  <td><em><a href="#type-premiuminfo" title="Information about a premium domain.">!PremiumInfo</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Information about a premium domain.</td>
 </tr>
</table>


__<a name="type-premiuminfo">`PremiumInfo`</a>__: Information about a premium domain.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>IsPremiumName*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the domain name is premium.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>PremiumRegistrationPrice*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The registration price for the premium domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">EapFee</td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The purchase fee for the premium domain during Early Access Program (EAP).</td>
 </tr>
</table>


__<a name="type-registrationresult">`RegistrationResult`</a>__: Registered domain information.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>ChargedAmount*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Total amount charged for registration.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Domain*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Domain name that you are trying to register.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>DomainID*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Unique integer value that represents the domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>NonRealTimeDomain*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the domain registration is instant (real-time) or not.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>OrderID*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Unique integer value that represents the order.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Registered*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the domain was registered.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>TransactionID*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Unique integer value that represents the transaction.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>WhoisguardEnable*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether WhoisGuard protection is enabled for the domain.</td>
 </tr>
</table>

```js
/**
 * @param {string} domain The domain to register.
 * @param {NameCheap} client
 */
const Create = async (domain, client) => {
  // Find the default address.
  const ad = await client.address.getList()
  const { AddressId } = ad.find(({ IsDefault }) => IsDefault)
  const address = await client.address.getInfo(AddressId)

  // Register a domain.
  const res = await client.domains.create({
    domain,
    address,
  })
  return res
}
```
```js
{ Domain: 'rqt-example-2019-7-31-00-41-51.com',
  Registered: true,
  ChargedAmount: '9.0600',
  DomainID: 429215,
  OrderID: 1548540,
  TransactionID: 2118751,
  WhoisguardEnable: true,
  FreePositiveSSL: false,
  NonRealTimeDomain: false }
```

<p align="center"><a href="#table-of-contents">
[[/.documentary/section-breaks/1.svg|width=25]]
</a></p>

## `async check(`<br/>&nbsp;&nbsp;`options: string|Check,`<br/>`): DomainCheck[]`

Check a domain or domains for availability.

__<a name="type-check">`Check`</a>__: Options to check a domain or domains. https://www.namecheap.com/support/api/methods/domains/check.aspx
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">domain</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The domain check.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">domains</td>
  <td><em>!Array&lt;string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The domains to check.</td>
 </tr>
</table>


__<a name="type-domaincheck">`DomainCheck`</a>__: The result of the check.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>Domain*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The domain name for which you wish to check availability.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Available*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the domain name is available for registration.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsPremiumName*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the domain name is premium.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>PremiumRegistrationPrice*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The registration price for the premium domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>PremiumRenewalPrice*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The renewal price for the premium domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>PremiumRestorePrice*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The restore price for the premium domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>PremiumTransferPrice*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The transfer price for the premium domain.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>EapFee*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Purchase fee for the premium domain during Early Access Program (EAP)*.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IcannFee*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Fee charged by ICANN.</td>
 </tr>
</table>

```js
/**
 * @param {string} domain The domain to check.
 * @param {NameCheap} client
 */
const Check = async (domain, client) => {
  // Check a domain with options (returned in an array).
  await client.domains.check({
    domain,
  })

  // Check a domain with string (returned in an array).
  await client.domains.check(domain)

  // Check multiple domains.
  const array = await client.domains.check({
    domains: [
      domain,
      domain.replace('.com', '.net'),
    ],
  })

  return array
}
```
```js
[ { Domain: 'example.com',
    Available: false,
    ErrorNo: 0,
    Description: '',
    IsPremiumName: false,
    PremiumRegistrationPrice: 0,
    PremiumRenewalPrice: 0,
    PremiumRestorePrice: 0,
    PremiumTransferPrice: 0,
    IcannFee: 0,
    EapFee: '0.0' },
  { Domain: 'example.net',
    Available: false,
    ErrorNo: 0,
    Description: '',
    IsPremiumName: false,
    PremiumRegistrationPrice: 0,
    PremiumRenewalPrice: 0,
    PremiumRestorePrice: 0,
    PremiumTransferPrice: 0,
    IcannFee: 0,
    EapFee: '0.0' } ]
```

<p align="center"><a href="#table-of-contents">
[[/.documentary/section-breaks/2.svg|width=25]]
</a></p>

## `async getInfo(`<br/>&nbsp;&nbsp;`options: string|GetInfo,`<br/>`): DomainInfo`

Returns information about the requested domain.

__<a name="type-getinfo">`GetInfo`</a>__: Options to get info about a domain. https://www.namecheap.com/support/api/methods/domains/get-info.aspx
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>domain*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The domain to get info about.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">host</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The hosted domain name for which domain information needs to be requested.</td>
 </tr>
</table>


__<a name="type-domaininfo">`DomainInfo`</a>__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>DomainName*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Domain name for which the information was requested, e.g., <code>example.com</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>OwnerName*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>User account under which the domain is registered, e.g., <code>rqt</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ID*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Unique integer value that represents the domain,e.g., <code>314928</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsOwner*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the API user is the owner of the domain, e.g., <code>true</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsPremium*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates whether the domain name is premium, e.g., <code>false</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Status*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Indicates the status of the domain, e.g., <code>Ok</code>.
Possible values: <code>Ok</code>, <code>Locked</code>, <code>Expired</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>DomainDetails*</strong></td>
  <td><em><a href="#type-domaindetails">DomainDetails</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>LockDetails*</strong></td>
  <td><em><a href="#type-lockdetails">LockDetails</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Whoisguard*</strong></td>
  <td><em><a href="#type-whoisguard">Whoisguard</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>PremiumDnsSubscription*</strong></td>
  <td><em><a href="#type-premiumdnssubscription">PremiumDnsSubscription</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>DnsDetails*</strong></td>
  <td><em><a href="#type-dnsdetails">DnsDetails</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Modificationrights*</strong></td>
  <td><em><a href="#type-modificationrights">ModificationRights</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
</table>


<details>
 <summary><strong><a name="type-domaindetails"><code>DomainDetails</code></a></strong></summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>CreatedDate*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>06/06/2018</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ExpiredDate*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>06/06/2019</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>NumYears*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>1</td>
 </tr>
</table>
</details>


`Object` __<a name="type-lockdetails">`LockDetails`</a>__



<details>
 <summary><strong><a name="type-whoisguard"><code>Whoisguard</code></a></strong></summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>Enabled*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>true</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ID*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>264991</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ExpiredDate*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>06/06/2019</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>EmailDetails*</strong></td>
  <td><em><a href="#type-emaildetails">EmailDetails</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
</table>
</details>


<details>
 <summary><strong><a name="type-emaildetails"><code>EmailDetails</code></a></strong></summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>AutoEmailChangeFrequencyDays*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>0</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ForwardedTo*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>example＠adc.sh</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>LastAutoEmailChangeDate*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>WhoisGuardEmail*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>43b596ee817f451f98eab1d848a4051a.protect＠whoisguard.com</code></td>
 </tr>
</table>
</details>


<details>
 <summary><strong><a name="type-premiumdnssubscription"><code>PremiumDnsSubscription</code></a></strong></summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>CreatedDate*</strong></td>
  <td><em>Date</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ExpirationDate*</strong></td>
  <td><em>Date</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsActive*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>SubscriptionId*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>-1</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>UseAutoRenew*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
</table>
</details>


<details>
 <summary><strong><a name="type-dnsdetails"><code>DnsDetails</code></a></strong></summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>DynamicDNSStatus*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>EmailType*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>FWD</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>HostCount*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>2</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsFailover*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsUsingOurDNS*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>true</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Nameserver*</strong></td>
  <td><em>!Array&lt;string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>[dns1.registrar-servers.com, dns2.registrar-servers.com]</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ProviderType*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>CUSTOM</code> or <code>FREE</code>.</td>
 </tr>
</table>
</details>


<details>
 <summary><strong><a name="type-modificationrights"><code>ModificationRights</code></a></strong></summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>All*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>true</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">hosts</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
</table>
</details>

```js
/**
 * @param {string} domain The domain to get info about.
 * @param {NameCheap} client
 */
const GetInfo = async (domain, client) => {
  // Info with options.
  await client.domains.getInfo({ domain })

  // Simplified info with a string.
  const res = await client.domains.getInfo(domain)
  return res
}
```
```js
{ Status: 'Ok',
  ID: 429217,
  DomainName: 'rqt-example-2019-7-31-00-44-48.com',
  OwnerName: 'zavr',
  IsOwner: true,
  IsPremium: false,
  DomainDetails: 
   { CreatedDate: '07/30/2019',
     ExpiredDate: '07/30/2020',
     NumYears: 0 },
  Whoisguard: 
   { Enabled: 'True',
     ID: 351742,
     ExpiredDate: '07/30/2020',
     EmailDetails: 
      { WhoisGuardEmail: '884fd91762ef47b3adcd3391cd0f001a.protect@whoisguard.com',
        ForwardedTo: 'zoidberg@futurama.bz',
        LastAutoEmailChangeDate: '',
        AutoEmailChangeFrequencyDays: 3 } },
  PremiumDnsSubscription: 
   { UseAutoRenew: false,
     SubscriptionId: -1,
     CreatedDate: 0000-12-31T21:00:00.000Z,
     ExpirationDate: 0000-12-31T21:00:00.000Z,
     IsActive: false },
  DnsDetails: 
   { ProviderType: 'FREE',
     IsUsingOurDNS: true,
     HostCount: 2,
     EmailType: 'FWD',
     DynamicDNSStatus: false,
     IsFailover: false,
     Nameserver: [ 'dns1.registrar-servers.com', 'dns2.registrar-servers.com' ] },
  Modificationrights: { All: true } }
```

<p align="center"><a href="#table-of-contents">
[[/.documentary/section-breaks/3.svg|width=25]]
</a></p>

## `async getList(`<br/>&nbsp;&nbsp;`options?: GetList,`<br/>`): { domains, TotalItems, CurrentPage, PageSize }`

Returns a list of domains for the particular user.

__<a name="type-getlist">`GetList`</a>__: Options to get a list of domains. https://www.namecheap.com/support/api/methods/domains/get-list.aspx
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">type</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>ALL</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The type of domains. Accepted values: <code>ALL</code>, <code>EXPIRING</code>, <code>EXPIRED</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">filter</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The keyword to look for in the domain list.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">page</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>1</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The page to return.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">pageSize</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>20</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The number of domains to be listed on a page. Minimum value is 10, and maximum value is 100.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">sort</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>create</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The field by which to sort domains. If not given, the domains are sorted in descending order by their creation date. One of: <code>name</code>, <code>expire</code>, create`.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">desc</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether to sort in descending order.</td>
 </tr>
</table>


__<a name="type-domain">`Domain`</a>__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>AutoRenew*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Created*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>07/23/2018</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Expires*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>07/23/2019</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ID*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>314928</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsExpired*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsLocked*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsOurDNS*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>true</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsPremium*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>false</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Name*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>domain.app</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>User*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>user</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>WhoisGuard*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>ENABLED</code></td>
 </tr>
</table>

```js
/**
 * @param {string} domain The domain to filter by.
 * @param {NameCheap} client
 */
const GetList = async (domain, client) => {
  const res = await client.domains.getList({
    filter: domain,
  })
  return res
}
```
```js
{ domains: 
   [ { ID: 429218,
       Name: 'rqt-example-2019-7-31-00-45-56.com',
       User: 'zavr',
       Created: '07/30/2019',
       Expires: '07/30/2020',
       IsExpired: false,
       IsLocked: false,
       AutoRenew: false,
       WhoisGuard: 'ENABLED',
       IsPremium: false,
       IsOurDNS: true } ],
  TotalItems: 1,
  CurrentPage: 1,
  PageSize: 20 }
```