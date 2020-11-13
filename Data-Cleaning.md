# Functional programming survey data cleaning

## FP attempt 1
First I loaded in all the data as demonstrated by Laurens using the json bypass where I put the json data in an array and give the file the .js extention. Then it can be _loaded_ in in another js file using this line `const surveyAnswer = data`. Then I chose to use the colomn with the hex values of the eye colors of the students. I started by filtering those out first and uppercased them.
```js
const specificAnswer = surveyAnswer.map(answer => answer[colomnName].toUpperCase())
```
I console logged `const specificAnswer` to check if it worked. It showed me a nice and neat array of all the values uppercased. Then I wanted to extract only the correct hex values. I did this by looking at the lenght of each string. Because of the format of a hex value, it will always have seven characters in total. So after a bit of fiddeling around I came to this line of code.
```js
const correctHexValues = specificAnswer.filter(color => color.length == 7)
```
This gave me an array with all the correct hex values. I also wanted to have the incorrect values so I could clean those up even more. To get the incorrect values I just did the reverse over the previous code. I put all the strings which were not seven charachters long into a seperate array.
```js
const wrongValues = specificAnswer.filter(color => color.length != 7)
```
With these incorrect value's I wanted to create a function that could detect if value's were hex value's but missed the hashtag infront. 

## FP attempt 2

After help from Sergio and Jordy my code for cleaning up the eye color column looked like this. I dicovered that my approach of seperating different types in the data wasn't really the way to go and it could be done easier using this code. I replace all the values that aren't hex values without using any functions. 

```js
const colomnNameOne = "oogKleur"

const eyeColors = surveyAnswer.map(answer => answer[colomnNameOne]
    .toUpperCase()
    .replace("#", "")
    .replace(" ", "")
    .replace("BRUIN", "4F1B03")
    .replace("LICHTBLAUW", "9BBCCC")
    .replace("BLAUW", "6074A6")
    .replace("GROEN", "045C41")
    .replace("RGB(139.69,19)", "8B4513")
    .padStart(7, "#")
)

console.log(eyeColors)
```

## FP attempt v3

All the code above was fairly low effort and not really focused to functional programming. So I decided to overhaul the code and add some functions. The way the data was loaded in was still the same
```js
const colomnNameOne = "oogKleur"
const brownHex = "4F1B03"
const blueHex = "6074A6"
const lightBlueHex = "9BBCCC"
const greenHex = "045C41"

const eyeColors = surveyAnswer.map(answer => answer[colomnNameOne]
    .toUpperCase()
    .replace("#", "")
    .replace(" ", "")
    .replace("BRUIN", brownHex)
    .replace("LICHTBLAUW", lightBlueHex)
    .replace("BLAUW", blueHex)
    .replace("GROEN", greenHex)
)
```
First I changed the main map function to contain less `.replace` statements. This first map function is meant to "unify" the data inside the colomn oogkleur. For example I uppercase all the items to make them more uniform. 

```js
const wrongValues = eyeColors.filter(color => color.length != 6)
const halfRgbValues = wrongValues.filter(rgb => rgb.startsWith("RGB"))
```
After getting all the items uniform I filter out all the items that still aren't uniform which in this case are rgb values. I filter them out by using the code above. By using a filter function I get all the items that aren't six characters long. Previously I did it with seven characters because then I didn't remove the hashtag which made it seven characters long. Then I check again if I get only rgb values (this code might be a bit redundant because at this point only rgb values are in the array anyway).

```js
let rgbValues = halfRgbValues[0]
    .replace("RGB", "")
    .replace("(", "")
    .replace(")", "")
    .replace(".", " ")
    .replace(",", " ")
    .split(" ")

const correctRgb = rgbToHex(rgbValues)

correctHexValues.push(correctRgb)

for(let i=0;i<correctHexValues.length;i++){
    correctHexValues[i]="#"+correctHexValues[i];
}

// This line wouldn't work for some reason :(
// correctHexValues.forEach(item => {item.padStart(7, "#")})

function componentToHex(rgbComponent) {
    let hex = rgbComponent.toString(16)
    return hex.length == 1 ? "0" + hex : hex
}
  
// Code adapted from Veerle Prins
function rgbToHex (arr) {
    let int1 = parseInt(arr[0])
    let int2 = parseInt(arr[1])
    let int3 = parseInt(arr[2])
    console.log(int1, int2, int3)
    return componentToHex(int1) + componentToHex(int2) + componentToHex(int3)
}
```
Then I prepare the rgb items for conversion in to hex. For this I'm using functions from [stackoverflow](https://stackoverflow.com/questions/5623838/rgb-to-hex-and-hex-to-rgb). Because the code wasn't directly usable I had some help from Veerle. She helped me change the code so that an array could be loaded into the function `rgbToHex` instead of three separate values as was before. <br>
After the values pass through the function `rgbToHex` with `const correctRgb = rgbToHex(rgbValues)` I push the converted data back into the main array `correctHexValues.push(correctRgb)` and adds the hastag signs back to the front because I previously removed them with a for loop. For some reason I couldn't get it to work with a `forEach` loop. I could hava also used a map function again but that seemed kind of unnecessary to me in this case.

# Data before and after
I cleaned up the eye colors obiviously and at the start the data looked something like this:
```
"oogKleur": "#d2691e",
"oogKleur": "#47322C",
"oogKleur": "blauw",
"oogKleur": "65462d",
"oogKleur": "#8dc5ef",
"oogKleur": "rgb(139.69,19)"
"oogKleur": "49403b",
"oogKleur": "Bruin"
```
At the end I converted every entry to unfiform uppercased HEX codes and looked something like this:
```
"oogKleur": "#D2691E",
"oogKleur": "#47322C",
"oogKleur": "#6074A6",
"oogKleur": "#65462D",
"oogKleur": "#8DC5EF",
"oogKleur": "#8B4513",
"oogKleur": "#49403B",
"oogKleur": "#4F1B03"
```