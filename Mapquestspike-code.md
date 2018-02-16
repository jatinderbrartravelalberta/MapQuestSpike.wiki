<!DOCTYPE html> 
<html> 
	<head>  
		<title>MapQuest.js sdk</title>  
		<script src="https://api.mqcdn.com/sdk/mapquest-js/v1.0.0/mapquest.js"></script>  		
		<link type="text/css" rel="stylesheet" href="https://api.mqcdn.com/sdk/mapquest-js/v1.0.0/mapquest.css"/>  
		<script src="http://code.jquery.com/jquery-3.3.1.min.js" integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8=" crossorigin="anonymous"></script>
		<script type="text/javascript">   
			function AddConfidentMarker(coordinates,title)
			{
				RemoveAllMarkers();
				var result=CreateLatLongResultsObject(coordinates.lat,coordinates.lng);
				AddNewMarker(result, title || result.display,"red");
				SetLatLong(coordinates);
			}
			
			function AddSuspectMarker(coordinates,title)
			{
				var result=CreateLatLongResultsObject(coordinates.lat,coordinates.lng);
				AddNewMarker(result, title || result.display,"blue");			
			}
			
			function ClearLatLong()
			{
				currentLatLongs={};
			}
			function SetLatLong(coordinates)
			{
				currentLatLongs={
					lat: coordinates.lat,
					lng: coordinates.lng
				}
			}
			function RemoveAllOtherMarkers(idToPreserve)
			{
				var markersToRemove=markers.getLayers();
				for (i=0; i<markersToRemove.length;i++)
				{					
					if (markersToRemove[i]._leaflet_id!=idToPreserve)
						markers.removeLayer(markersToRemove[i]);
				}		
			}
			function CreateLatLongResultsObject (latitude,longitude)
			{
				var result= {
					lat: latitude,
					lng: longitude,
					coords : function(){
						return [this.lat,this.lng];
					},
					display : function(){
						return "[" + this.lat + "," + this.lng + "]"
					}
				}
				
				return result;
			}
			
			function showPosition(position){
				var resultObject = CreateLatLongResultsObject(position.coords.latitude,
																position.coords.longitude);
				AddConfidentMarker(resultObject,resultObject.display());				
			}
			
			var currentLatLongs={};
			var mapQuestKey = '';
			var baseLayer = L.mapquest.tileLayer('map');
			var centerAlberta =CreateLatLongResultsObject(54.5010052322,-115.0000259);
			var currentLatLongs = centerAlberta;

			var mapquestAPIurl = "https://www.mapquestapi.com/geocoding/v1/address";
			var map={};
			var markers={};
			var geocontrol;
			window.onload = function() {   
				L.mapquest.key = mapQuestKey;			
				markers=L.featureGroup();
					
				map=L.mapquest.map('map', {
				  center: centerAlberta.coords(),
				  layers: [baseLayer,markers],
				  zoom: 5,
				  minZoom: 5
				});
				map.addControl(L.mapquest.satelliteControl());				

				AddConfidentMarker(centerAlberta,centerAlberta.display());

				findme.onclick = function() {	
					navigator.geolocation.getCurrentPosition(showPosition);
				};
				
				centerMarker.onclick = function() {
					AddConfidentMarker(map.getCenter());					
				};
				
			}
			function UpdateMarker(id,coordinates,color)
			{
				var markersToUpdate=markers._layers[id];
				markersToUpdate._icon.title="[" + coordinates.lat + "," + coordinates.lng + "]";
				if (color=="red")
					markersToUpdate._icon.src='http://assets.mapquestapi.com/icon/v2/marker-sm-red.png';
				markersToUpdate.bindPopup("[" + coordinates.lat + "," + coordinates.lng + "]");
			}
			
			function AddNewMarker(coordinates,displayText,color){
				var iconDesign=L.icon({iconUrl: 'http://assets.mapquestapi.com/icon/v2/marker-sm-red.png'});
				if (color == 'blue')
					iconDesign=L.icon({iconUrl: 'http://assets.mapquestapi.com/icon/v2/marker-sm-blue.png'});
				var newMarket=L.marker([coordinates.lat,coordinates.lng],{draggable:true,autoPan:true,title:displayText,icon: iconDesign}).bindPopup(displayText);				
				newMarket.addTo(markers);
				newMarket.on('moveend',function(e){
					RemoveAllOtherMarkers(e.target._leaflet_id);
					UpdateMarker(e.target._leaflet_id,e.target._latlng,"red");					
					SetLatLong(e.target._latlng);
				});
				map.panTo(coordinates);
			}
			function RemoveAllMarkers(){
				ClearLatLong();
				var markersToRemove=markers.getLayers();
				for (i=0; i<markersToRemove.length;i++)
				{
					markers.removeLayer(markersToRemove[i]);
				}				
			}
			function findAddress()
			{
							
				var address=document.getElementById('address').value;
				var postalcode=document.getElementById('postalcode').value;
				var addressToSearch = address + "," + postalcode + 	",Calgary,Alberta";
				var addressSearchURL = mapquestAPIurl + "?key=" + mapQuestKey + "&location=" + addressToSearch +"&center=" + addressToSearch;
				console.log('address: ' + address);
				console.log('postal code: ' + postalcode);
				
				$.get(addressSearchURL,
					function(data,status){
						console.log ('Search Results');
						try {
							RemoveAllMarkers();		
							var AddMarkerFunction=AddSuspectMarker;
							if (data.results[0].locations.length==1)
							{
								AddMarkerFunction=AddConfidentMarker;
							}
							data.results[0].locations.forEach(function(location){
								AddMarkerFunction(location.latLng,location.street);
							});
						}
						catch(err) {
							console.error('No results returned for: ' + addressSearchURL);
						}

				});
			}
			function findLatLong()
			{
				var resultObject = CreateLatLongResultsObject(document.getElementById('lat').value,
																document.getElementById('long').value);
				AddConfidentMarker(resultObject,resultObject.display());
			}			
			
		</script>  
		<style>   
			#map {    width: 800px;    height: 620px; }  
			#mapblock{clear: left; padding-top:10px   }
			#mapcontrols{height:40px}
			form {margin-bottom: 15px}		
			#AddressFormFields,#LatLongFormFields {float: left; width: 400px; height: 150px}
			#AddressForm {width:800px}
			#mapcontrols {
				width:800px;
			}
			.findme {
    background-image: url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABoAAAAaCAYAAACpSkzOAAAABGdBTUEAALGPC/xhBQAAA9pJREFUSA2VlttLVFEUxp0zF7MUuqCQYHWEgqB68TaC5UhllzHoZkT1EJEFktAf0GM99FAPvUR0kW5EWUESBBViF5gZHYMo7CpR5BRI0cSEqeNMv2VnH86Zm+OGPWvvtb61v7XXWueccRTMYHi93uUTExODuCQ8Hk9pIBD4ma+7li9QcMlk0m3gNYfD4ZqJb15EEDiqq6tXxOPxzerw8fHxlpqamkq1n046cgHq6+uLOPwoRG1MPQv2Jbc7q+v6ha6ursksmIKsRES7JpFIXMVxkcV5jPU3DnYiF0JuTd8rl8u1OxQKSQ3TRsbUkabdkDwCLSQJ5mVN0xorKyvnDAwM6OFweBE3mINuE6T3jFNXTk5OBgiw0djbRNqNamtrV+PwGJSH+Zm5ncNf2LxSNlVVVc0Q3uCG8zH9Yu0lmHdWmO1GPp9vFiRXAAjJFyL2Tkcih4F5SNoaWEaZc5mdkNouYSOKxWIdgJYwEzhu7+/v/846rxEMBt8Q2AEBQ1JP+ndaHa3FFECbGLn6dYo6YAWSHjf6I2DWop/g0Ad9fX3n0SUVjsDugnvGfjX6w8guZTNvRG2WoVwqBg7rVACRpFQC6kF/GulnbqVZzhH1Hda2QQDK1wfpbGV00SU1OBVSG58oiSReXFwsUZmDlEp0UoPUsQ2yHRTeJHS73T1jY2MSrDwCeyB7i4y6UARYiFKN7729vXG1MWRTyt66FZtJBEmEvaRTmuE8U4J/r0GU+jTb6iZAxuh/kf6Lv81WVlYm5RAScwiHRneV8iZeQG73iQVlmbx6TBQLIrpv3VvX+NlsIyMjS5QdvwY5u6SkpFaju37L6x6HJwZA4/22ToFF0k03cbpo1bFOojuBTflNmQl0gyywjVLrkJxNKWJm10H4FWO/gAC3i7QOCn4QezMBnWQeZzagO2bFtLa2Sq2lcWR0W2ttyyUNuJ8OnGpPp9O5hefElpb//tl/6bAOrGcEQSCN3PapQps3EoXf779C1GFZ0+7X6urqVsk6n0Gbrwd3SrCccdtKIjprWxdw1WRFRUUvqduLbR5yX3l5+adIJPJawJmGpKuoqEhucpkpX+AhsrF1eHjY1o221KmDuImXhuhmX2roQqTiEh3aU1hY+JVOckaj0cXcuplgDoFZbuCGsG2kAT4ae1NkJBIrrySdg6TTmkx07sUtbtJOXX9kgmUlUmAIWyCUTmpmepTekH+Q8uE7y6fieYrNtp2WSKHpKDfp20VXXhMdBW/QdT2Y63+C8hVp6zqrIXVNxPJpGFJ6avEhXxLxyfReU2elSW4hX9BBZIJ0/k0D5FD8A2UPhWER4lbpAAAAAElFTkSuQmCC);
    background-size: 20px 21px;
	height: 20px;
	width: 21px;
	float: right;
}
		.centermarker {
    background-image: url("http://assets.mapquestapi.com/icon/v2/marker-sm----.png");
    background-size: 20px 21px;
		height: 20px;
	width: 21px;
	margin-left:750px;
}

	.centermarker:hover{
		cursor: pointer;
	}
	
		.findme:hover{
		cursor: pointer;
	}
		</style> 
	</head> 
	<body>  
		<div id="AddressForm">
			<div id="AddressFormFields">
				<form>
					Address:<br>
					<input type="text" id="address"><br>
					Postal Code:<br>
					<input type="text" id="postalcode">			
				</form>
				<button onclick="findAddress()">Find Addres</button>
			</div>
			<div id="LatLongFormFields">
				<form>
					Lattitude:<br>
					<input type="text" id="lat"><br>
					Longitude:<br>
					<input type="text" id="long">			
				</form>
				<button onclick="findLatLong()">Find Lat/Long</button>
			</div>			
		</div>
		
		<div id="mapblock">
			<div id="mapcontrols">
				<div id="findme" class="findme" title="Find me" alt="Find me"></div>
				<div id="centerMarker" class="centermarker" title="Place pin in center" alt="Center Pin"></div>
			</div>
			<div id="map">
			</div>			
		</div> 
	</body> 
</html>
