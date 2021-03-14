<h1>Info</h1>

<table>
    <tr>
        <th>Category</th>
        <td colspan=2>Client Extension</td>
    </tr>
    <tr>
        <th>Endpoint</th>
        <td colspan=2><code><a href="https://trends.google.com/trends/trendingsearches/daily">https://trends.google.com/trends/trendingsearches/daily</a></code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=2>Returns a list trending searches for a given day</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.DailyTrends</code></td>
    </tr>
    <tr>
        <th rowspan=7>Methods</th>
        <th>Return Type</th>
        <th>Function Signature</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#returns">TrendingSearch</a>&gt;&gt;</code></td>
        <td><code>DailyTrends(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#paramters">DailyTrendsParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#returns">TrendingSearch</a>&gt;&gt;</code></td>
        <td><code>DailyTrendsAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0">DateTime date</a>)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#returns">TrendingSearch</a>&gt;&gt;</code></td>
        <td><code>DailyTrendsAsync()</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#returns">TrendingSearch</a>&gt;</code></td>
        <td><code>DailyTrends(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#parameters">DailyTrendsParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#returns">TrendingSearch</a>&gt;</code></td>
        <td><code>DailyTrends(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0">DateTime date</a>)</code></td></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#returns">TrendingSearch</a>&gt;</code></td>
        <td><code>DailyTrends()</code></td></td>
    </tr>
</table>


<h1>Models</h1>

<h2>Parameters</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>DailyTrendsParams</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>DailyTrends request parameters</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.DailyTrends</code></td>
    </tr>
    <tr>
        <th rowspan=6>Fields</th>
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
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#timezone">TimeZone</a></code></td>
        <td><code>TimeZone</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-2">TimeZones.Default</a></code></td>
        <td>Affects the <a href="https://github.com/samueldonovan1701/SharpTrends/wiki/DailyTrends#response">response's <code>Date</code></a></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#geocode">GeoCode</a></code></td>
        <td><code>GeoCode</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default">GeoCodes.Default</a></code></td>
        <td>Which location's daily trends to retrieve</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0">DateTime</a></code></td>
        <td><code>Date</code></td>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime.today?view=net-5.0#System_DateTime_Today">DateTime.Today</a></code></td>
        <td>The date for which to retrieve trends for</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>ns</code></td>
        <td><code>15</code></td>
        <td>Unknown purpose</td>
    </tr>
</table>

<h2>Return Model</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>TrendingSearch</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>Represents a trending search</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.DailyTrends</code></td>
    </tr>
    <tr>
        <th rowspan=7>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0">DateTime</a></code></td>
        <td><code>Date</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.datetime.minvalue?view=net-5.0">DateTime.MinValue</a></code></td>
        <td>The date associated with the trend</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
        <td><code>Title</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>The trending search's title</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models#image">Image</a></code></td>
        <td><code>Image</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null">null</a></code></td>
        <td>A related image</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;</code></td>
        <td><code>RelatedQueries</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">new List</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a>&gt;()</code></td>
        <td>A list of related search queries</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models#article">Article</a>&gt;</code></td>
        <td><code>Articles</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">new List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models#article">Article</a>&gt;()</code></td>
        <td>A list of related articles</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.double?view=net-5.0">double</a></code></td>
        <td><code>Traffic</code></td>
        <td><code>-1</code></td>
        <td>An estimate of the trend's traffic</td>
    </tr>
</table>

<h1>Notes</h1>
<ul>
    <li>Attempting to retrieve daily trends for a date more than 30 days ago may result in an empty list</li>
    <li>A single day will have 10 trending searches</li>
    <li>When searching the current day, less than 10 items may be returned</li>
</ul>

<h1> Example </h1>

```csharp
var client = new SharpTrends.Client();
List<TrendingSearch> data = client.DailyTrends();
foreach (var trendingSearch in data)
{
    Console.WriteLine($"{trendingSearch.Title} ({trendingSearch.Traffic/1000}K)");
}
```


<h1>See also</h1>
<ul>
    <li><a href="https://trends.google.com/trends/trendingsearches/daily">https://trends.google.com/trends/trendingsearches/daily</a></li>
    <li><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models#image">SharpTrends.Image</a></code></li>
    <li><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models">SharpTrends.Article</a></code></li>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields">SharpTrends common parameter fields</a></li>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models">SharpTrends common models</a></li>
</ul>

***
<h1>Backend</h1>
<h2>Request URI Format</h2>
<code>https://trends.google.com/trends/api/dailytrends?hl=<b>{Locale.Code}</b>&tz=<b>{-TimeZpme.UTC_Offset.Minutes}</b>&ed=<b>{Date.ToString("yyyyMMdd")}</b>&geo=<b>{GeoCode.ID}</b>&ns=<b>{ns}</b></code>

<h2>Response JSON Format</h2>

```
)]}',
{
    "default":
    {
        "endDateForNExtRequest": string,
        "rssFeedPageUrl": string,
        "trendingSearchesDays": 
        [
            {
                "date": string, 
                "formattedDate": string, 
                "trendingSearches":
                [
                    {
                        "articles":
                        [
                            {
                                "image":
                                {
                                    "imageUrl": string,
                                    "newsUrl": string,
                                    "source": string
                                },
                                "snippet": string,
                                "source": string,
                                "timeAgo": string,
                                "title": string,
                                "url": string
                            },
                            {...}
                        ],
                        "formattedTraffic": string,
                        "image":
                        {
                            "imageUrl": string,
                            "newsUrl": string,
                            "source": string
                        },
                        "relatedQueries": [],
                        "shareUrl": string,
                        "title":
                        {
                            "exploreLink": string,
                            "query": string
                        }
                    },
                    {...}
                ]
            },
            {...}
        ]
    }
}
```