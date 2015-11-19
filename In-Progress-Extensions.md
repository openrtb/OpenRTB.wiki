The intention here is to describe extensions in active use by one or more exchanges, such that the community can propose and implement semi-standardized changes before they are ratified in the spec.

For each element, please include sponsoring companies and example syntax.

### Third Party User Identity

Sponsor: Rubicon Project

The goal is to support third party identity providers such as [Digitru.st](http://www.digitru.st/) as well as publisher-provided identities.

Request Changes

<table>
 <tr>
  <th>Identities Object</th>
  <th>Type</th>
  <th>Example values</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>user.ext.identities</td>
  <td>Array</td>
  <td>[]</td>
  <td>An array of user identity objects.</td>
 </tr>
 <tr>
  <td>user.ext.identities.name</td>
  <td>String</td>
  <td>digitru.st, adtruth.com</td>
  <td>The name field provides a top-level domain for the entity responsible for this ID</td>
 </tr>
 <tr>
  <td>user.ext.identities.value</td>
  <td>String</td>
  <td>1c7f11fa5d3129fa</td>
  <td>A unique user identifier provided by the named entity</td>
 </tr>
</table>

Example Request

```
{
 "user":{
  "ext":{
   "identities":[
    {
     "name":"digitru.st",
     "value":"1c7f11fa5d3129fa"
    }
   ]
  }
 }
}
```

### CA Senate Bill 568: Privacy: Internet: minors

Sponsor: Rubicon Project

The goal is to support [California Senate Bill No. 568](http://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=201320140SB568).

Request Changes

<table>
 <tr>
  <th>Regulations Object</th>
  <th>Type</th>
  <th>Example values</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>regs.ext.s22580</td>
  <td>Integer</td>
  <td>0, 1</td>
  <td>A value of 1 indicates that the content is directed at minors and that specific types of products should not be advertised.</td>
 </tr>
</table>

Example Request

```
{
 "regs":{
  "ext":{
   "s22580": 1
  }
 }
}
```