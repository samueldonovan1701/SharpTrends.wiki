<h1>Info</h1>

<table>
    <tr>
        <th>Category</th>
        <td colspan=2>Client Extension</td>
    </tr>
    <tr>
        <th>Endpoint</th>
        <td colspan=2><code><a href="https://trends.google.com/trends/trendingsearches/realtime">https://trends.google.com/trends/trendingsearches/realtime</a></code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=2>Returns a list <code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/NewsStoryWidget">NewsStoryWidget</a></code>s that can be used to retrive currently trending stories</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.RealTimeTrends</code></td>
    </tr>
    <tr>
        <th rowspan=5>Methods</th>
        <th>Return Type</th>
        <th>Function Signature</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Widgets#newstorywidget">NewsStoryWidget</a>&gt;&gt;</code></td>
        <td><code>RealTimeTrends(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/RealTimeTrends#parameters">RealTimeTrendsParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Widgets#newstorywidget">NewsStoryWidget</a>&gt;&gt;</code></td>
        <td><code>RealTimeTrends()</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Widgets#newstorywidget">NewsStoryWidget</a>&gt;</code></td>
        <td><code>RealTimeTrends(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/RealTimeTrends#parameters">RealTimeTrendsParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Widgets#newstorywidget">NewsStoryWidget</a>&gt;</code></td>
        <td><code>RealTimeTrends()</code></td>
    </tr>
</table>


<h1>Models</h1>

<h2>Parameters</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>RealTimeTrendsParams</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>RealTimeTrends request parameters</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.RealTimeTrends</code></td>
    </tr>
    <tr>
        <th rowspan=11>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
    </tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#locale">Locale</a></code></td>
        <td><code>Locale</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-1">Locales.Default</a></code></td>
        <td>Determines the response's locale</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#timezone">TimeZone</a></code></td>
        <td><code>TimeZone</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-2">TimeZones.Default</a></code></td>
        <td>Affects the response's time stamps</a></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#geocode">GeoCode</a></code></td>
        <td><code>GeoCode</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default">GeoCodes.Default</a></code></td>
        <td>Which location's real time trends to retrieve</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/RealTimeTrends#parameters">Category</a></code></td>
        <td><code>Date</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/RealTimeTrends#parameters">Categories.All</a></code></td>
        <td>The category of stories to limit results to</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>fi</code></td>
        <td><code>0</code></td>
        <td>Unknown purpose</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>fs</code></td>
        <td><code>0</code></td>
        <td>Unknown purpose</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>ri</code></td>
        <td><code>300</code></td>
        <td>Unknown purpose</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>rs</code></td>
        <td><code>20</code></td>
        <td>Unknown purpose</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0">int</a></code></td>
        <td><code>sort</code></td>
        <td><code>0</code></td>
        <td>Unknown purpose</td></tr>
    </tr>
</table>


<h2>Parameter Fields</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>Category</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>RealTimeTrends request category</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.RealTimeTrends</code></td>
    </tr>
    <tr>
        <th rowspan=3>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">String</a></code></td>
        <td><code>ID</code></td>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>A unique ID (taken from GoogleTrends)</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">String</a></code></td>
        <td><code>Description</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>A descriptive string</td>
    </tr>
    <tr><td colspan=5></td></tr>
    <tr>
        <th>Preset Class</th>
        <td colspan=4><code>Categories</code></td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.RealTimeTrends</code></td>
    </tr>
    <tr>
        <th rowspan=8>Presets</th>
        <th>Name</th>
        <th><code>.ID</code></th>
        <th colspan=2><code>.Description</code></th>
    </tr>
    <tr>
        <td>All</td>
        <td><code>"all"</code></td>
        <td colspan=2><code>"All Categories"</code></td>
    </tr>
    <tr>
        <td>Business</td>
        <td><code>"b"</code></td>
        <td colspan=2><code>"Business"</td>
    </tr>
    <tr>
        <td>Entertainment</td>
        <td><code>"e"</code></td>
        <td colspan=2><code>"Entertainment"</td>
    </tr>
    <tr>
        <td>Health</td>
        <td><code>"m"</code></td>
        <td colspan=2><code>"Health"</td>
    </tr>
    <tr>
        <td>SciTech</td>
        <td><code>"t"</code></td>
        <td colspan=2><code>"Sci/Tech"</td>
    </tr>
    <tr>
        <td>Sports</td>
        <td><code>"s"</code></td>
        <td colspan=2><code>"Sports"</td>
    </tr>
    <tr>
        <td>TopStories</td>
        <td><code>"h"</code></td>
        <td colspan=2><code>"TopStories"</td>
    </tr>
</table>

<h2>Returns</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/NewsStoryWidget">NewsStoryWidget</a></code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>
            Used to retrieve a news story
        </td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends</code></td>
    </tr>
    <tr>
        <th rowspan=5>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a></code></td>
        <td><code>ID</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.string.empty?view=net-5.0">String.Empty</a></code></td>
        <td>A unique identifier</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool">bool</a></code></td>
        <td><code>isFeatured</code>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool">false</a></code></td>
        <td>Set if the story is featured</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#locale">Locale</a></code></td>
        <td><code>Locale</code>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-1">Locales.Default</a></code></td>
        <td>Affects the news stories to be retrieved's locale</td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#timezone">TimeZone</a></code></td>
        <td><code>TimeZone</code>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-2">TimeZones.Default</a></code></td>
        <td>Affects the news stories to be retrieved's time stamps</td>
    </tr>
</table>

<h1>Notes</h1>
<ul>
    <li>The returned <code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/NewsStoryWidget">NewsStoryWidget</a></code>s can be passed into <code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/NewsStoryWidget">GetWidget()</a></code> to retrieve the news story</li>
    <li>Not all <code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#geocode">GeoCode</a></code>s are supported (a task had been made to make a lookup tool/list)</li>
</ul>

<h1>Example</h1>

```csharp
var client = new SharpTrends.Client();
List<NewsStoryWidget> widgets = client.RealTimeTrends();

for(int i = 0; i < 10; i++)
{
    NewsStory story = client.GetWidget(widgets[i]);
    Console.WriteLine(story.Title);
    Console.WriteLine($"\t{story.Description}");
}
```

<h1>See also</h1>
<ul>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/NewsStoryWidget">NewsStoryWidget</a></li>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#geocode">GeoCode</a></li>
</ul>

***
<h1>Backend</h1>
<h2>Request URI Format</h2>
<code>https://trends.google.com/trends/api/realtimetrends?hl=<b>{Locale.Code}</b>&tz=<b>{-TimeZone.UTC_Offset.Minutes}</b>&cat=<b>{Category.ID}</b>&fi=<b>{fi}</b>&fs=<b>{fs}</b>&geo=<b>{GeoCode.ID}</b>&ri=<b>{ri}</b>&rs=<b>{rs}</b>&sort=<b>{sort}</code>

<h2>Response JSON Format</h2>

```
)]}'
{
        "date": string,
/*ID*/  "featuredStoryIds": [string],
        "hideAllImages": bool,
        "storySummaries":
        {
            "featuredStories":
            [
                {
                    "articles":
                    [
                        {
                            "articleTitle": string,
                            "snippet": string,
                            "source": string,
                            "time": string,
                            "url": string
                        },
                        {...}
                    ],
                    "entityNames": [string],
                    "id": string,
                    "idsForDedup": [string],
                    "image":
                    {
                        "imgUrl": string,
                        "newsUrl": string,
                        "source": string
                    },
                    "shareUrl": string,
                    "title": string
                },
                {...}
            ]
            "trendingStories":
            [
                {
                    "articles":
                    [
                        {
                            "articleTitle": string,
                            "snippet": string,
                            "source": string,
                            "time": string,
                            "url": string
                        },
                        {...}
                    ],
                    "entityNames": [string],
                    "id": string,
                    "idsForDedup": [string],
                    "image":
                    {
                        "imgUrl": string,
                        "newsUrl": string,
                        "source": string
                    },
                    "shareUrl": string,
                    "title": string
                },
                {...}
            ]
        },
/*ID*/" trendingStoryIds": [string]
}
```

<h2>Notes</h2>
<ul>
    <li>Although some news stories are included in the JSON response, we have opted to ignore them for architectual reasons</li>
</ul>