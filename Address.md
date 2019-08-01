Methods to manipulate addresses. In contrast to the NameCheap API, it does not fall under the group `users`.

<a name="table-of-contents"></a>

- [`async getInfo(id: string|number): AddressDetail`](#async-getinfoid-stringnumber-addressdetail)
  * [`AddressDetail`](#type-addressdetail)
- [`async getList(): !Array<!Address>`](#async-getlist-arrayaddress)
  * [`Address`](#type-address)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg|width=25]]
</a></p>





## `async getInfo(`<br/>&nbsp;&nbsp;`id: string|number,`<br/>`): AddressDetail`

Gets information for the requested address ID.

__<a name="type-addressdetail">`AddressDetail`</a>__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>EmailAddress*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Email address of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>FirstName*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>First name of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>LastName*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Last name of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">JobTitle</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Job designation of the user</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">Organization</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Organization of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Address1*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>StreetAddress1 of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">Address2</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>StreetAddress2 of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>City*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>City of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>StateProvince*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>State/Province of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>StateProvinceChoice*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>State/Province choice of the user. Either <code>'S'</code> or <code>'P'</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Zip*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Zip/Postal code of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Country*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Two letter country code of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>Phone*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Phone number in the format <code>+NNN.NNNNNNNNNN</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">PhoneExt</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>PhoneExt of the user.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">Fax</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Fax number in the format <code>+NNN.NNNNNNNNNN</code>.</td>
 </tr>
</table>

_The example shows how to get the details of the default address, which can then be used in a purchase of a domain name._

<table>
<tr><th><a href="../blob/master/example/run/address/get-info.js">Source</a></th><th>Output</th></tr>
<tr><td>

```js
const addresses =
  await nc.address.getList()
const { AddressId: id } =
  addresses
    .find(({ IsDefault }) =>
      IsDefault)
const res =
  await nc.address.getInfo(id)
```
</td>
<td>

```js
{ AddressId: 101235,
  UserName: 'zavr',
  AddressName: 'Planet Express',
  Default_YN: true,
  FirstName: 'John',
  LastName: 'Zoidberg',
  JobTitle: 'Doctor',
  Organization: 'Planet Express',
  Address1: 'Planet Express',
  Address2: '57th Street',
  City: 'New New York',
  StateProvince: 'NY',
  StateProvinceChoice: 'S',
  Zip: '10019',
  Country: 'US',
  Phone: '+1.5417543010',
  PhoneExt: '',
  EmailAddress: 'zoidberg@futurama.bz' }
```
</td></tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg|width=25]]
</a></p>

## `async getList(): !Array<!Address>`

Gets a list of address IDs and address names associated with the user account.

__<a name="type-address">`Address`</a>__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>AddressId*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>A unique integer value that represents the address profile.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>AddressName*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The name of the address profile.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>IsDefault*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether it is a default address.</td>
 </tr>
</table>

_This method does not accept any arguments, and will always return the full list of addresses._

<table>
<tr><th><a href="../blob/master/example/run/address/get-list.js">Source</a></th><th>Output</th></tr>
<tr><td>

```js
await namecheap.address.getList()
```
</td>
<td>

```js
[ { AddressId: 0,
    AddressName: 'Primary Address',
    IsDefault: false },
  { AddressId: 101235,
    AddressName: 'Planet Express',
    IsDefault: true } ]
```
</td></tr>
</table>





