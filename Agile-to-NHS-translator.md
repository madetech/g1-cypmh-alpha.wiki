# Agile to NHS translator (and vice versa)

This page explains words typically used in agile teams and those also used within the NHS, it is designed to enable clear communication between both sides!

 *We will continue to add to the list as more terms come up*

> [This](https://www.youtube.com/watch?v=502ILHjX9EE&ab_channel=HenrikKniberg) is a really good video explaining a lot of Agile terms from the view of a product owner (and other stakeholders) - if you have 15 mins to spare, its a great watch for understanding the big picture without loads of jargon 👏


# Meetings etc
| Agile term | NHS term | Explanation in plain english |
|--|---|--|
|Ceremonies/Rituals|NHS TERM| The agile term for regular meetings with specific goals/purposes. Examples of ceremonies are [Standup](#standup), [Backlog Refinement](#backlog-refinement), [Showcases](#showcase), [Retros](#retro) |
|Daily Standup| NHS TERM| <a name="standup">Quick morning meeting with entire team to discuss progress the previous day, plans for the day and any blockers (things that could slow progress on those plans)</a>. Literally held standing up, so that it never takes more than half an hour (ideally a lot less!)|
|Sprint| NHS TERM | <a name="sprint">Short (usually 1, max 2) weeks period of work where teams work on small chunks of work and deliver a [vertical slice](#vertical-slices) of the finished product at the end of. </a>|
|Sprint Planning| NHS TERM | A [Scrum](#scrum) meeting held with the entire team at the start of every [sprint](#sprint) to decide on specific goals for that sprint based on the [backlog](#backlog)
|Showcase| NHS Term| <a name="showcase">A meeting held at the end of each [sprint](#sprint) to demonstrate what we have achieved to the team and key stakeholders from the NHS. </br><small> Showcases will usually feature visible progress - eg a new (small) feature on a web page, known as a [vertical slice](#vertical-slices). Having key stakeholder input in showcases is **essential** for making sure the project is going in the right direction</small></a>
|Retro| NHS TERM |<a name='retro'> A 'Retrospective' - a meeting looking back at a period of work (usually a 1-2 week [sprint](#sprint).) The aim of a retro is to facilitate conversation within the team to see what went well and what needs improvement. Retro's are **judgement free zones** and rely heavily on the [prime directive](#prime-directive)</a> |
|Backlog Refinement| NHS TERM| <a name="backlog-refinement">A meeting to look over the [backlog](#backlog) with team members and stakeholders focused on re-prioritizing, rejecting, editing or breaking down planned features based on feedback or changes in requirements. </a>|
|Kickoff| NHS Term |<a name="kickoff">A short session at the held when starting work on a [card](#cards). In it the developers will discuss with the [Product Owner](#product_owner), the *who* and *why* of the [user story](#user_story), along with the expected [acceptance criteria](#acceptance_criteria), and any changes to the [definition of done](#definition_of_done) required to deliver the need</a>| 
<br>

# Useful terms and concepts

| Agile term |  Explanation in plain english |
|--|---|
|Prime directive|<a name="prime-directive">The understanding in a team that: **"Regardless of what we discover, we understand and truly believe that everyone did the best job they could, given what they knew at the time, their skills and abilities, the resources available, and the situation at hand."** - going into a [Retro](#retro) with this in mind allows us to make it a positive experience about *learning and growing* as a team rather than assigning blame or complaining.</a> | 
|Backlog|<a name="backlog">A queue of [User Stories](#user_story) in the order of NHS/User priority. It is used in sprint planning to decide what the goal of each sprint should be. If using [Kanban](#kanban), tasks will be picked up from the front of the backlog. The backlog is flexible and can change throughout the project (see [backlog refinement](#backlog-refinement)).</a>| 
|Vertical Slices|<a name="vertical-slices">Small, well defined features that can be delivered through the entire tech stack in a fairly short time period - eg. a button on a web page which, when clicked, adds information to a database. </br><small>These are in contrast to working on a website separately to its back end logic and database. One of the benefits of vertical slices is the progress is generally visible to everyone, not just developers - great for the Sprint [Showcase](#showcase)!</small></a>
|Scrum vs Kanban| Two of the most popular agile working methods to manage the workflow through the project. </br><small>See [Scrum](#scrum) and [Kanban](#kanban) below for info on each</small> |
|Scrum|<a name="scrum">The most common method, a highly structured model where work happens in timeboxed iterations called [sprints](#sprint). Each sprint has defined goals from the [backlog](#backlog), the sprint ends with a [showcase](#showcase) and we move onto the next sprint.</a>| 
|Kanban |<a name="kanban">A method for managing and improving the flow of work on a project - A Kanban board is a glorified (but very effective) to do list. It consists of several lists, eg:<li> To do (prioritized [backlog](#backlog)) <li>In Progress <li>Done <br>Lists contain 'cards' which are essentially to do items from the [backlog](#backlog). [Cards](#cards) are continuously moved across the board as they are worked on and completed. There is a defined limit on how many cards can be in each column to prevent overloading the team. Once a card is complete, it is moved into the **Done** list and the card at the top of the **To Do** list is picked up. One of the core principles of Kanban is the identification and reduction of waste. This can be taken to extremes (see [six sigma](https://en.wikipedia.org/wiki/Six_Sigma)), but waste-focused retros can be useful.|
|Cards| <a name="cards">Items in the [backlog](#backlog). ie. To Do list items or features that developers 'pick up' and work on.</a> Each card documents a User Story, and all the information for developers to build the software to deliver that [Value](#value), as well as the [acceptance criteria](#acceptance_criteria) (the start and stop conditions of the value.) They represent the core form of communication (and documentation) in agile projects.</a>|
|User Story|<a name="user_story">The unit of delivered [value](#value). They document the who, what and why of the need, usually takes the for of ```As a (User Type), I want/need a (feature), so that (benefit).``` The benefit should relate the value to a greater need. User stories can also take a more abstract form (without so much detail) to define an [Epic](#epic). Stories are carefully designed to take a small amount of time to deliver, so that the amount of work lost if they guess made (regarding the value) was [wrong](#failure).</a>|
|Value|<a name="value">Rather than functionality we usually discuss value. This pushes us to focus on the why, rather than the how. Rather than have a [story](#user_story) that documents a button on a page, we would talk about the user needing to get from one page to another, leaving the designers and developers to discover the best for of implementing that navigation.</a>|
|Epic|<a name="epic">A collection of user value grouped under a top level user story. Usually orders of magnitude larger than a story (if a story is agreed to usually take 3 days, the epic may take a month to deliver)</a>|
|Fail often, fail fast|<a name="failure">In Agile failure is seen as a good thing. We aim to fail as often as possible, as quickly as possible, and learn from each occurrence. This learning may take the form of technical, design, process or organisational.</a>|
|Iterative development|We often focus on delivering the smallest possible change to the system that solves the problem set. This allows us to make mistakes that don't cost a lot. It also means that we always focus on only building need/value rather than functionality. After making a change we may decide that additional functionality is required, and we will then build upon, and hopefully improve, the previous version|
|Test Driven Development|<a name="tdd">TDD is a form of development that ensures that delivered code is inline with a story's [acceptance criteria](#acceptance_criteria). Before a developer writes any code, they would create a test which proves that the change meets the agreed criteria. They would then create the change to make that test pass. They may also create tests that prove that the code fails in an acceptable way if expected conditions are not met.</a>|
|Acceptance Criteria|<a name="acceptance_criteria">Agreed as part of [kicking off](#kickoff) a card, the ACs define the boundary of the functionality to be delivered. They are usually fairly technical, and will feed into the initial [tests](#tdd) for the story.</a>|
|Definition of done|<a name="definition_of_done">A phase wide agreed set of expectations. These expectations might take the form of non-functional requirements (such as security, auditing etc) or code metrics such as quality, style, complexity and test coverage. They are based on what the customer requires/feels is important for the whole project. They can be adjusted at a card level.</a>|
</br>

# GDS Alpha & Beta Project Stages explained
| Agile term | NHS term | Explanation in plain english |
|--|---|--|
|Alpha| NHS TERM| The initial stages of prototyping an idea and getting initial feedback from users. At the end of the Alpha, you should be in a position to decide which of the ideas you’ve tested are worth taking forward to Beta and build something for real|
|Private Beta| NHS TERM | Once you have started building something as a result of the alpha phase you can release it to *private beta*, this involves inviting a limited number of people to use your service so you can get feedback and improve it.| 
|Public Beta| NHS TERM | Once you've improved a service based on feedback from the private beta and are confident you can run it at scale, you take an assessment to move into *public beta*. Here you can gather data on how successful the service is based on the success metrics you identified in alpha and iterate to improve based on these metrics. | 
|MVP|NHS Term| A Minimum Viable Product represents the smallest possible amount of functionality to meet the intended users' needs. This doesn't mean it isn't complete, it will be a fully functional delivery, but it may be focused on the set of things that are required to validate the work/idea.|

# NHS terms and conventions 
| NHS Term | Explanation |
|--|--|
| NHS term | Explanation |

