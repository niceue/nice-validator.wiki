<table>
    <tr>
        <th>Rule</th>
        <th>Description</th>
        <th>Examples</th>
    </tr>
    <tr>
        <td>required</td>
        <td>Required form item</td>
        <td>
required<br>
required(anotherRule)<br>
required(jqSelector)<br>
required(not, -1)<br>
required(from, .contact)<br>
        </td>
    </tr>
    <tr>
        <td>integer</td>
        <td>Integer</td>
        <td>
integer<br>
integer(*)<br>
intege(+)<br>
intege(+0)<br>
intege(-)<br>
intege(-0)<br>
        </td>
    </tr>
    <tr>
        <td>match</td>
        <td>Match with another field</td>
        <td>
match(password)<br>
match(lt, money)<br>
match(lte, money)<br>
match(eq, money)<br>
match(neq, money)<br>
match(gt, money)<br>
match(gte, money)<br>
        </td>
    </tr>
    <tr>
        <td>range</td>
        <td>Number range</td>
        <td>
range(0~99)<br>
range(0~)<br>
range(~99)<br>
        </td>
    </tr>
    <tr>
        <td>length</td>
        <td>Character length</td>
        <td>
length(6~16)<br>
length(6)<br>
length(6~)<br>
length(~16)<br>
length(6~, true)<br>
        </td>
    </tr>
    <tr>
        <td>checked</td>
        <td>For checkbox or radio,<br> how many items must be checked</td>
        <td>
checked<br>
checked(3~5)<br>
checked(3)<br>
checked(3~)<br>
checked(~5)<br>
        </td>
    </tr>
    <tr>
        <td>remote</td>
        <td>Remote validation</td>
        <td>
remote(server.php)<br>
remote(get:server.php)<br>
remote(server.php, name1, name2)<br>
remote(server.php, proxy1:name1, proxy2:#id2)<br>
remote(server.php, foo=1&bar=2)<br>
        </td>
    </tr>
    <tr>
        <td>validate</td>
        <td>trigger other field validation</td>
        <td>
validate(name1)<br>
validate(name1, #id2)
        </td>
    </tr>
    <tr>
        <td>filter</td>
        <td>filter input (default: XSS strings)</td>
        <td>
filter<br>
filter(string|RegExp)
        </td>
    </tr>
</table>