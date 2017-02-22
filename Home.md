[Home](https://github.com/MakingTrevenue/uark-mis/wiki/)  
[Development Resources](https://github.com/MakingTrevenue/uark-mis/wiki/Development-Resources)  
[Markdown Cheat Sheet Wiki](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

---
## To-Do List
---
* Applicant View: view documents, add interview section, create standard interview guide, enable comments from users
* Applicant status: accepted, rejected, waitlist
* Search: add search bar and page of all applicants
* Advising: create an advising summary 
---
## Ideas
---
* [Google Maps API](https://developers.google.com/maps/documentation/javascript/examples/places-autocomplete-addressform) for filling out address fields
* Tooltips "?" for extra information or help on input fields
* Add universal search feature to navigation bar
* Autocomplete/autofill for certain fields
* Use checkboxes to hide input fields that are only necessary if checked
* Make panels collapsible?
* For application checklist, cross through completed items once checked

---
## jQuery
---
* Calendar date picker (Date of Birth)
* Mask plugin for: SSN, phone number, dates, etc.
* Feedback on incomplete/incorrect fields (e.g. form validation)

---
## Applicant Page
---
* Create separate view for program director and for committee members?
* All information from application
* Section for documentation
* Section for interview transcript and video/audio file

---
## Application Form
---
* Place of Birth
* Time spent at permanent address; if less than 6 months (checkbox) --> list former address
* Are you an Arkansas resident?
* Current employer & length of time at current employer
* If GMAT/GRE has not been taken, provide scheduled test date: date
* If Resident Alien (immigrant) --> Country of citizenship & submit copy of Resident Alien card
* If Non-Resident Alien --> Visa type & country of citizenship
* Colleges section: Colleges attended, dates attended (from MM/YY to MM/YY), GPA, semester hours earned to date, degrees/major, hours of current enrollment

---
## Server Needs
---
* Upload GitHub repository to AWS automatically; upload event should be triggered by each commit (Amazon CodeDeploy)
* Update PHP to 7.0 or 7.1
* Consider using Amazon Relational Database Service (RDS) later on
* Consider Amazon S3 for image and document storage or look into EBS
* Fix HTTPS redirect issue so connection will require SSL