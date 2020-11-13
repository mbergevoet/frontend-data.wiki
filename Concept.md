# Theme
After doing some brainstorming with my support group on monday 26th I discovered I want to focus on the parking fares/rates/prices as a theme to make a visualisation about. But it's still quite hard to narrow down that theme into a good research question. There a lots of different angels you can chose about the parking fares/rates/prices. Laurens advised to make the question a comparitive question because that's the easiest to get a clear answer to since I'm only working with raw data. 

# Possible Research questions
Down here I will list all the questions that seem interesting to me and I can try to answer using the data for the coming 5 weeks. These are obiously not final and can change at any point in the proces. 
1. How different are the parking rates for private owned parking area's compared to parking area's owned by the township?
1. Where and in what city are the parking rates the most favorable compared to other cities?
1. Where in a city are the parking rates the most favorable and does it also matter what day or what time you park?
1. How are the parking rates in a certain area calculated and why are some higher/lower than in other area's?
1. Is it more common to pay for parking via mobile or card in bigger cities than smaller cities?

Out of these four questions the second one seems the most interesting to me. I've looked in to the datasets that contain data about the parking rates. At first I concluded it was very hard to actually calculate the parking rates from the data but with the help of other students (Sam and Victor) I've come to know that it's actually possible to get the actual parking rates with some calculations (these datasets are TARIEFBEREKENING and TARIEFDEEL). Also using the variable _AreaManagerId_ it should be possible to link it to another dataset which contains _AreaManagerId_ which in this case is GEOMETRIE GEBIED. This dataset contains "points" which are basicly coordinates you can plot on a map (thanks to Stan for pointing this out). With that I should be able to compare the parking rates in different area's and townships.

# Rough sketches

<img src="https://i.imgur.com/X2TZuZE.jpg" width="300"/>
<img src="https://i.imgur.com/dL3jAaO.jpg" width="350"/>
<img src="https://i.imgur.com/B3iFzLk.jpg" width="400"/>

# Concept sketches

<img src="https://i.imgur.com/CNazY7E.png" height="400"/>
<img src="https://i.imgur.com/7q2VVrb.png" height="400"/>
<img src="https://i.imgur.com/tLQD6Nf.png" width="700"/>

# New Resarch question

After some feedback and the guest lecture from the Volkskrant I felt like my research question could be changed. My question as of yet is _Where and in what city are the parking rates the most favorable compared to other cities?_. 

It changed again to _How close to the city centre can you park in different cities?_. This made it easier to make a map with all the carparks ploted on it. I also wanted to have the big cities on it but due to time constraints I wasn't able to fit it in. Some sub questions to this questions are: 
- Does it affect the parking rate the closer you can park it is?
- How high or low are the parking rates?
- What is 'close' to the city centre exactly?
- What citties/towns will I be looking at?
- Where in a city/town will I be looking?
- How do I get the coordinates?

# Final version
<img src="https://i.imgur.com/TQpTnTe.png" height="600"/> 

# Features 
- Zoomable map with dots ploted on to it representing 
- Reset map button that resets the zoom level.
- Not yet fully implementend but I wanted to have three buttons that would show the car parks with the same _areamanagerid_. This is to visualize the amount of car parks owned by one areamanager.

[Link to live demo](https://mbergevoet.github.io/frontend-data/)
