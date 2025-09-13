# ResumeAI

## About the Project 🥱

![Screenshot](App/Logo/RESUM.png)

A tool which parses information from a resume using natural language processing and finds the keywords, clusters them into sectors based on their keywords, and lastly shows recommendations, predictions, and analytics to the applicant / recruiter based on keyword matching.

---

## Scope 😲

1. It can be used for getting all the resume data into a structured tabular format and CSV as well, so that the organization can use those data for analytics purposes  
2. By providing recommendations, predictions and overall score, users can improve their resume and keep on testing it on our tool  
3. It can increase more traffic to our tool because of the user section  
4. It can be used by colleges to get insight of students and their resumes before placements  
5. Also, to get analytics for roles which users are mostly looking for  
6. To improve this tool by getting feedbacks  

---

## Tech Stack 🍻

**Frontend**
- Streamlit  
- HTML  
- CSS  
- JavaScript  

**Backend**
- Streamlit  
- Python  

**Database**
- MySQL  

**Modules**
- Pandas  
- Pyresparser  
- PDFMiner3  
- Plotly  
- NLTK  

---

## Features 🤦‍♂️

### Client
- Fetching Location and Miscellaneous Data  
- Using parsing techniques to fetch:  
  - Basic Info  
  - Skills  
  - Keywords  
- Using logical programs, it will recommend:  
  - Skills that can be added  
  - Predicted job role  
  - Course and certificates  
  - Resume tips and ideas  
  - Overall Score  
  - Interview & Resume tip videos  

### Admin
- Get all applicant’s data into tabular format  
- Download user’s data into CSV file  
- View all saved uploaded PDFs in Uploaded Resume folder  
- Get user feedback and ratings  

Pie Charts for:
- Ratings  
- Predicted field / roles  
- Experience level  
- Resume score  
- User count  
- City / State / Country  

### Feedback
- Form filling  
- Rating from 1 – 5  
- Show overall ratings pie chart  
- Past user comments history  

---

## Usage

- After the setup it will run automatically  
- You just need to upload a resume and see the magic  
- Try first with the sample resume uploaded in `Uploaded_Resumes` folder  
- Admin userid is `admin` and password is `admin@resume-analyzer`  

---

## Roadmap 🛵

- [x] Predict user experience level  
- [x] Add resume scoring criteria for skills and projects  
- [x] Added fields and recommendations for web, Android, iOS, data science  
- [ ] Add more fields for other roles, and recommendations respectively  
- [x] Fetch more details from users’ resumes  
- [ ] View individual user details  

---

## Preview 👽

### Client Side

**Main Screen**  
![Screenshot](/screenshots/admin/1-main-screen.png)

**Resume Analysis**  
![Screenshot](/screenshots/user/1-usermain-screen.png)

**Skill Recommendation**  
![Screenshot](/screenshots/user/3-recom.png)

**Course Recommendation**  
![Screenshot](/screenshots/user/4-recom.png)

**Tips and Overall Score**  
![Screenshot](/screenshots/user/5-tipscore.png)

**Video Recommendation**  
![Screenshot](/screenshots/user/6-recom.png)

---

### Feedback

**Feedback Form**  
![Screenshot](/screenshots/feedback/1-form.png)

**Overall Rating Analysis and Comment History**  
![Screenshot](/screenshots/feedback/2-analytics.png)

---

### Admin

**Login**  
![Screenshot](/screenshots/admin/1-main-screen.png)

**User Count and its Data**  
![Screenshot](/screenshots/admin/2-user-data.png)

**Exported CSV File**  
![Screenshot](/screenshots/admin/3-user-datacsv.png)

**Feedback Data**  
![Screenshot](/screenshots/admin/4-feed-data.png)

**Pie Chart Analytical Representation of Clusters**  
![Screenshot](/screenshots/admin/5-pieexp.png)  
![Screenshot](/screenshots/admin/7-piescre.png)  
![Screenshot](/screenshots/admin/9-pielocate.png)
