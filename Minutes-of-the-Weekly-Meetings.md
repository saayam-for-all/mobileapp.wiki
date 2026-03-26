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