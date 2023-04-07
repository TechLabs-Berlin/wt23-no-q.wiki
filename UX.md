# UX

### Team: 
* Alice Mendeleyeva
* Vasilisa Pugacheva

### Tools used
* Figma 
* Miro
* Notion

## UX RESEARCH

### Competitive Analysis

Some competitive analysis was conducted to investigate existing solutions to the idea. Most of the ideas are not user-friendly, or are predominantly in the US. 

A table addressing a few key details can be found [on our Notion page](https://www.notion.so/aliceemend/Competitive-analysis-adb16bf6449f46e8ba76601f68d6c6ef).


### Online Survey
The UX research started with an online survey that was distributed among various age groups. The survey was created prior to the project phase but was redistributed among a new set of participants after the project was selected for the project phase. A total of 91 participants took part in the survey. The survey included questions on bar visit habits, drink habits, payment habits, and pain points. The survey included a mix of multiple choice and open ended questions.  The results could be investigated in more detail [here](https://www.notion.so/aliceemend/Online-Surveys-bb53e1d49d87493a8c74beeecf2ef9eb).

<img width="752" alt="Untitled" src="https://user-images.githubusercontent.com/66631954/230596720-69da3a28-398b-4bb3-ac97-0bd2a6f6a765.png">

As we can see from the survey, the most frustrating things are related to someone cutting the line in front of you, not getting the change back, bartenders not paying attention, and just the business of the bar.

### Interviews
Following that, we conducted qualitative research with bar-goers and bartenders. We conducted structured interviews where we asked bar-goers if they prefer to pay separately or go rounds, cash or card if they typically order the same things or try new ones, and what is frustrating about the whole process. As for bartenders, we asked them about the main challenges on the job, how they speed up work if needed, and if they can easily remember the order of drinks they have to prepare.

In-depth notes of interviews can be found [here](https://www.notion.so/aliceemend/Interviews-7287d32df54640a392dc1da87b56664f).

### Research Synthesis (Affinity Diagram and User Personas)
Based on both qualitative and quantitative research, we created an affinity diagram, where we identified key topics based on individual points we could identify.

<img width="937" alt="affinity_diagram" src="https://user-images.githubusercontent.com/66631954/230598272-76972c09-7ffc-47dc-9a8f-e28a946de462.png">

5 overarching clusters were identified:

- Bar’s hospitality and workflows
    - Difficulties in workflow and cocktail making
    - Staff memory capacity
    - Efficient bar workflow
    - Hospitality/customer service
    - Conversations with bartender
- Demographics
- Bar as location
    - Bar atmosphere
    - Bar as a “comfort zone”
- Customer fears and pain points
    - Wardrobe and keeping items safe
    - Customer pain points
- Ordering and payment

Consequently, we created two user personas based on common pain points and interview results.
<img width="1274" alt="user_personas" src="https://user-images.githubusercontent.com/66631954/230598399-fcfea3f0-755f-423a-ade0-7a1d64812109.png">

You can see the work completed [on our Miro board](https://miro.com/app/board/uXjVPpHEsRM=/).

### Customer Journey Map
We also created two customer journey maps, both for a bar-goer and a bartender, but at this point due to time constraints we had to decide who is going to be the persona we are going to build our prototype for. At this point we decided to focus on a bar-goer, and focus only on the customer experience. We did not build the bartender facing part of the app, nor did we conduct further research on it.

<img width="658" alt="customer_journeys" src="https://user-images.githubusercontent.com/66631954/230598657-e668b8d7-a55a-46e3-80f6-cb179a6cfe5f.png">

### User flow process - part 1
The next step was the real challenge for us. We started to draw the actual comprehensive user flow based on all the features we wanted to implement and realized that we want to include too much in there. Our first journeys included everything: from finding a bar on the map to scenarios when users may choose if they want to do a part of the process offline, which ended up in having a lot of branches to our journey (screenshot of work in progress below).
<img width="390" alt="features" src="https://user-images.githubusercontent.com/66631954/230598821-fd33d662-3f53-4120-a58f-de6c99ac81d7.png">
<img width="1110" alt="user_flows" src="https://user-images.githubusercontent.com/66631954/230598828-12c20448-eea0-4a8e-9ae5-1837343e533f.png">

### Impact vs Effort
At this point, our mentor suggested that we prioritize our solutions using the “Impact versus Effort” framework. We had another look on our affinity diagram, personas and customer journey map and started selecting different pain points that we identified. 

**Brainstorming:**
<img width="1179" alt="Brainstorming" src="https://user-images.githubusercontent.com/66631954/230598991-b23c84b6-17c5-4789-83d8-25a429058686.png">

**Impact vs Effort framework:**

<img width="594" alt="impact_effort" src="https://user-images.githubusercontent.com/66631954/230599037-9ca233b3-76b7-46cc-9d40-6d0dcb0ddba0.png">

As can be seen from the diagram, using this exercise, we identified low-hanging fruits and decided to implement the three must-have features that would have a high impact on our users by solving their problems, but at the same time require low effort from the developers’ side, which was important given the time-constraints of the project.

### User flow process - part 2
Following the previous exercise, we narrowed our decision down two two possible user flows as you can see below or in more detail on Miro and proceeded to UX Design process.

**Queueing + ordering flow**
<img width="1304" alt="queue_flow" src="https://user-images.githubusercontent.com/66631954/230599355-e7240af2-4cd8-443b-a0f5-0ff913f23cf7.png">

**Queueing + ordering + payment flow**
<img width="1222" alt="queue_order_pay_flow" src="https://user-images.githubusercontent.com/66631954/230599366-f6dcd4b0-1522-4340-a3d0-2b88d7111b9e.png">

## UX DESIGN

### Pen and Paper Sketches
After completing Customer Journey Map, we also decided to meet in person to sketch some ideas and brainstorm before finalising the user flow. You can see some of our sketches [here](https://www.notion.so/aliceemend/Pen-and-Paper-Sketches-07a4292cac9a4cc1a2228d6db594a3c5).

> After all the research was completed, we begun sketching out the flows on Figma.

### Low Fidelity Wireframes
- [Figma: Wireframe 1](https://www.figma.com/file/qKJ4bVh0zdUsXIR3gWyLXf/USER-FLOWS?t=GKIALRomMNVrV9vk-0)
- [Figma: Wireframe 2 ](https://www.figma.com/file/qKJ4bVh0zdUsXIR3gWyLXf/USER-FLOWS?node-id=44-2&t=GKIALRomMNVrV9vk-0)

### AB Testing
We still were unsure if we want to have only a virtual queue feature where the user would scan the app to queue virtually and order offline, or the user would be able to order their drinks online and pay at the bar, so we decided to craft an AB Test to address our assumptions: which is a more important “waiting” problem for the customer? Is it to wait for your turn to order, or to wait for the drink to be made?
<img width="807" alt="hypotheses_AB" src="https://user-images.githubusercontent.com/66631954/230600018-e967b562-6760-49e5-b261-0d874433e569.png">

To test our assumptions, we conducted a total of 8 tests using our medium fidelity interactive prototypes as linked above. To validate our hypothesis we needed to have at least 70% of people prefer one of the two. Our test showed that 7 out of 8 (87.5%) people preferred the flow where they would order the drink online, rather than queuing online and then ordering offline since this requires too much switching between the tasks and therefore overcomplicates the process. Detailed report of the AB test can be found [here](https://www.notion.so/aliceemend/Usability-Test-5aa9cef3e2ec43d6ab7fa7c01ff70861).

In the end, due to time constraints, discussions with our team and feedback received from users, we decided to not only go for the “order online” but implement the payment through the app. At the same time, as in Berlin very often it is not possible to pay by card, people might be carrying cash out of habit, so in the final design we added an option to pay with cash as well, on the order summary page. At the end, users can also evaluate if they liked the drink so that our AI mechanism could give them recommendations for the next time.

### Final Design
There were several versions of the design created. Original version used some of the colours from the logo. After creating the first version, following mentor’s feedback we redesigned the pages after ordering and then we asked for some feedback from the team, the mentor and some other people regarding the copy and colours. 

[Figma: Medium Fidelity Prototype](https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2Fhcvwsz0WPOz9Ad9eYQC7AZ%2FMedium-Fidelity-Prototype%3Fnode-id%3D0%253A1%26t%3DNRSrn1AjAfu6ChWW-1)

Although the general consensus was fine regarding the colours used, it was discussed that these colours are too light and don’t evoke a “bar feeling”. Therefore, these were redesigned later on. Following a general consensus from the team, we proceeded with the candy gradient version which was extracted from the cocktail icon on the logo (for Logo brainstorm see [here](https://www.notion.so/aliceemend/Logo-ideas-b53b11a4a061411db903b3a6891ea31d)).

<img width="716" alt="mf" src="https://user-images.githubusercontent.com/66631954/230600507-6b283bed-deac-4d97-be68-4c5edcbb7c4f.png">

<img width="481" alt="palette_components" src="https://user-images.githubusercontent.com/66631954/230600556-2c53f9ef-3a55-4ac4-8d9b-72f07b92d25c.png">

### Prototype
The user story for the working [prototype](https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Fproto%2Fhcvwsz0WPOz9Ad9eYQC7AZ%2FMedium-Fidelity-Prototype%3Fpage-id%3D135%253A6806%26node-id%3D135-9129) that would need to be completed is:
> You are at a bar with 2 friends - you want to order all together from your phone. You as a group want to order 2 Augustiner Helles and then a Moscow Mule. After you put these in your cart, one of your friends changes their mind about Augustiner Helles and asks you to order BRLO IPA instead. You want to place the order, add a 10% tip, and pay by card. After waiting and picking up your drinks, you give a rating. 

## Final thoughts
### Alice
I think for me, this whole project phase just reaffirmed the importance of UX and UX research particularly. It also showed that it's important to start small and build from that onwards, while keeping the main purpose of the app/product you want to create. If the whole process of project phase would be structured differently, with UX having the first 4 weeks to explore the problem and just discussing with teammates regarding capabilities, everything would have worked much better and in sync. We had to work faster to deliver ideas to Web dev to code the product as fast as possible. There were a lot of mismatches in UX work and Web dev work just because Web dev started to Code without us finalizing on which issues we will tackle and how will that interface look.
### Vasilisa
There are several takeaways for me. The first one seems obvious: you have to keep in mind what problem a user has and not what solution you already have in mind (this is why it is called User Experience, huh?).  I could actually grasp it once I wrote an initial user statement that contained the wish to have an app that would help (of course the user doesn’t want our app, they want not to queue, and that is!). The second takeaway is prioritization. There is a temptation to collect all the ideas in one flow, but the resources are always limited and the problems are actually specific enough to address them in a simple and concise flow. 