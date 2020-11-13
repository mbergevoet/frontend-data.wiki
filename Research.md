# Frontend programming

# RDW parking data

## Introduction
On the RDW website I started looking at all the different datasets that are available there. There are lots of them and are updated every day. 
At first I didn't really know what dataset to choose to look at first. I diceded to look at the "Open Data Parkeren: TIJDVAK" first. 

## Open Data Parkeren: TIJDVAK
This dataset had 11 different colomns. They are all either numerical or textual data. The different coloms/variable are:
* AreaManagerId
* RegulationId
* StartDateTimeFrame
* DayTimeFrame
* EndTimeTimeFrame
* ClaimRightPossible
* FareCalculationCode
* MaxDurationRight
* EndDateTimeFrame
* MinParkingInterruption

Most variables aren't that interesting but when I used the datavisualisation option for the dataset that the RDW provedes I could see DayTimeFrame is usesfull. With this variable you can use other variables to see what was the most or longest on what day. In the example below I used it the see on what day the parking time was the longest. 

<img src="https://i.imgur.com/HsZ5E2t.png" alt="drawing" width="500"/>

It turns out it was on Saturdays in december on avarage.

After that I used the StartDateTimeFrame 

## Open Data Parkeren: GPS-COÖRDINATEN PARKEERLOCATIE
I looked what variables were in this dataset and it contained Latitude and Longitude variables. In the Datavisualisation 2 course I had experimented with some datavis tools to visualise locations on a map. I used Kepler.gl to make this quick visualitation of the dencity of car parks around the Netherlands.

<img src="https://i.imgur.com/COk9Nkj.png" alt="drawing" width="300"/>
<img src="https://i.imgur.com/mvWhSMi.png" alt="drawing" width="280"/>

The same kind of maps can be created with the datasets "GEO Carpool" and "GEO Garages" because they also include Latitude and Longitude variables.

# JS research

## How to check the length of a string
That was a fairly easy google search, I didn't remember it being possible to use `.length` to check the length of a string. 

## How to check if a string contains digits
I came across a kind of exoression on a [website](https://www.xspdf.com/resolution/50918967.html) which could check if both letters and numbers were in a string. 
```js
`/^ [0-9a-zA-Z]+$/`
```
After searching some more I found a function on [stackoverflow](https://stackoverflow.com/questions/22100243/how-to-check-if-a-string-contains-a-number-in-javascript/36077900)that returned `true` or `false` if it contained numbers. I combined the expression thing from above with this function in the hopes that it could work for my use case. Unfortunately it didn't first try. It turned out I didn't even need the long expression. I could just use `/\d/g` as was in the example on stackoverflow.

## Syntax for .`padStart()`
I wanted to use the built in function `.padStart()` to add the hashtags back in to the data after removing them. Laurens had posted slides with some string manipulation functions. But I didn't fully understand how the syntax worked. So I looked it up on [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/padStart). I didn't understand what the number in the first parameter ment. On MDN it said it was the target lenght. How long does the string have to be including the extra editions. So in my case the code was like this.
```js
.padStart(7, "#")
```
I want the string to be seven characters long because all the value's are six now and I just want to add the hashtag.

## Converting GPS coordinates to Latitude & Longitude 
I searched for this online as I wanted to try yo cleanup the colomn in the dataset which had the coordinates of the birthplaces of the students. I fond functions that converted it on [stackoverflow](https://stackoverflow.com/questions/1140189/converting-latitude-and-longitude-to-decimal-values). 
```js
//To parse your input use the following.
function ParseDMS(input) {
    var parts = input.split(/[^\d\w]+/);
    var lat = ConvertDMSToDD(parts[0], parts[1], parts[2], parts[3]);
    var lng = ConvertDMSToDD(parts[4], parts[5], parts[6], parts[7]);
}

//The following will convert your DMS to DD
function ConvertDMSToDD(degrees, minutes, seconds, direction) {
    var dd = degrees + minutes/60 + seconds/(60*60);

    if (direction == "S" || direction == "W") {
        dd = dd * -1;
    } // Don't do anything for N or E
    return dd;
}
```
This was really the only workable code I could find but the problem with it is that it can only convert one cooridnate at a time which means a string hast to be split up. Then it can go through the functions and has to be combined again with the other half of the coordinate. All of this seems really lenthy and is kind of annoying to do. So I decided to not go through the trouble of making this work. And also the code was quite old and I have no idea if it still works because this stackoverflow post was created eleven years ago. 

## RGB to HEX conversion
I wanted to make the cleaning code for the survey data more function based. I looked up how to do this and found a post on [stackoverflow](https://stackoverflow.com/questions/5623838/rgb-to-hex-and-hex-to-rgb) on how to do this with functions.
```js
function componentToHex(c) {
  var hex = c.toString(16);
  return hex.length == 1 ? "0" + hex : hex;
}

function rgbToHex(r, g, b) {
  return "#" + componentToHex(r) + componentToHex(g) + componentToHex(b);
}
```
For this code to work you have to have the RGB value seperated in to three parts. Then it uses those parts to convert those numbers to hex and finaly it reassembles the values and adds a hashtag in front.

# Frontend data

## `.split()`
To split the longitude and latitude coordinates into two separate properties I had help from Laurens and [Mdn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) to find out how the `.split()` function worked. In the brackets you pass in the string or space you want the property to split. In my case all I had to do was `split(' ')` because the only space still in that sting was inbetween the two coordinates.







