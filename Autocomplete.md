<h1>Info</h1>

<table>
    <tr>
        <th>Category</th>
        <td colspan=2>Client Extension</td>
    </tr>
    <tr>
        <th>Endpoint</th>
        <td colspan=2><code><a href="https://trends.google.com/trends/">https://trends.google.com/trends/</a></code> (Search bar)</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=2>Returns a list of suggested <a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Autocomplete#returns">Topics</a> given a text snippet.</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.Autocomplete</code></td>
    </tr>
    <tr>
        <th rowspan=5>Methods</th>
        <th>Return Type</th>
        <th>Function Signature</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;&gt;</code></td>
        <td><code>AutocompleteAsync(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Autocomplete#params">AutocompleteParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;&gt;</code></td>
        <td><code>AutocompleteAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> snippet)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;</code></td>
        <td><code>Autocomplete(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Autocomplete#params">AutocompleteParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;</code></td>
        <td><code>Autocomplete(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> snippet)</code></td></td>
    </tr>
</table>


<h1>Models</h1>
<h2>Parameters</h2>

<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Autocomplete#params">AutocompleteParams</a></code>        </td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>Autcomplete parameters</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.Autocomplete</code></td>
    </tr>
    <tr>
        <th rowspan=4>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Locale">Locale</a></code></td>
        <td><code>Locale</code>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Locale#default">Locales.Default</a></code></td>
        <td>The request's locale</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/TimeZone">TimeZone</a></code></td>
        <td><code>TimeZone</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/TimeZone#default">TimeZones.Default</a></code></td>
        <td>The request's time zone</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
        <td><code>Snippet</code></td>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>The text to base suggestions off of</td>
    </tr>
</table>

<h2>Returns</h2>

<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Autocomplete#returns">Topic</a></code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>Represents a language-apathetic searchable topic</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends</code></td>
    </tr>
    <tr>
        <th rowspan=4>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
        <td><code>MID</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>A unique identifier</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
        <td><code>Name</code></td>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>A descriptive name</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
        <td><code>Type</code></td>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>A descriptive categorization</td>
    </tr>
</table>

<h1>Notes</h1>
<ul>
    <li>Not all searches will have associated topics</li>
    <li>Providing an empty string will result in an empty list returned</li>
</ul>

<h1>Example</h1>

```csharp
var client = new SharpTrends.Client();
List<Topic> data = client.Autocomplete("dog");
foreach (var topic in data)
{
    Console.WriteLine($"{topic.Name} ({topic.MID}), {topic.Type}");
}
```

***

<h1>See also</h1>
<ul>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore">Explore</a></li>
    <li><a href="https://samueldonovan1701.github.io/SharpTrends/midlookup.html">MID Lookup tool</a></li>
    <li><a href="https://trends.google.com/trends/">https://trends.google.com/trends/</a></li>
</ul>

***
<h1>Backend</h1>
<h2>Request URI Format</h2>
<code>https://trends.google.com/trends/api/autocomplete/<b>{Snippet}</b>?hl=<b>{Locale.Code}</b>&tz=<b>{-TimeZone.UTC_Offset.Minutes}</b></code>

<h2>Response JSON Format</h2>

```
)]}',
{
    js
    "default":
    {
        "topics": 
        [
            {"mid": string, "title": string, "type": string},
            {...}
        ]
    }
}
```