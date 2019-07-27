Methods to work with DNS.

<a name="table-of-contents"></a>

- [`async getHosts(domain: string): Hosts`](#async-gethostsdomain-string-hosts)
  * [`Host`](#type-host)
- [`async setHosts(domain: string, hosts: !Array<!HostParams>, opts: !DNSSetOptions): { Domain: string, IsSuccess: boolean }`](#async-sethostsdomain-stringhosts-arrayhostparamsopts-dnssetoptions--domain-string-issuccess-boolean-)
  * [`HostParams`](#type-hostparams)
  * [`DNSSetOptions`](#type-dnssetoptions)

<p align="center"><a href="#table-of-contents">
[[/.documentary/section-breaks/0.svg|width=25]]
</a></p>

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
  <td>The domain or subdomain for which host record is set, e.g., <code>*</code>, <code>＠</code>.</td>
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
{ Domain: 'rqt-example-2019-7-27-23-02-59.com',
  EmailType: 'FWD',
  IsUsingOurDNS: true,
  hosts: 
   [ { HostId: 652515,
       Name: 'www',
       Type: 'CNAME',
       Address: 'parkingpage.namecheap.com.',
       MXPref: 10,
       TTL: 1800,
       AssociatedAppTitle: '',
       FriendlyName: '',
       IsActive: true,
       IsDDNSEnabled: false },
     { HostId: 652516,
       Name: '@',
       Type: 'URL',
       Address: 'http://www.rqt-example-2019-7-27-23-02-59.com?from=@',
       MXPref: 10,
       TTL: 1800,
       AssociatedAppTitle: '',
       FriendlyName: '',
       IsActive: true,
       IsDDNSEnabled: false } ] }
```

<p align="center"><a href="#table-of-contents">
[[/.documentary/section-breaks/1.svg|width=25]]
</a></p>

## `async setHosts(`<br/>&nbsp;&nbsp;`domain: string,`<br/>&nbsp;&nbsp;`hosts: !Array<!HostParams>,`<br/>&nbsp;&nbsp;`opts: !DNSSetOptions,`<br/>`): { Domain: string, IsSuccess: boolean }`

Sets all hosts on the domain to the given array. All hosts will be overridden, and those not present in _hosts_ array will be removed. The example shows how to _update_ hosts.

[](https://www.namecheap.com/support/api/methods/domains-dns/set-hosts/) __<a name="type-hostparams">`HostParams`</a>__: Parameters for the host record when setting DNS.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>HostName*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Sub-domain/hostname to create the record for.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>RecordType*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The type of DNS record: <code>A</code>, <code>AAAA</code>, <code>ALIAS</code>, <code>CAA</code>, <code>CNAME</code>, <code>MX</code>, <code>MXE</code>, <code>NS</code>, <code>TXT</code>, <code>URL</code>, <code>URL301</code>, <code>FRAME</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Address*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The IP or URL information.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">MXPref</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>MX preference for host. Applicable for MX records only.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">TTL</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>1800</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Time to live for all record types.</td>
 </tr>
</table>


__<a name="type-dnssetoptions">`DNSSetOptions`</a>__: Additional options to set DNS records.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>EmailType*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Possible values are MXE, MX, FWD, OX.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Flag*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Is an unsigned integer between 0 and 255. The flag value is an 8-bit number, the most significant bit of which indicates the criticality of understanding of a record by a CA. It's recommended to use '0'.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Tag*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>A non-zero sequence of US-ASCII letters and numbers in lower case. See namecheap API page for more info.</td>
 </tr>
</table>

```js
const { hosts } = await client.dns.getHosts(domain)
hosts.forEach(h => {
  h.HostName = h.Name
  h.RecordType = h.Type
})

const res = await client.dns.setHosts(domain, [...hosts, {
  Address: '192.168.1.0',
  RecordType: 'A',
  HostName: '@',
}])
console.log('Result:', res)

const { hosts: updated } = await client.dns.getHosts(domain)
console.log('Updated: ', updated)
```
```js
Result: { Domain: 'rqt-example-2019-7-27-23-04-05.com',
  IsSuccess: true }
Updated:  [ { HostId: 652519,
    Name: '@',
    Type: 'A',
    Address: '192.168.1.0',
    MXPref: 10,
    TTL: 1800,
    AssociatedAppTitle: '',
    FriendlyName: '',
    IsActive: true,
    IsDDNSEnabled: false },
  { HostId: 652517,
    Name: 'www',
    Type: 'CNAME',
    Address: 'parkingpage.namecheap.com.',
    MXPref: 10,
    TTL: 1800,
    AssociatedAppTitle: '',
    FriendlyName: '',
    IsActive: true,
    IsDDNSEnabled: false },
  { HostId: 652518,
    Name: '@',
    Type: 'URL',
    Address: 'http://www.rqt-example-2019-7-27-23-04-05.com?from=@',
    MXPref: 10,
    TTL: 1800,
    AssociatedAppTitle: '',
    FriendlyName: '',
    IsActive: true,
    IsDDNSEnabled: false } ]
```

