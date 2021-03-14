<h1>Info</h1>

<table>
    <tr>
        <th>Category</th>
        <td colspan=2>Client Extension</td>
    </tr>
    <tr>
        <th>Endpoint</th>
        <td colspan=2><code><a href="https://trends.google.com/trends/yis/2020/"></a>https://trends.google.com/trends/yis/YYYY/</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=2>Returns categorized lists of the top searches in a given year in a given place</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.YearInSearch</code></td>
    </tr>
    <tr>
        <th rowspan=5>Methods</th>
        <th>Return Type</th>
        <th>Function Signature</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-5.0">Dictionary</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>, <a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;&gt;&gt;</code></td>
        <td><code>YearInSearchAsync(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/YearInSearch#parameters">YearInSearchParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-5.0">Dictionary</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>, <a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;&gt;&gt;</code></td>
        <td><code>YearInSearchAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int </a>year)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-5.0">Dictionary</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>, <a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;&gt;</code></td>
        <td><code>YearInSearch(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/YearInSearch#parameters">YearInSearchParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-5.0">Dictionary</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>, <a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;&gt;</code></td>
        <td><code>YearInSearch(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int </a>year)</code></td>
    </tr>
</table>


<h1>Models</h1>
<h2>Parameters</h2>

<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>YearInSearchParams</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>YearInSearch request parameters</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.YearInSearch</code></td>
    </tr>
    <tr>
        <th rowspan=4>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#locale">Locale</a></code></td>
        <td><code>Locale</code>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-1">Locales.Default</a></code></td>
        <td>Determines the response's locale</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#geocode">GeoCode</a></code></td>
        <td><code>GeoCode</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default">GeoCodes.Default</a></code></td>
        <td>Which location's trends to retrieve</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>Year</code></td>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0">DateTime</a>.<a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime.now?view=net-5.0">Now</a>.<a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime.year?view=net-5.0">Year</a> - 1</code></td>
        <td>Which year's trends to retrieve</td>
    </tr>
</table>

<h2>Returns</h2>

<table>
    <tr>
        <th>Type</th>
        <td colspan=4><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-5.0">Dictionary</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>, <a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;&gt;</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=2>Key: List title/category, Value: Lists of top search terms</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>System.Collections.Generic</code></td>
    </tr>
    <tr>
        <th colspan=2>Structure Example (2020 Global)</th>
    </tr>
    <tr>
        <th>Key Value</th>
        <th>List Items</th>
    </tr>
    <tr>
        <td rowspan=4>Searches</td>
        <td>Coronavirus</td>
    </tr>
    <tr>
        <td>Election results</td>
    </tr>
    <tr>
        <td>Kobe Bryant</td>
    </tr>
    <tr>
        <td>...</td>
    </tr>
    <tr>
        <td rowspan=4>Actors</td>
        <td>Tom Hanks</td>
    </tr>
    <tr>
        <td>Joaquin Phoenix</td>
    </tr>
    <tr>
        <td>Amitabh Bachchan</td>
    </tr>
    <tr>
        <td>...</td>
    </tr>
    <tr>
        <td>...</td>
        <td>...</td>
    </tr>
</table>

<h1>Notes</h1>
<ul>
    <li>Not every geo code will have results for every year (we are working on a tool where you can look up which are when)</li>
    <li>Selecting an invalid GeoCode/Year pair will result in an empty list</li>
    <li>Using geo codes more specific than just the country will result in undefined behaviour</li>
    <li>Results are available the year <b>after</b> the year has past</li>
    <li>The earliest year available is 2001</li>
    <li>Each list will have exactly 10 items</li>
</ul>

<h1>Example</h1>

```csharp
var client = new SharpTrends.Client();
Dictionary<string, List<string>> data = client.YearInSearch(DateTime.Now.Year-1);

foreach(var kvp in data)
{
    Console.WriteLine($"{kvp.Key}:");
    foreach (var item in kvp.Value)
        Console.WriteLine($"\t {item}");
}
```

<h1>See also</h1>
<ul>
    <li><a href="https://trends.google.com/trends/yis/2020/GLOBAL/">https://trends.google.com/trends/yis/2020/GLOBAL/</a></li>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields">SharpTrends common paramter fields</a></li>
</ul>

***
<h1>Backend</h1>
<h2>Request URI Format</h2>
<code>https://trends.google.com/trends/api/topcharts?hl=<b>{Locale.Code}</b>&date=<b>{Year}</b>&geo=<b>{GeoCode.ID}</b></code>

<h2>Response JSON Format</h2>

```
)]}'
{
    "interactive":
    {
        imgUrl: string,
        url: string
    },
    "topCharts":
    [
        {
            listTitle: string, //Key
            listItems:         //List
            [
                {
                    title: string, //List items
                    exploreQuery: string
                },
                {...}
            ],
            embedTempalte: string,
            id: string,
            isCurate: bool,
            isLong: bool,
            template: string,
            title: string,
            type: string,
            version: string
        },
        {...}
    ]
}
```