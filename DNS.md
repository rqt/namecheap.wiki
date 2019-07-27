Methods to work with DNS.

- [`async getHosts(domain: string): Hosts`](#async-gethostsdomain-string-hosts)
  * [`Host`](#type-host)

<p align="center"><a href="#table-of-contents"><img src="/.documentary/section-breaks/0.svg?sanitize=true" width="25"></a></p>

## `async getHosts(`<br/>&nbsp;&nbsp;`domain: string,`<br/>`): Hosts`

Returns the information about the hosts.

**`Hosts`**: `{ hosts: Host[], Domain: string, EmailType: string, IsUsingOurDNS: boolean }`

__<a name="type-host">`Host`</a>__: The information about the host.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>HostId*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>UniqueID of the host records, e.g., <code>151362331</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Name*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The domain or subdomain for which host record is set, e.g., <code>*</code>, <code>@</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Type*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The type of host record that is set, e.g., <code>A</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Address*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The value that is set for the host record (IP address for A record, URL for URL redirects, etc.), e.g., <code>10.28.121.54</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>MXPref*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>MXPreference number, e.g., <code>10</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>TTL*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>TTL value for the host record, e.g., <code>1799</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsDDNSEnabled*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>false</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsActive*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>true</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>FriendlyName*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>""</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>AssociatedAppTitle*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>""</td>
 </tr>
</table>

```js
/**
 * @param {string} domain The domain to get hosts for.
 * @param {NameCheap} client
 */
const GetHosts = async (domain, client) => {
  const res = await client.dns.getHosts(domain)
  return res
}
```
```js
{ Domain: 'rqt-example-2019-7-27-17-13-20.com',
  EmailType: 'FWD',
  IsUsingOurDNS: true,
  hosts: 
   [ { HostId: 652454,
       Name: 'www',
       Type: 'CNAME',
       Address: 'parkingpage.namecheap.com.',
       MXPref: 10,
       TTL: 1800,
       AssociatedAppTitle: true,
       FriendlyName: true,
       IsActive: true,
       IsDDNSEnabled: false },
     { HostId: 652455,
       Name: '@',
       Type: 'URL',
       Address: 'http://www.rqt-example-2019-7-27-17-13-20.com?from=@',
       MXPref: 10,
       TTL: 1800,
       AssociatedAppTitle: true,
       FriendlyName: true,
       IsActive: true,
       IsDDNSEnabled: false } ] }
```

<p align="center"><a href="#table-of-contents"><img src="/.documentary/section-breaks/1.svg?sanitize=true" width="25"></a></p>

<p align="center"><a href="#table-of-contents"><img src="/.documentary/section-breaks/2.svg?sanitize=true"></a></p>

<kbd><a href="/">Back To Readme</a></kbd>

<p align="center"><a href="#table-of-contents"><img src="/.documentary/section-breaks/-1.svg?sanitize=true"></a></p>