# TPO - Training and Placement Office Website

**Author:** Shyam Sundar  
**Email:** [shyamsundartyagi00@gmail.com]  
**GitHub:** [shyam123-pro]

<p>🏢Website developed for training and placement office to help them organize and motivate students much more efficiently. Also, to help them get better job opportunities.</p>

## About the Project
This Django-based web application is designed to streamline the placement process for educational institutions. It provides a comprehensive platform for managing student registrations, company information, events, and placement statistics.

<br>

## Home page
![tp1](https://user-images.githubusercontent.com/17935364/93354040-364d4480-f85a-11ea-90b1-4e64da8c7865.png)



![tp2](https://user-images.githubusercontent.com/17935364/93354157-55e46d00-f85a-11ea-8cbb-bc28872f3c2e.png)

## Statistics related to placements
![tp3](https://user-images.githubusercontent.com/17935364/93354185-5aa92100-f85a-11ea-880c-75b369a46889.png)


## Chatbot handling FAQ of students
![tp4](https://user-images.githubusercontent.com/17935364/93354196-5d0b7b00-f85a-11ea-886f-1ef8acff5c7a.png)


## Statistics
![tp5](https://user-images.githubusercontent.com/17935364/93354208-60066b80-f85a-11ea-9593-40aecfe9bf0f.png)


## Registration for an event
![tp6](https://user-images.githubusercontent.com/17935364/93354246-6a286a00-f85a-11ea-9d87-9598b207b7ee.png)


## Admin related functions like adding users
![tp7](https://user-images.githubusercontent.com/17935364/93354269-6f85b480-f85a-11ea-88fa-ca117752b7aa.png)

![tp8](https://user-images.githubusercontent.com/17935364/93354282-74e2ff00-f85a-11ea-84a4-922d3815cb1f.png)












<h2>Getting Started</h2>
<p>Steps:</p>
<ol>
<li>Clone/pull/download this repository</li>
<li>Create a virtualenv with <code>virtualenv env</code> and install dependencies</li>
<li>Configure your .env files.</li>
<li>Activate the virtual env using <code>Scripts/activate</code></li>
<li>You've setup the virtual env and you're good to run the project.</li>
</ol>
<h2>Installation</h2>
<pre>pip install django</pre>
<pre>pip install django-bulma</pre>
<h2>Login</h2>

You can access the django admin page at http://127.0.0.1:8000/admin and login with username 'admin' and the password as admin123.
Also a new admin user can be created using
<pre>python manage.py createsuperuser</pre>
<h2>Usage</h2>
Go to TPO_website folder and run
<pre>python manage.py runserver</pre>
Then go to the browser and enter the url http://127.0.0.1:8000/


## Features

This project includes the following key features:

- **User Authentication**: Sign in and login pages for students and admin users
- **Event Management**: Upcoming events section where students can register for training sessions (Internships, Machine Learning, AR/VR, etc.)
- **Company Directory**: List of current companies where students can apply for desired roles
- **Placement Results**: Display of current company round results and selection status
- **Statistics Dashboard**: Interactive statistics of previous years using Chart.js with downloadable reports
- **NOC Request System**: No Objection Certificate request and management system
- **Chatbot Integration**: AI-powered chatbot for students to ask questions about placements, company rounds, dates, and packages

## Technology Stack

- **Backend**: Django 3.1.1
- **Frontend**: HTML, CSS, JavaScript, Bulma CSS Framework
- **Database**: SQLite
- **Charts**: Chart.js
- **File Upload**: Django FileField for document management

## License

This project is developed by Shyam Sundar. All rights reserved.

