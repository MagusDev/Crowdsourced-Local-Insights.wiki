# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The CrowdSourced Local Insights API offers functionalities for people to submit insights with locations on map,
and also retrieve insights submitted by other people on map. This API makes use of crowed sourcing method
and manages insights efficiently. The submitted message will be aggregated and go through 
specific algorithms to decide whether and how to be displayed on map.People don't have to log in to view the insights 
on map, but only logged-in users are able to submit/ delete/ comment/ report error on insights.
Main features for the API are listed below:
- Submit insight
- Delete insight
- Advanced search for insights
- Comments on insight
- reporting fake on insight
- Flag outdated insights
- Notifications to users
- Individual submission history
- Submission details

The API could exist as part of: 
- City Street Fix system: User can report an issue on specific location, for e.g. a traffic light is broken, and the 
related department could be contacted and fix this then.
- Global health map system : User can report Covid 19 cases and check rela time news related to it. Also report fake 
news on the map
- Localized Experience Sharing: User can add a service on the map, for example a newly opened restaurant, and later collect
rating from people's comment.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API permits users add/retrieve insights on map. 
- ### Insight Entity
```
{
id: string,
title: string,
description: string,
longitude: number,
latitude: number,
image?: any,
create_date: Date,
submitted_by: string,
status: enum,
is_active: boolean
}
```
The id is a global unique id autogenerated by system for each insight. The title and description
is filled by user with character length restriction. Longitude and latitude are locations on a map 
coordinate system. Image is optional, user can choose to upload a image from the location to provide 
better insights.submitted_by is the userid who submitted this insight. The create_date is system generated date based on when the insight is submitted.
Status include multiple value showing the current insight status. is_active is to indicate if the insight
is outdated or fake, system will deactivate these insight.

- ### Insight Status
```
{
 SUBMITTED = 0,
 APPROVED,
 REJECTED,
 PENDING_RESOLVE
}
```
PENDING_RESOLVE is a status that when this insight is reported as fake or outdated. System should
handle this based on specific algorithm.
- ### User Entity
```
{
id: string,
name: string
}

```
- User can also receive notifications for any changes on their submitted insights. 
### Notification entity:
```
{
id: string,
user_id: string,
insight_id: string,
description: string
}
```
There should be user and insight related to this notification
- User can view submitted insight history. This return a list of insights searched by
current user ID.
- User can add comment on other people's insight, and all the comments under this insights can be
retrieved.
### Comment Entity
```
{
id: string,
content: string,
insight_id: string,
created_by: string,
created_date: string
}
```
The content is comment content. It also associate insight and user_id by insight_id and created_by field.
### Report Fake
- User can report fake insight
```
{
id: string,
insight_id: string,
report_type: enum,
report_by: string
}
```
The id is the report id, insight_id indicates the insight user reported, reported by specify
the user, report type is an enum, in this case it's value is "FAKE"
- User can report outdated insight
### Report Outdated
```
{
id: string,
insight_id: string,
report_type: enum,
report_by: string
}
```
The is is the report id, insight_id indicates the insight user reported, reported by specify
the user, report type is an enum, in this case it's value is "OUTDATED"

### Key Concepts and Relations Diagram
![alt text](uploads/448d6edbd82d4784e9aff04dcbb1c60c/api_diagram.png)
---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

### Use Case 1 (Localized Experience Sharing)
The first use case of the API is to provide a user client to show nearby insights on the map and also be able to leave messages at the current location. The user can have access to a shared experience of the other people going to a place and also read recommendations, tips or reviews of a place. 

The difference of this client with a conventional map applications is that it is more localized and for that it doesn't focus on businesses but the human experiences itself.

### Use Case 2 (Local recommendation service)
The data provided with our API can be used in recommendation services, when a user enters an area they can ask a recommendation application about possible activities and our API will provide the local data to the application and they can run some NLP analysis on the data to do recommendations.

### Use case 3 (AR physical geo-based tutorials/puzzles)
As a more advanced case for this API use, users can combine a set of messages to provide area wide puzzles or tutorials and it can be represented in AR (needs modification to acquired data and additional hypermedia controls).

### Use case 4 (Local Crowdsourced News Platform)
A crowdsourced verification system can be added to the API (additional endpoints/hypermedia controls) to verify people stories and provide access to local news around a city or large area. This could provide useful in critical situations (for example pandemic, crime, natural disasters) where news agencies couldn't provide real-time coverage over event of wide area. 



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



### Google Places Insights API
[link](https://developers.google.com/maps/documentation/places-insights/overview)

This API is an advanced representation of a geo-insights API which provides advanced filtering and different analysis for businesses and places. It is a pure REST without hypermedia controls. The target of this API are mostly businesses and places(restaurants, parks, hospitals, etc.)
The similarity of it to our project is the location based insights.

The API has detailed documentations and it supports a request containing a circle with radius or a custom polygon, it also includes different filters as mentioned.

a simple request is shown as below:
``` powershell
curl --location 'https://areainsights.googleapis.com/v1:computeInsights' \
--header 'X-Goog-Api-Key: API_KEY' \
--header 'Content-Type: application/json' \
--data '{
  "insights": ["INSIGHT_COUNT", "INSIGHT_PLACES"],
  "filter": {
    "locationFilter": {
      "circle": {
        "latLng": { "latitude": 51.508, "longitude": -0.128},
        "radius": 200
      }
    },
    "typeFilter": { "includedTypes": "restaurant" }
  }
}'
```

A client which uses this API is Google maps application.
Also in our research we found that Health map also sends requests to google maps API.


### OpenStreetMap API
[link](https://wiki.openstreetmap.org/wiki/API)

This is a pure REST API which provides users with geographical data as nodes, ways and relations. Users can filter data using bounding box queries and also can edit data using CRUD endpoints. The API also provides users with version log of each element.

A use case for this API is [MapQuest](https://www.mapquest.com/) which uses the OSM data for its interface.

### Health Map
[link](https://www.healthmap.org/en/)

This is a location based crisis website that the was close to a potential use case of our project, However, after further analysis we found that it does not provide an actual API related to our project. The API just uses news sources and maps them to location.

### FixMyStreet API
[link](https://www.fixmystreet.com/)

This website uses location-based reports for street related problems (Like paving slabs or street lighting), it uses Open311 standards and is a hypermedia REST (with ability to change the state of reports). This is also a potential use case for our API but with an specific standard for governmental report.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Brainstorming| everyone|1h| 
|Finding similar APIs|Xiru & Mohammad|1.5h| 
|Writing API description and main concepts|Xiru|2h| 
|Writing use cases and related work|Mohammad|1.5h| 
|||| 