# CumulusRDF Data Model

## Notation

|  `[s]` |  Subject ID. That is, not the actual subject of the triple but its ID representation (as byte array)|
|:-------|:----------------------------------------------------------------------------------------------------|
|  `[p]` |  Predicate ID. That is, not the actual predicate of the triple but its ID representation (as byte array)|
|  `[o]` |  Object ID. That is, not the actual object of the triple but its ID representation (as byte array)  |
|  `[c]` |  Context ID. That is, not the actual context of the quad but its ID representation (as byte array)  |
|  `[po]` (example) | A byte array that concatenates `[p]` and `[o]`                                                      |
|  `[pc]` (example) | A byte array that concatenates `[p]` and `[c]`                                                      |
| `[0]`  | Special value used for indicate an "empty value"                                                    |
| `[p]*` (example) | A wildcard as part of a column name means there's a secondary index for that column.                |

The following section describes the column families that compose the CumulusRDF Keyspace. Each column family is graphically represented using this schema:

|   |  column 1| column 2| ... | column n|
|:--|:---------|:--------|:----|:--------|
| row-key | value 1  | value 2 | ... | value n |

## TRIPLE STORE
The following column families are used when the store layout is set to "triple".

<table cellpadding='5' cellspacing='5'>
<tr><td>
<h3>SPOC</h3>
<ul><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;<br>
</li><li>Values are not used;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[poc]</code> </p></th></thead><tbody>
<tr><td> <code>[s]</code> </td><td> <p align='center'><code>[0]</code> </p>    </td></tr></tbody></table>

</td><td>
<h3>OSPC</h3>

<ul><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;<br>
</li><li>Values are not used;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[spc]</code> </p></th></thead><tbody>
<tr><td> <code>[o]</code> </td><td> <p align='center'><code>[0]</code> </p>    </td></tr></tbody></table>

</td></tr>
<tr><td>
<h3>POSC</h3>
<ul><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[sc]</code> </p></th><th> <p align='center'> <code>[3]*</code> </p></th></thead><tbody>
<tr><td> <code>[po]</code> </td><td> <p align='center'><code>[0]</code> </p>   </td><td> <p align='center'><code>[p]</code> </p>  </td></tr></tbody></table>

</td></tr>
<tr><td>
<h3>SPO_RN_NUM</h3>
<ul><li>Used for numeric range queries;<br>
</li><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[nval(o)]</code> </p></th></thead><tbody>
<tr><td> <code>[sp]</code> </td><td> <p align='center'><code>[o]</code> </p>        </td></tr></tbody></table>

</td><td>
<h3>POS_RN_NUM</h3>

<ul><li>Used for numeric range queries;<br>
</li><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[nval(o)s]</code> </p></th></thead><tbody>
<tr><td> <code>[p]</code> </td><td> <p align='center'><code>[o]</code> </p>         </td></tr></tbody></table>

</td></tr>
<tr><td>
<h3>POS_RN_DT</h3>
<ul><li>Used for date range queries;<br>
</li><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[nval(o)s]</code> </p></th></thead><tbody>
<tr><td> <code>[p]</code> </td><td> <p align='center'><code>[o]</code> </p>         </td></tr></tbody></table>

</td>
<td>
<h3>SPO_RN_DT</h3>
<ul><li>Used for date range queries;<br>
</li><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[nval(o)]</code> </p></th></thead><tbody>
<tr><td> <code>[sp]</code> </td><td> <p align='center'><code>[o]</code> </p>        </td></tr></tbody></table>

</td></tr></table>

## QUAD STORE
QuadStore schema is an extension of the previous one. So other than column families seen in previous section, when using a QuadStore (i.e. store layout is "quad") the following column families will be defined:

<table cellpadding='5' cellspacing='5'>
<tr><td>
<h3>OCPS</h3>
<ul><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[ps]</code> </p></th><th> <p align='center'> <code>[3]*</code> </p></th></thead><tbody>
<tr><td> <code>[oc]</code> </td><td> <p align='center'><code>[0]</code> </p>   </td><td> <p align='center'><code>[c]</code> </p>  </td></tr></tbody></table>

</td><td>
<h3>SCOP</h3>

<ul><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;<br>
</li><li>Values are not used;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[op]</code> </p></th></thead><tbody>
<tr><td> <code>[sc]</code> </td><td> <p align='center'><code>[0]</code> </p>   </td></tr></tbody></table>

</td></tr>
<tr><td>
<h3>SPCO</h3>
<ul><li>Key comparator: ByteComparator;<br>
</li><li>Value comparator: ByteComparator;</li></ul>

<table><thead><th>   </th><th>  <p align='center'> <code>[o]</code> </p></th><th> <p align='center'> <code>[3]*</code> </p></th></thead><tbody>
<tr><td> <code>[spc]</code> </td><td> <p align='center'><code>[0]</code> </p>  </td><td> <p align='center'><code>[pc]</code> </p> </td></tr></tbody></table>

</td></tr></table>