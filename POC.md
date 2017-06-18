# API proof of concept

## Data obtained from the API
I am using [NASA's EONET API](https://api.nasa.gov/api.html#EONET) to obtain data about different types of natural events. My application aims to reduce climate change and some of these events are related to it. I want to connect them to the API so that in the future I will be able to show users of my application how their actions affect the problem and hopefully reduce the occurrence of some of these events.

## Initial testing with Postman
The API does not require authentication which was a plus as it allowed me to start using it immediately. My initial testing was performed using Postman. In this way I understood how the API works very fast and then used this knowledge when writing the code.

## Link to Postman collection used for initial testing
https://www.getpostman.com/collections/fa2b7c94062576c58153

## Experiment description
As asked in the assignment, I created client services to experiment with the API. The functionally that I implemented so far is:
* A search button retrieving information about all available categories of events.
* Through clicking on the different categories, the user can see more information about them and also select the category of the event they want to perform further searches on.
* Once they have selected a category, they can type in a number of days in a search field and click on a search button. 
* By clicking on this search button, they obtain a list of events from the selected category that happened not earlier than the number of days they entered in the search box.
* They can click on each of the events on the list which will take them to a page showing them details about the selected event.

## Link to experiments
https://nikolov-mitko-webdev.herokuapp.com/project/index.html#!/

## Experiment demonstration
![](https://github.com/mitkonikolov/nikolov-mitko-webdev/blob/master/public/project/demos/POC.gif)