Welcome to the NBA Vision wiki!

## Environment Setup
Prerequisites: Git, npm, Python (v. 3.8), Angular CLI, Django 

### Create project folder and setup repository 
In the command line, create a folder
>mkdir <folder_name>

Navigate to folder
>cd <folder_name>

Initialize git
>git init

Clone the repository 
>git clone https://github.com/WilliamBHuynh/CSI4900-Project.git

Navigate to root directory
>cd .\CSI4900-Project

### Angular
In the root directory, navigate to Angular project
>cd NBA-Vision

Install packages
>npm install

Compile, build and run the webapp
>ng serve

### Python
Open a new command line instance and navigate to the root directory
>cd .\CSI4900-Project
 
Create the virtual Python environment 
>python -m venv <env_name>

Start the virtual environment
>.\\<env_name>\Scripts\activate

Navigate to Django project
>cd NbaAPI

Install dependencies
>pip install -r requirements.txt

Apply database migrations
>python manage.py makemigrations NbaApp \
>python manage.py migrate NbaApp 

Start the server
>python manage.py runserver

Access app in the browser
>In your preferred browser, visit `http://localhost:4200/`