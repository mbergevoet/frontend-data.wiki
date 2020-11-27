# D3 code & file structure

To start off I have two functions in separate files which are `clean.js` and `transform.js`. Obviously they clean and transform the data as the name suggests so the data can be used in D3. How those work in more detail can be read down below. I need an `index.html` for D3 to work and along side the svg tag I have some headings, buttons, and text in there. To style the elements I use some D3 to do it but I mostly just use CSS in the `style.css` file. For all the code to work I have one `index.js.` where all the action takes place basicly. The link to the code can be found [**here**](https://github.com/mbergevoet/frontend-data/blob/master/frontend-data/index.js). At the top I import select, json, geoPath, geoMercator, zoom from D3 to use later and I import the clean function, transform function and topojson to draw the map later. Below that I declare my global consts which can be accessed by all the function later. On line 23 the real code starts. Here I call the function `makeViz()` and is hoisted because I make the function after it is called on line 25. `makeViz()` is the _builder_ function so to speak as all the functions below are called inside this function. First it draws the map with `drawMap()` where topojson data is being fetched from an endpoint. Second, it fetches the data from both endpoints (RDW and github gist) to get the carpark data and the city centre data with `getData()`. The carpark data is transformed and cleaned on line 46 and 47. Then they functions `drawCities` on line 36 and `drawCarParks()` one line 49 are called and have the fetched and cleaned data as parameters. After that I have four update functions on line 55 and below that the buttons from the html which handle the onclick. They are in the builder function because they need the cleaned data too and there for cannot be in separate functions. In the code comments you can see I idealy wanted the update functions to work a little different but it would work the way I wanted it to. On line 105 the builder function ends and had basicly executed all the code. <br>
<br>
Now I will show what I've learned and clarify the code in more detail in nine points below.

# Things I've learned in more detail

**Fist** of all in the Frontend Data course I've learned how to better transform and clean data. Specifically I've learned how to clean and split up coordinates that were in a different format and not seperated. To do this I use the following functions:

```js
export function cleanData(dataArray, key) {
    return dataArray.map((item) => {
        const geoPoints = item[key]
        .replace(' ', '')
        .replace(',', '')
        .replace('))', '')
        .replace('((', '')
        .replace(')', '')
        .replace('(', '')
        .replace('GEOMETRYCOLLECTIONLINESTRING', '')
        .replace('MULTIPOLYGON', '')
        .replace('POINT', '')
        .replace('POLYGON', '')
        .replace('(', '')
        .replace(')', '')
        .slice(0, 24);
      const geoArray = geoPoints.split(' ');
      return { areamanagerid: item.areamanagerid, longitude: Number(geoArray[0]), latitude: Number(geoArray[1]) };
  });
}
```

The coordinates in the dataset were inside `POINTS` `POLYGON` `MULTIPOLYGON` and `GEOMETRYCOLLECTIONLINESTRING` which all had a lot of coordinates inside of them because they can be used to draw shapes. For my use case I had to get just one out of each using `.replace()`. I replace all commas and spaces with empty characters and I get rid of brackets. Using `.slice(0, 24)` I limit the amount of characters to only get one set of coordinates. And I used `.split(' ')` to devide the coordinates into two separate properties instead of one. And finaly to only return those longitude and latitude out of the data and to not get all the other properties the dataset contains I use a specific return statement using `{}` and a json structure to only return those value's in my new array. <br>


***


**Second** I learned how important it is to check if a property even exists. I had a problem for a while with plotting the geo points where one entry didn't have the coordinates so the code did not know what to replace and stopped working entirely. So with the help of Laurens I was able to implement a solution which would find the entry that didn't have the property with the coordinates in it using a function called `getPropIfExists`. If a property does exist it just passed it through but if it doesn't exist it returns 1 in it's place. This way the cleaning code as seen above an execute without problems.
```js
export function transformData(data){
  const selectedData = data.map(item => {
		return {
    	areamanagerid: item.areamanagerid,
    	areageometryastext: getPropIfExists(item, 'areageometryastext')
    }
  })
  return selectedData
  console.log(selectedData)
}

function getPropIfExists(dataObject, prop){
  if (!dataObject[prop]) return "1"
  return dataObject[prop]
}
```


***


**Third** I learned how to draw a map with the help and code from other students like Rowin, Victor and Sam. They used a topojson file which contained coordinates for all the townships in the Netherlands. With that topojson D3 appends path tags and then uses a function called `geoPath()` to draw them in the svg. But to draw them I needs some sort of template or guide which is achieved with a projection function called `geoMercator()`. It actually contains the whole world but since I only have the paths for the Netherlands I have to center the map on certain coordinates which are stated in the `.center` function.
```js

const projection = geoMercator().scale(5100).center([7.516667, 51.80])
const pathGenerator = geoPath().projection(projection)

function drawMap() {

  json('https://cartomap.github.io/nl/wgs84/gemeente_2020.topojson').then(
    (data) => {
      const townships = feature(data, data.objects.gemeente_2020)
      
      g
        .selectAll('path')
        .data(townships.features)
        .enter().append('path')
        	.attr('d', pathGenerator)
        .append('title')
        .text((d) => `${d.properties.statnaam}`)
   })
}
```


***


**Fourth** I learned how to use the cleaned up dataset to plot dots on the map. This was done in a seperate function and appending circles into the same group as the map and giving them a cx and cy attribute of the corresponding coordinates. I also gave them a class `.attr('class', 'carpark')` (to remove them more easily later) and a size or radius with the .attr('r', 0.4px). To give them a color I use css since that's more styling.

```js
function drawCarParks (geoData) {     
      g
      	.selectAll('g')
      	.data(geoData)
      	.enter().append('circle')
          .attr('cx', function(d){
            const long = d.longitude
            const lat = d.latitude
            return projection([+long, +lat])[0]  
          })
          .attr('cy', function(d){
            const long = d.longitude
            const lat = d.latitude
            return projection([+long, +lat])[1]
          })
  	  .attr('class', 'carpark')
      	  .attr('r', '0.4px')
}
```
```js
function drawCities(cityData) {
      g
      	.selectAll('g')
      	.data(cityData)
      	.enter().append('circle')
          .attr('cx', function(d){
            const long = d.longitude
            const lat = d.latitude
            return projection([+long, +lat])[0]  
          })
          .attr('cy', function(d){
            const long = d.longitude
            const lat = d.latitude
            return projection([+long, +lat])[1]
          })
  	  .attr('class', 'city')
      	  .attr('r', '1.5px')
}
```
**Fifth** I leaned there is such a thing as a limit to an API call. The dataset I used to plot the dots on the map had 6100 total entries but I wasn't getting them all in the beginning. And thanks to Victor I learned you can add `$limit=6179` to the end of the endpoit url to get all the entries instead of the standard 1000. 
```js
const endpointGeoPoints = 'https://opendata.rdw.nl/resource/nsk3-v9n7.json?$limit=6179';
```


***


**Sixth** I learned how to make the map _zoomable_. At first I struggled a bit and it took a lot of time to get it to work. I turned out it was caused but the function not getting acces to the `d3.event` so I had to come up with a workaround. But as I said, it was done using a `.call` event which triggers a function that translates the size of the map when the mousewheel is scrolled. At the top of the `drawMap()` function I write the code to have to zoom work and after the map is drawn I use `svg.call(zoom)` to call the zoom function on the svg tag.

```js
const zoom = d3.zoom()
   .scaleExtent([1, 8])
   .on('zoom',  (e) => {
       g.attr('transform', e.transform)
   });

...
...
...

svg.call(zoom)
```


***


**Seventh** I learned how to make a reset button for the zoom in case it gets all messed up and a user wants to reset it. I used a bit of code I found on stackoverflow to make it work. It just resets the zoomedin svg values using `zoom.transform` and `d3.zoomIdentity` (this function gets the _identity_ or the amount it is zoomed in).

```js
resetButton
      	.attr('cursor', 'pointer')
      	.text('Reset Kaart')
      	.on('click', function(){
          g
          .transition()
      	  .duration(750)
          .call(zoom.transform, d3.zoomIdentity)
      	})
```

***


**Eighth** I learned how to write an update function which only updates a part of the D3 visualisation (which in my case are the dots that are plotted on the map). I wanted to filter individual area's or cities. To trigger the update function I added four buttons in the html and used D3 to import them and add text to them and add an <br> `.on('click', function)` event which triggers the update function. The update function works like this; To filter the car parks on the areamanagerid I need a search term, it is just a const with a string value. Then I use a filter function on the before cleaned data where I check if an entry has the same areamanagerid as the `const searchTerm`. If it does it goes into the new array called `selectedPoints`. Then I remove all the existing carparks and finaly I use the existing `drawCarParks()` function and pass in the newly filtered array and draw just the points I filtered out.

```js
function updateOne(){
        const carparks = d3.selectAll('.carpark').remove()
        const searchTerm = "363"
        const selectedPoints = geoPointsArray.filter(item => item.areamanagerid == searchTerm)
        drawCarParks(selectedPoints)
        console.log(selectedPoints)
}

changeButtonOne
    .text('Amsterdam (ID: 363)')
    .on('click', updateOne)
```


***


And **Ninth**, last but not least I learned how to fetch data from a github gist as a side thing. To plot the cities I wanted to use an API to fetch the coordinates of the 27 largest dutch cities but that ended up not working so I decided to put the coordinates in a gist where I could fetch them from. I pasted the json into an empty gist and found the url of the github API. You put the gist ID in the url to specificly fetch that file. And Vouila, fechting is the same as the RDW dataset. 
```js
const endpointCities = 'https://gist.githubusercontent.com/mbergevoet/4481f67f9f218b91f7fe0a34c6407b4f/raw/9f8ddefb2a93335ea0e52a9a137ab3ecd5639535/cities.json';
```