<h2>Info</h2>
<table>
    <tr>
        <th>Category</th>
        <td>Client Extension</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td><code>SharpTrends.Autocomplete</code></td>
    </tr>
    <tr>
        <th>Parameters</th>
        <td>
            <table>
                <tr>
                    <th colspan=2>
                        <code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/AutocompleteParams">AutocompleteParams</a></code>
                    </th>
                </tr>
                <tr>
                    <th>Type</th>
                    <th>Field Name</th>
                </tr>
                <tr>
                    <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Locale">Locale</a></code></td>
                    <td><code>Locale</code>
                </tr>
                <tr>
                    <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/TimeZone">TimeZone</a></code></td>
                    <td><code>TimeZone</code></td>
                </tr>
                <tr>
                    <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
                    <td><code>Snippet</code></td>
                    </tr>
            </table>
        </td>
    </tr>
    <tr>
        <th rowspan=4>Methods</th>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;&gt;</code><code>AutocompleteAsync(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/AutocompleteParams">AutocompleteParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;&gt;</code><code>AutocompleteAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> snippet)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;</code><code>Autocomplete(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/AutocompleteParams">AutocompleteParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Topic">Topic</a>&gt;</code><code>Autocomplete(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> snippet)</code></td></td>
    </tr>
</table>


<h2> Example </h2>
<code class="csharp language-csharp">
"public static void AutocompleteExample()
{
    var client = new SharpTrends.Client();

    List<Topic> data = client.Autocomplete("dog");

    foreach (var topic in data)
    {
        Console.WriteLine($"{topic.Name} ({topic.MID}), {topic.Type}");
    }
}"
</code>


<h1>Backend</h1>
<h2>Request URI Format</h2>
<code>https://trends.google.com/trends/api/autocomplete/{Snippet}?hl={p.Locale.Code}&tz={-p.TimeZone.UTC_Offset.Minutes}</code>

## Response JSON Format
<code class="js language-js">
")]}',
{
    "default":
    {
        "topics": 
        [
            {"mid": string, "title": string, "type": string},
            {...}
        ]
    }
}"
</code>