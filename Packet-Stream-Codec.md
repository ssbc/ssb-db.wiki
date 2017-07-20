After the [[Secure Handshake|Protocol-SecureHandshake]] has been established, the client will need to talk to the server. It does this by encoding requests into a binary format using the [packet-stream-codec](https://github.com/dominictarr/packet-stream-codec).

A request has the following JSON format, e.g.

    { req: 1, stream: true, end: false, value: {}, length: 150, type: 2 }

### JSON Specification

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Examples</th>
    <th>Description</th>
</tr>
<tr>
    <td valign="top">req</td>
    <td valign="top">integer</td>
    <td valign="top">-2, -1, 0, 1, 2</td>
    <td valign="top"><i>The request identifier</i><br /><br />New requests are positive, and they are always incremented by one. If you respond to a request then you would use the corresponding negative value.<br /><br />e.g. If the server sends you a request for a history stream with req: 2, and you send back the latest post in that stream, then you would use req: -2</td>
</tr>
<tr>
    <td valign="top">stream</td>
    <td valign="top">boolean</td>
    <td valign="top">true, false</td>
    <td valign="top"><i>Tells the server this is a stream (and not a message or request)</i></td>
</tr>
<tr>
    <td>end</td>
    <td>boolean</td>
    <td>true, false</td>
    <td><i>Tells the server to close the connection after it responds</i></td>
</tr>
<tr>
    <td valign="top">value</td>
    <td valign="top">buffer, string or JSON</td>
    <td valign="top">{ "name": ["createHistoryStream"], "args": [], "type": "source" }</td>
    <td valign="top"><i>The stream / message / request you are sending</i><br /><br />When using JSON, this will be the <a href="https://github.com/ssbc/scuttlebot/blob/master/api.md">API</a> call you are requesting.<br /><br />TODO: Add a description on how buffers and strings are used.</td>
</tr>
<tr>
    <td>length</td>
    <td>integer</td>
    <td>150</td>
    <td><i>The length of the value</i></td>
</tr>
<tr>
    <td valign="top">type</td>
    <td valign="top">integer</td>
    <td valign="top">0, 1, 2</td>
    <td valign="top"><i>The type of value you are sending</i><br /><br />0 = buffer<br />1 = string<br />2 = JSON</td>
</tr>
</table>