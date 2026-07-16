# Welcome to the Mobile App wiki!

**Purpose:**
This document serves as a structured record of our weekly meetings, capturing key discussions, attendees, decisions, and action items. By maintaining a clear and organized log, we ensure transparency, accountability, and continuity across our team’s activities. This meeting will be help on every Thursday in a week. 

**Scope & Accessibility:**
The minutes of each meeting will be documented and uploaded to the respective repository’s Wiki tab for easy reference.
This documentation is publicly visible to maintain openness and facilitate collaboration.

---
## Table of Contents  
- Every Thursday at 12 PM PST our Mobile App Team level meeting has been scheduled.

<details>
<summary>Meeting - 07/09/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- John shared updates on Task 295, which has been completed and closed.
- John is currently working on Task 293, focused on allowing users to customize or manually enter location input.
- Team reviewed the Create Help Request location flow and discussed how location is currently handled in the UI.
- Discussion clarified that the manually entered location is currently treated as a text/string field rather than being mapped to a full coordinate-based payload.
- John confirmed that the location input is mainly implemented at the UI level and should work as a string field for request creation.
- Drashti will follow up with Karthik and other inactive members who are not attending weekly meetings.
- John confirmed that new contributors may need support during setup because the Mobile App environment is less straightforward than the Web App setup.
- No major blockers were reported, and the meeting concluded with plans to continue onboarding follow-up and location-related development.

---
</details>

<details>
<summary>Meeting - 07/02/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- Drashtii followed up with Karthik regarding meeting attendance. Although he confirmed he would join, he was unable to attend. Another new contributor is still completing the Mobile App development environment setup due to Mac-related issues.
- John provided updates on Tasks 292 and 293, confirming that both tasks have been completed. 
- John demonstrated the newly implemented pagination feature for request lists, currently available for the Admin view and ready for future extension to other request screens. 
- Team reviewed the implementation of Create Help Request location handling using OpenStreetMap integration. 
- Discussion identified an issue where some locations cannot be selected or modified after being entered. The team agreed that users should be able to manually edit the location field if the desired location is not found. 
- John agreed to update the location input to allow manual editing while retaining the map-based search functionality. 
- Team confirmed that the overall location feature is functioning correctly apart from the manual editing limitation.
- Rashmi shared that her primary focus remains on the Web Application and providing support for Java backend tasks when needed.
- Rashmi informed the team that she may be unavailable for the following week's meeting due to other commitments and will notify the group if she cannot attend.
- No major blockers were reported, and the meeting concluded with plans to continue refining request creation and location functionality.

---
</details>

<details>
<summary>Meeting - 06/25/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- Rashmi shared that she contacted additional Web App developers to encourage participation in the Mobile App meetings, although attendance remains limited
- John confirmed completion of Task 288 and demonstrated the latest Mobile App implementation, including the updated My Requests screen and request management features. 
- Team reviewed the implementation of pagination for request lists using backend page and size parameters, with plans to support infinite scrolling or page-based loading in the mobile UI. 
- John explained that the mobile application currently displays only the first page of request data and discussed enhancing navigation for large datasets similar to the Web Application. 
- Team discussed Create Help Request enhancements, including support for editing request information and future improvements to request location handling. 
- Discussion on replacing the current free-text location field with a more structured location solution once backend APIs are updated, while temporarily continuing to use address strings. 
- John demonstrated additional Mobile App UI updates and confirmed that most new screens closely mirror the Web Application while remaining optimized for mobile devices. 
- Team reviewed pending API issues affecting request updates and noted that some save operations still require backend fixes before final validation. 
- Drashti reminded the team to respond to the participation poll and announced an upcoming engineering Q&A session covering AWS Lambda and backend development topics. 
- Team discussed continued efforts to recruit QA testers and additional developers, along with cleaning inactive members from the Mobile App communication group once administrative permissions are updated. 

---
</details>

<details>
<summary>Meeting - 06/11/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti
- Karthik

### Topics Discussed:
- Team welcomed Karthik as a new Mobile App developer and discussed the onboarding process.
- John provided an update on Task 288, confirming completion of the assigned API integration work.
- Team reviewed the current beginner task and agreed that Task 290 should become the primary onboarding task for new developers, replacing the older setup task where appropriate.
- John explained the Mobile App development environment setup, including installing the Expo framework, configuring Android/iOS simulators, and offered to assist Karthik during the setup process.
- Karthik was encouraged to contact John directly or use the team WhatsApp group if any issues arise while completing the onboarding task.
- Team discussed migrating day-to-day communication from WhatsApp to Slack, and John agreed to add Rashmi and Karthik to the Mobile App Slack workspace.
- John clarified that the Mobile App will not implement the administrative analytics dashboards and graph-based reports, as those features are better suited for the web application.
- Team agreed that the Mobile App will focus on essential administrator functionality, including Beneficiary Dashboard, Volunteer Dashboard, request history, and user-facing features, while excluding infrastructure and analytics dashboards.
- Karthik will begin working on the onboarding task and continue contributing after completing the environment setup.
- No major blockers were reported, and the meeting concluded with plans to continue onboarding new contributors and simplifying Mobile App scope.

---
</details>

<details>
<summary>Meeting - 06/04/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- Rashmi provided an update on coordinating Mobile App activities alongside ongoing Web App support and continued tracking of project issues.
- Team discussed pending backend API updates related to country codes and personal information, noting that changes to database values may require API modifications before frontend integration.
- Discussion on the integration status of Profile Skills, My Requests, and Request Details APIs, with emphasis on replacing hard-coded request information with dynamic data retrieved using Request ID and User ID.
- Team confirmed that additional request fields are still pending from the backend before the Edit Request functionality can be fully completed.
- John shared progress on the new Identity Provider (IDP) authentication branch, which supports Google Sign-In, Facebook, and LinkedIn authentication using a separate Cognito User Pool for testing.
- Discussion on challenges with duplicate user creation when users authenticate through multiple identity providers, and the need to update backend user creation APIs before merging the new authentication flow into the main test branch.
- John agreed to share the IDP test branch with Rashmi for testing and review once additional integration work is completed.
- Team discussed new Admin Analytics APIs for dashboards but agreed that many dashboard visualizations may be more appropriate for the web application than the mobile app due to screen size limitations.
- Current development priorities remain integrating My Requests, Request Details, Profile Skills, and other user-facing APIs before expanding administrative functionality.
- Drashti requested future demonstrations of the latest Mobile App implementation during meetings to better track project progress while her development environment is being reconfigured.

---
</details>

<details>
<summary>Meeting - 05/28/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- John provided an update on Task 281, which is functionally complete but currently blocked while waiting for backend APIs related to personal information and additional request fields.
- Team discussed the current integration status of My Request, All Requests, and Get Request APIs in the mobile application.
- The Edit Request functionality is partially implemented, allowing users to update the subject, description, and category-specific additional fields, while core request properties such as category remain immutable after creation.
- Discussion on pagination support within request APIs using page and size parameters for efficient data retrieval.
- Team reviewed admin-related APIs and agreed that advanced analytics and dashboard features are primarily intended for the web application rather than the mobile app due to UI complexity.
- John discussed volunteer profile enhancements, including support for skills and general categories, and noted that backend updates are required to properly handle volunteers without assigned categories.
- Drashti provided an update that she has continued coordinating with Project Managers to recruit additional Java developers, mobile developers, and QA testers, and expects further updates after the next Project Management meeting.
- Team discussed opportunities to contribute to the Java backend once time permits, particularly for Request and Volunteer microservices.
- Clarification was provided on the volunteer onboarding workflow, where profile completion progresses through multiple backend-managed stages before users can fully access volunteer features.
- No major blockers beyond pending backend APIs were reported, and the meeting concluded with plans to continue frontend integration as backend services become available.

---
</details>

<details>
<summary>Meeting - 05/21/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- John demonstrated the AWS API Gateway and Lambda architecture used by the backend, explaining how Java- and Python-based Lambda functions are integrated with API Gateway. 
- Discussion on the Speech-to-Text translation Lambda, which uses Google Cloud Translation API to translate text from a base language (English) into a selected target language
- John walked through the implementation of the new Contact Us API, explaining how requests are routed to different email groups (e.g., HR or Leadership) based on the selected inquiry reason. 
- Demonstration of creating a new API Gateway resource, configuring POST methods, enabling CORS, connecting Lambda functions through proxy integration, and deploying APIs to a stage. 
- Team discussed the use of Amazon Cognito authorization for securing APIs and when endpoints can temporarily be left unauthenticated during development and testing. 
- Rashmi provided an update from the Project Managers meeting regarding efforts to recruit additional mobile developers, Java developers, and QA testers; however, finding available contributors remains challenging. 
- John encouraged team members to contribute to the Java-based Request and Volunteer microservices, noting that additional backend APIs are needed to support upcoming mobile app features
- Discussion on setting up the Java backend development environment, including application configuration, database connectivity, and collaboration with the Volunteer Team for onboarding. 

---
</details>

<details>
<summary>Meeting - 05/07/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- Drashti shared an update from the Project Managers meeting regarding the need for additional QA testers and mobile developers. A formal report outlining the team's status, requirements, and resource needs will be prepared and submitted for review.
- John completed the Sign-Off API integration, including account removal from both Amazon Cognito and the application database by reusing backend logic from the web application.
- John noted that implementing the Sign-Off functionality also resolved several related UI and application logic issues.
- Rashmi is primarily supporting the MVP release for another project but continues to monitor the Mobile App project and assist with testing when needed.
- Team discussed the current project roadmap, with the Web Application release taking priority, followed by the Mobile App release once backend APIs are finalized.
- John shared that he has accepted a job offer in his home country and may relocate around August, while continuing to look for opportunities in the United States.
- Team discussed React Native job opportunities and the importance of expanding cloud skills, particularly AWS services such as Cognito, Lambda, API Gateway, and Python-based serverless development.
- Rashmi offered to help John learn additional AWS services and suggested scheduling a future knowledge-sharing session focused on AWS architecture and backend services.
- No major project blockers were reported, and the meeting concluded with plans to continue development and prepare the team resource request.

---
</details>

<details>
<summary>Meeting - 04/30/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Akash completed the State API integration and updated the UI to align with the latest web application behavior.
- Next development task will focus on implementing the automatic subject creation feature, similar to the functionality available in the web application.
- John completed work on the metadata API for the Help Request form, enabling a dynamic form that changes based on selected help categories.
- Drashti reported that recruitment messages for additional developers and QA testers have not received any responses and plans to raise the requirement during the Project Management meeting.
- Team discussed the current translation infrastructure supporting 12 languages and reviewed the language documentation available in the project Wiki.
- Akash proposed creating an NPM package to centralize translation resources so both the web and mobile applications can reuse the same language files.
- Akash explained that the existing Python translation script automatically generates translated JSON files from the English base files into supported languages, making it easier to maintain translations.
- Team agreed that only functional application pages require translation in the mobile app, while static pages (e.g., Privacy Policy and Terms of Service) can remain managed separately in the web application.
- Discussion on further separating translation files by feature (profiles, categories, static pages, etc.) to simplify maintenance and future integration with the shared translation package.
- Team agreed to create follow-up tasks for translation refactoring and continue improving localization support across both web and mobile applications.

---
</details>

<details>
<summary>Meeting - 04/23/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Drashti informed the team that she missed the previous meeting due to contributing to another group's MVP release, which is currently a high-priority effort.
- John shared that recent work included completing updates related to the Admin Dashboard and data analytics features.
- Akash completed testing of the Speech-to-Text integration and reported approximately 88.1% transcription accuracy compared to the original audio.
- Audio file size is no longer an issue, with one-minute recordings remaining around 2.2 MB, well within the upload limit.
- Akash updated the User Request page UI to correctly display the full transcribed text, resolving the previous description box truncation issue.
- Team discussed the continued need for additional mobile developers and QA testers to support ongoing development and testing.
- Drashti will post another recruitment message in the organization groups to attract more developers and QA volunteers.
- No additional blockers were reported, and the meeting concluded with plans to continue testing and onboarding new contributors.

---
</details>

<details>
<summary>Meeting - 04/09/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Akash provided an update on Task 226, continuing work on fixing the audio transcription feature.
- The uploaded audio file size is now below 4.5 MB, but transcription output is still truncating longer responses despite the backend supporting larger text.
- Team suspects the issue is related to the UI text input/display component rather than the transcription API.
- Akash plans to increase the UI text limit (e.g., around 1000 characters) and verify whether the full transcription is displayed correctly.
- Once the fix is completed, Akash will push the changes and request Rashmi to perform independent testing before closing Task 226.
- No additional blockers were reported, and the meeting concluded with plans to continue testing and volunteer follow-up.

---
</details>

<details>
<summary>Meeting - 04/02/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Drashti summarized the previous meeting, noting that a new team member joined and was instructed to begin with environment setup.
- John is continuing work on the Admin Dashboard, while Akash is working on the Google Speech-to-Text feature.
- Drashti reported that three new volunteers are waiting to be assigned tasks and plans to follow up with them personally.
- Team agreed that all new developers should begin with Task 147 (environment setup) before receiving additional development tasks.
- Discussion on onboarding process for new contributors, emphasizing environment setup and attendance at team meetings.
- Team reviewed the mobile app WhatsApp group and discussed removing inactive members to keep the group up to date.
- Drashti will continue following up with inactive members and remove those who do not respond after onboarding attempts.
- Discussion about the project manager role, including tracking task progress, taking meeting minutes, and coordinating communication across the team.
- Team concluded with plans to continue onboarding new contributors and supporting cross-team learning opportunities.

---
</details>


<details>
<summary>Meeting - 03/19/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Drashti

### Topics Discussed:
- Drashti confirmed that all previous meeting notes have been updated and added to the Wiki up to the latest meeting.
- John confirmed that issues related to the **test plan** have been fixed.
- Rashmi plans to upgrade her system from **Windows 8 to Windows 11**, which may temporarily delay testing activities.
- John is currently working on the **admin panel/dashboard implementation**.
- Discussion on dashboard access and visibility across roles such as **beneficiary and volunteer**.
- Current system does not enforce **RBAC (Role-Based Access Control)**, allowing all users to view dashboards; this was intentionally disabled earlier.
- Team agreed that RBAC will be implemented later after completing core features, APIs, and testing.

</details>

<details>
<summary>Meeting - 03/12/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Akash shared update on completing **profile image upload functionality** and implementing a new related page.
- Discussion on Android build issues related to **Jetifier** and JVM memory configuration; Jetifier was added as a workaround based on Stack Overflow guidance.
- Without Jetifier, builds require higher JVM memory allocation (up to 4GB), indicating dependency-related build instability.
- Concern raised about committing Android build-related files to the repository; team agreed to investigate alternative solutions instead of keeping build artifacts.
- Akash suspects the issue may be linked to earlier **localization/internationalization changes**.
- John and Akash will further debug the issue and share references (e.g., Stack Overflow solution) for deeper analysis.
- No additional major updates; meeting concluded with follow-up on repository access and ongoing debugging.

---
</details>


<details>
<summary>Meeting - 03/05/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Follow-up discussion on the previous meeting decision to migrate from the **Expo build V6 branch to the test branch** for development and testing.
- Akash confirmed that Android build updates were completed in his branch and will be pushed to the main **test branch**.
- Discussion on handling large Android build files and avoiding committing unnecessary build artifacts to the repository.
- Team agreed to document build-related instructions in the **README** and ignore certain build files using **.gitignore**.
- Akash mentioned that the latest pull request updates were pushed to the **test branch** and build-related files will be cleaned up afterward.
- Rashmi reported that access issues to the GitHub repository are still unresolved but she will upload several meeting minutes once access is available.
- Update shared on the **profile image upload/change API integration**, which has been implemented and is pending testing and approval.
- Because the update modifies Expo configurations, the mobile application will need to be **rebuilt and tested**.
- John confirmed updates to avoid duplicate Android and iOS build configurations.
- Akash is also continuing work on **Google sign-in integration**, though backend API dependencies are still causing some issues.
- No major blockers reported; team will continue testing and development before the next meeting.

---
</details>

<details>
<summary>Meeting - 02/19/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Rashmi asked about low meeting participation despite a larger WhatsApp group, and discussed following up with project managers regarding active team membership.
- John shared updates on the **Amplify 6 branch** and ongoing mobile app integration work.
- Discussion on new mobile app tasks including **profile image upload, delete, and view functionality** using available backend APIs.
- Backend support for **account deletion**, including removal from both **Cognito** and the database, was reviewed.
- Additional mobile features discussed included **volunteer review flow**, **emergency contact support**, and dashboard-related integrations.
- Team reviewed admin and analytics-related pages, including **Google Analytics**, infrastructure links, and request analytics.
- Some mobile features are still pending due to incomplete APIs or missing backend data.
- A technical issue remains with the **profile image view API**, likely related to **Base64/image format conversion**.
- Akash plans to continue testing **Google sign-in**, but noted API issues caused by missing user data from the Google authentication flow.
- Team agreed more mobile developers would be helpful, and Rashmi will post again to seek additional contributors.
- Current priority remains testing the latest **Expo/Amplify 6 mobile build** and continuing backend-aligned mobile development.

---
</details>

<details>
<summary>Meeting - 02/12/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- John shared an update on **Task 178**, confirming Android builds are now working successfully after fixing previous issues.
- Some UI issues remain in the Android simulator due to outdated libraries, including problems with clickable icon buttons.
- John is investigating compatibility issues related to the **Expo icon library** and plans to resolve them.
- Akash provided an update on the **language localization implementation**, noting that some pages are not rendering translations correctly.
- Akash temporarily hardcoded language settings for testing and is reverting to the original dynamic implementation.
- Akash will push updates once testing is complete and request the team to verify the changes.
- Discussion about localization library behavior differences between **Android and iOS**, where some languages are not rendering correctly on newer iOS versions.
- Telugu language support may require additional fixes due to library limitations.
- Rashmi confirmed she will test the code changes submitted by John and Akash once updates are pushed.
- Rashmi has prepared minutes of previous meetings but is waiting for GitHub Wiki access to upload them.

---
</details>

<details>
<summary>Meeting - 02/10/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Guidance provided to new members about selecting a primary technical focus area (frontend, backend, or database) to improve job prospects.
- Overview of technologies used in the organization including **React for frontend**, **React Native for mobile**, **Axios for API communication**, and backend microservices using **Java Spring Boot and Python**.
- New members were advised to join appropriate project teams and select tasks based on their skills and interests.
- Discussion on communication structure within the organization and the importance of following the chain of command through team leads and managers.
- Introduction to internal resources including **team lead wiki pages, organization chart, and WhatsApp groups** for different project teams.
- Recommendation for members to align their skills with industry trends such as **Generative AI, LLMs, and prompt engineering**.
- Discussion with a new member regarding **data engineering vs data analytics roles**, with suggestion to consider data engineering due to higher industry demand.
- Marketing team discussed outreach strategy to recruit collaborators for the platform.
- Recommendation to organize potential collaborator lists by **help categories** and track outreach efforts using structured spreadsheets.
- Emphasis on consistent follow-up, better marketing organization, and use of **YouTube videos and website resources** when contacting potential collaborators.
- Introduction to **Google Analytics dashboards** for tracking website traffic and engagement metrics to support marketing efforts.

---
</details>

<details>
<summary>Meeting - 02/05/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Rashmi reported difficulty uploading previous meeting notes to the GitHub Wiki and contacted HR for access.
- Akash provided an update on **Task 218**, continuing implementation of language internationalization across additional pages and conducting manual testing.
- Discussion about availability of testers; currently no dedicated testers available, so manual testing will continue.
- Akash is working to remove hard-coded language selections and ensure proper localization behavior.
- John provided an update on **Task 173**, indicating most of the work is completed with some remaining items before finalizing documentation and posting the branch.
- An issue related to API request endpoints during testing was discussed and troubleshooting steps were suggested.
- Discussion about project management support and whether additional project managers are participating in meetings.
- Team plans to continue current development work and reconvene in the next scheduled meeting.

---
</details>

<details>
<summary>Meeting - 01/29/2026</summary>

### Time:
- 1:30 PST

### Meeting Lead:
- Drashti Chikhalia

### Attendees:
- Rashmi
- John
- Akash
- Drashti

### Topics Discussed:
- Akash shared progress on localization and translation implementation for the mobile app.
- Discussion on handling language selection before login using device or browser locale.
- A Python script was created to automatically generate translation JSON files using the English locale as the base.
- Missing localization files for some languages were generated to maintain consistency across language folders.
- Task **218** currently in progress for translation implementation.
- Task **226** temporarily paused due to migration to the **Amplify 6 build**.
- Discussion on storing meeting minutes in the **GitHub Wiki** similar to the web repository.
- No major blockers reported by the team.

---
`
 <details>
<summary>Meeting - 10/16/2025</summary>

### Time:  
- 12 AM - 12:20 AM (20 minutes) 

### Meeting Lead:  
- Sanskar Joshi

### Attendees:  
- Shenghan
- Akash Nuthalapati
- Sanskar Joshi
- Abhishek Gautam

### Topics Discussed:
-Rachit has finished issue 200 
-Aakash was working on issue 208
-John was working on issue 210, which was blocked by the backend (missing real request data to for the filters).
---
<details>
<summary>Meeting - 08/21/2025</summary>

### Time: 
- 12 AM - 12:20 AM (20 minutes) 


### Meeting Lead:  
- Sanskar Joshi

### Attendees:  
- Deepak Polemoni
- Rashmi
- Sanskar Joshi

### Topics Discussed:
- Rashmi and Shenghan are working on the issues as assigned and no other blockers right now
- Assigned tasks to Harish for testing
 - Rashmi and Shenghan are working on the issues as assigned and no other blockers right now
- Assigned tasks to Harish for testing
 
---

<details>
<summary>Meeting - 08/14/2025</summary>

### Time:  
- 12 AM - 12:20 AM (20 minutes) 


### Meeting Lead:  
- Sanskar Joshi

### Attendees:  
- Shenghan
- Rashmi
- Sanskar Joshi

### Topics Discussed:
- Onboarded new Project Manager
- Rashmi clarified the concerns.
- Updated project kanban board
- No other blocker
---
<details>
<summary>Meeting - 08/07/2025</summary>

### Time:  
- 12 AM - 12:20 AM (20 minutes) 


### Meeting Lead:  
- Sanskar Joshi

### Attendees:  
- Shenghan
- Rashmi
- Sanskar Joshi
- Deepak Polemoni

### Topics Discussed:

- Assigned tasks to Harish for testing
- Updated Project Kanban Board
- No Other Blockers 
---

<details>
<summary>Meeting - 5/01/2025</summary>

### Time:  
- 11 AM - 11:26 AM (26 minutes) 


### Meeting Lead:  
- Manoj Mullappudi

### Attendees:  
- Shenghan
- Rashmi
- Manoj Mullapudi
- Sanskar Joshi

### Topics Discussed:

- Assigned tasks to Harish for testing, no other blockers 

---


<details>
<summary>Meeting - 4/24/2025</summary>

### Time:  
- 11 AM - 11:20 AM (20 minutes) 


### Meeting Lead:  
- Manoj Mullappudi

### Attendees:  
- Shenghan
- Rashmi
- Manoj Mullapudi

### Topics Discussed:

- Rashmi and Shenghan are working on the issues as assigned and no other blockers right now

---

<details>
<summary>Meeting Summary - 4/17/2025</summary>

### Time:  
- 12 PM - 12:20PM (20 minutes) 

### Meeting Lead:  
- Rashmi
### Attendees:  
- Rashmi 
- Sanskar Joshi

### Topics Discussed:     
   - **Progress:** Rashmi provided updates on the issues, and the project tracker has been updated accordingly.
   - **Actions:** The developed features need to be assigned and tested.
   - **Challenges/Blockers:** nothing
---
<details>
<summary>Meeting Summary - 4/10/2025</summary>

### Time:  
- 12 PM - 12:20 PM (20 minutes) 

### Meeting Lead:  
- Manoj Mullapudi

### Attendees:  
- Rashmi 
- Sanskar Joshi
- Shenghan

### Topics Discussed:     
   - **Progress:** Rashmi has resolved the bugs and will begin working on new issues. Shenghan has completed the API integration.
   - **Challenges/Blockers:** Nothing

---

<details>
<summary>Meeting Summary - 4/03/2025</summary>

### Time:  
- 12 AM - 11:20 AM (20 minutes) 

### Meeting Lead:  
- Manoj Mullapudi

### Attendees:  
- Rashmi 
- Sanskar Joshi
- Shenghan
- Harish (shared the updates offline)

### Topics Discussed:     
   - **Progress:** Harish found some error while testing, Rashmi is working to fix those 
   - **Challenges/Blockers:** Most of the issues moved to blocked as awaiting data

---


<details>
<summary>Meeting Summary - 03/27/2025</summary>


---
### Attendees: 

- Rashmi, Manoj, Sanskar (Shenghan shared updated offline)

### Topics Discussed: 
- Reviewed the tracker and updated issues, moving them to the current category after discussion with Rashmi.

### Action Items: 
- Harish found some bugs while testing and he is going to discuss with team to fix
- Sanskar has joined the team as PM, given him a detailed walk through.
- Rashmi will be discussing with UX team about color scheme we are using