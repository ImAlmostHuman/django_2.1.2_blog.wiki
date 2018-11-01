## Python Django 2.1.2 Installfest For Mac OSX El Capitan

1. Download Latest Python from https://www.python.org/downloads/

2. Install the version of python from download e.g. 3.7.1

3. To run that version in command line type python3
   To exit type exit()

5. To install the package manager (pip) first run:
   1. curl https://bootstrap.pypa.io/get-pip.py | python
   2. Then Sudo easy_install pip

8. Next to install virtualenv run:
   Sudo pip3 install virtualenv
   * making sure to use pip3 not pip otherwise the latest version of django wont be able to be installed
   ** if you ran it with pip run:
   Sudo Pip uninstall virtualenv and then sudo pip3 install virtualenv

9. Creating your virtual environment run:
   1. virtualenv -p python3 matrix (matrix is your custom directory name)
   2. Cd into matrix (your directory)
   3. Run source bin/activate to start the virtual env

10. To install django with pip install Django==2.1.2 (if this was installed correctly then it should install, if you get an error it may be because you set it up with python or pip command and not python3 or pip3 in a previous step)

11. Check django version with:
   1. python3 -m django --version

12. Top create a skeleton project run django-admin startproject firstproject (your project name etc)
   1.Cd into the new directory e.g. firstproject

13. To start the server run:
   1. python manage.py runserver
   2. To check it worked go to http://localhost:8000/ url in your web browser.
   3. To close down hit control c

14. Find a tutorial and start building a project!
