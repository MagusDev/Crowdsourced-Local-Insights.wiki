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




:pencil2: *Write the name of the student that wrote this section*

Xiru Chen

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



:pencil2: *Write here your text*

API:
- Make sure basic apis for workflow are implemented: Some important APIs are not implemented, for e.g. login, and by far we only implemented registration, so inorder to call apis that required user token, we have to register a new user each time to get user token
- Additional functional api logic :Some logic we didn't implement from api side, like calculate average score of insights, so it always return null from backend, later we added calculation from frontend
- Testing should cover more files: We have test for resources, but other files are not covered, we can extend this to all important files

Client:
- Using hypermedia and schema in Angular: We tried one api call sing related url returned from other requests, but we haven't figure out a best practice to use hypermedia for all api call in Angular, and this should be considered in the future. Schema is also not used and we have our own validation and types from client side.
- Continue implement features: User related features like login, admin, user profile view, delete, edit, and map related featres like advanced search for insights on map are not implemented yet 
- Improve code quality with ESlint: We used ESlint to check ts file quality from front end but still some issue not resolved, like we need to give specific type for every variable and still some types we're using any as type, which should be defined in the future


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


:pencil2: *Write here your text*

- Better collaboration - Since most of the time we split parts of the task and implemented individually, personally I did't contribute much on hypermedia part, and when I did documentation part I did twice - one without hypermedia change and one with hyper media change, which wasted lots of time. It's not always a good idea to split task and implement individually, some task is better to first discuss together. 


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

:pencil2: *Write here your text*

---

Easiest Difficulty:
- Documentation using flasgger : we have 22 methods (get, put, post, delete) overall and we have to provide detailed documentation for all of them. 
I used doc generator which is mentioned in the exercise to call api and get response to display as examples in documentation, which saved some time.

Hardest Difficulty:

- Hypermedia and its usage: Our API is a lot and relations between APIs is massive. It takes lots of time to figure out these and even after implementation we find some of them were well designed, for e.g. we should be able to get all feedbaks under one insight, but we designed all feedback apis under user. Also our schema mentioned some required field but some required field we originally designed like user phone number for user is missing from schema and code. We need to check really carefully when making the big hypermedia changes. Also once api is ready, I choosed Angular for  it's rich component library support for UI, but I had problems on the best practice to use the schema and url our hypermedia api provided in Angular. It still take time to investigate and refer to existing systems.


## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>



</bloquote>

</details>

---

:pencil2: *Write here your text*
*  Exercise and prroject progress are well designed, once a new exercise is done, we can apply the skill in our project
*  Instruction is clear and informative, but there are some actions (like sending email to get cert) that mentioned to be done during some exercises and this information is burried in the massive instructions, if this could be mentioned in the very begining it would be good (though some require pre requisit like first generate csr then send email, but still good to mention at begining so student may have this in mind and plan properly). 
* Some exercise is really long, and can be split into two relatively small exercises, keep the overall ddl same but add a intermedium ddl for one of them so students can better plan it (for example, exercise 3, making api available, we can seperate documentation and deployment into two exercises )

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|Reflection| 2h|| 
|||| 
|||| 
|||| 
|||| 
