<h1>Info</h1>

<table>
    <tr>
        <th>Category</th>
        <td colspan=2>Client Extension</td>
    </tr>
    <tr>
        <th>Endpoint</th>
        <td colspan=2><code><a href="https://trends.google.com/trends/explore">https://trends.google.com/trends/explore</a></code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=2>Retrieves a widgets that can be used to retrieve information about a given items</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=2><code>SharpTrends.Explore</code></td>
    </tr>
    <tr>
        <th rowspan=13>Methods</th>
        <th>Return Type</th>
        <th>Function Signature</th>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a>&gt;</code></td>
        <td><code>ExploreAsync(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">ExploreParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a>&gt;</code></td>
        <td><code> ExploreAsync(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">ExploreItem</a>[] items)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a>&gt;</code></td>
        <td><code>ExploreAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> searchTerms)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a>&gt;</code></td>
        <td><code>ExploreAsync(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">Topic</a>[] topics)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a>&gt;</code></td>
        <td><code>ExploreAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> snippet)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-5.0">Task</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a>&gt;</code></td>
        <td><code>ExploreAsync()</code></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a></code></td>
        <td><code>Explore(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">ExploreParams</a> p)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a></code></td>
        <td><code> Explore(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">ExploreItem</a>[] items)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a></code></td>
        <td><code>Explore(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> searchTerms)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a></code></td>
        <td><code>Explore(<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">Topic</a>[] topics)</code></td>
    </tr>
    <tr>
       	<td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a></code></td>
        <td><code>ExploreAsync(<a href="https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0">string</a> snippet)</code></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#returns">ExploreResult</a></code></td>
        <td><code>ExploreAsync()</code></td>
    </tr>
    <tr>
    	<th colspan=5>Notes</th>
    </tr>
    <tr>
    	<td colspan=5></td>
    </tr>
</table>


<h1>Models</h1>
<h2>Parameters</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>ExploreParams</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4>Explore request parameters</td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.Explore</code></td>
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
        <td>Affects the response's time stamps</td>
    </tr>
    <tr>
        <td><code><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">ExploreItem</a>&gt;</code></td>
        <td><code>Items</code></td>
        <td><code>new <a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0">List</a>&lt;<a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameters">ExploreItem</a>&gt;()</code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameter-fields">SearchMedium</a></code></td>
        <td><code>SearchMedium</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameter-fields">SearchMediums.Default</a></code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameter-fields">ExploreCategory</a></code></td>
        <td><code>Category</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Explore#parameter-fields">ExploreCategories.All</a></code></td>
        <td></td>
    </tr>
    <tr>
    	<th colspan=5>Notes</th>
    </tr>
    <tr>
    	<td colspan=5></td>
    </tr>
</table>

<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>ExploreItem</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4></td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.Explore</code></td>
    </tr>
    <tr>
        <th rowspan=6>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a href="">Topic</a></code></td>
        <td><code>Topic</code>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#geocode">GeoCode</a></code></td>
        <td><code>Geo</code></td>
        <td><code><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields#default-2">GeoCodes.Default</a></code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a href="">DateTime</a></code></td>
        <td><code>From</code></td>
        <td><code>DateTime.Today.AddYears(-1)</code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a href="">DateTime</a></code></td>
        <td><code>To</code></td>
        <td><code>DateTime.Today</code></td>
        <td></td>
    </tr>
    <tr>
    	<th colspan=5>Notes</th>
    </tr>
    <tr>
    	<td colspan=5></td>
    </tr>
</table>

<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>Topic</code></td>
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
    <tr>
    	<th colspan=5>Notes</th>
    </tr>
    <tr>
    	<td colspan=5></td>
    </tr>
</table>


<h2>Returns</h2>
<table>
    <tr>
        <th>Class Name</th>
        <td colspan=4><code>ExploreResult</code></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan=4></td>
    </tr>
    <tr>
        <th>Namespace</th>
        <td colspan=4><code>SharpTrends.Explore</code></td>
    </tr>
    <tr>
        <th rowspan=5>Fields</th>
        <th>Type</th>
        <th>Field Name</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code><a>TimeseriesWidget</a></code></td>
        <td><code>Timeseries</code></td>
        <td><code>null</code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a>GeoMapWidget</a></code></td>
        <td><code>GeoMap</code></td>
        <td><code>null</code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a>RelatedQueriesWidget</a></code></td>
        <td><code>RelatedQueries</td>
        <td><code>null</code></td>
        <td></td>
    </tr>
    <tr>
        <td><code><a>RelatedTopicsWidget</a></code></td>
        <td><code>RelatedTopics</code></td>
        <td><code>null</code></td>
        <td></td>
    </tr>
    <tr>
    	<th colspan=5>Notes</th>
    </tr>
    <tr>
    	<td colspan=5></td>
    </tr>
</table>

<h1>Notes</h1>
<ul>
    <li>Calling <code>Explore</code> on an empty list or nothing will result in an <code>ExploreResult</code> with only <code>RelatedTopics</code> and <code>RelatedQueries</code> of worldwide web searches in all categories for the past year</li>
    <li>You should always check that a widget is not <code>null</code> before attempting to use it</li>
</ul>

<h1>Example</h1>

```csharp
var client = new SharpTrends.Client();
ExploreResult data = client.Explore("dog");
```

<h1>See also</h1>
<ul>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Autocomplete">Autocomplete</a></li>
    <li><a href="https://samueldonovan1701.github.io/SharpTrends/midlookup.html">MID Lookup tool</a></li>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Parameter-Fields">SharpTrends common parameter fields</a></li>
    <li><a href="https://github.com/samueldonovan1701/SharpTrends/wiki/Common-Models">SharpTrends common models</a></li>
</ul>

***
<h1>Backend</h1>
<h2>Request URI Format</h2>
<code></code>

<h2>Response JSON Format</h2>

```

```