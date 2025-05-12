# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



Mohammad Abaeiani

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

While developing the client we encountered some issues which we could improve later in the API, these include:
- exposing a public identifier instead of id for the insight and feedback resources
- Improving authentication mechanism to support login with time limited tokens
- testing image handling and adding this to the client
- Adding user management to the client application

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


I would limit the number of resources we implemented, while having more resources than the course needed helped us get closer to our desired product it was not easy to cover everything implemented with the course scope(test coverage, code quality, client coverage, etc.) and it got time consuming for no reason.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

In the parts I've done the most difficult one was to deal with authentication and design a workflow which can be tested and implemented in the client without breaking the rest principles (preserving the statelessness).

I also designed most of the test units which was not difficult by itself but when it came to testing certain parts of application like hypermedia it got a bit tough and there were parts of the application which was not covered no matter what we tried.
easiest part of the project was designing the database and working with ORM which was just turning a model table into code.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The course started incredibly, and the first two exercises were well designed and gave lots of knowledge about how API works and how REST APIs are designed and introducing great tools and concepts to launch our own API. But on the other hand, the last two exercises were not so well designed, and they were dependent on stuff which were out of our control, and it made them frustrating to complete without gaining much knowledge for those parts.
The last exercises also did not overlap well with the course project scope, while they introduced some concepts they didn't go deep in any of them, If I were to redesign them, I would choose just a few concepts and introduced them more deeply (like security concerns) and made them easy to test locally without depending on external sources.

The project itself was well designed and demanded to implement the best practices of a web program and the progression was also well designed and showed how to implement a system step by step

---

## Use of AI

---

In some parts which were not related to API itself I used GitHub copilot using Claude sonnet 3.7 to generate some configurations(like dockerfile, nginx config and supervisord config), In other parts of the project it was mainly used for debugging and spotting the source problem for the code but I fixed the bugs myself.
It was also used to do some repetitive tasks like generating unit test templates which were modified heavily to have high coverage over the application

---

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
