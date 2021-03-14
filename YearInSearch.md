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