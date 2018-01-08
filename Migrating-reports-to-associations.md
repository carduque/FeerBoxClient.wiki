1. **function** AddNamespace_chart${hour}(){
		  var svg = jQuery('#WeatherAverageByDayByHourchart_div_${hour} svg');
		  svg.attr("xmlns", "http://www.w3.org/2000/svg");
		  svg.css('overflow','visible');
		}

2. google.visualization.events.addListener(chart${hour}, 'ready', AddNamespace_chart${hour});

3. Adjust size of chart to A4 for PDF

3. In AssociationService create meta+"report name"