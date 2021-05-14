# Prerequisites:
Requirements are in the README.md. Other requirements for modules to install are located in the requirements.txt and also Pipfile and Pipfile.lock.

To install the required modules for this project using requirements.txt run this command in the highest level directory:
```
pip install -r requirements.txt
```

To use the Pipfile and Pipfile.lock using python's pipenv functionality, run this in the backend folder where Pipfile.lock is located:
```
pipenv install
pipenv shell
```

# Starting the Server:
To run the django server, navigate to backend/osig/ and run:
```
python manage.py runserver
```

# Stoping the Server:
To stop the server simply press Ctrl + C in the console to terminate the server.