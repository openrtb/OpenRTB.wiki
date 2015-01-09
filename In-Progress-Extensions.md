The intention here is to describe extensions in active use by one or more exchanges, such that the community can propose and implement semi-standardized changes before they are ratified in the spec.

For each element, please include sponsoring companies and example syntax.

### CA Senate Bill 568: Privacy: Internet: minors

Implemented at: Rubicon Project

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