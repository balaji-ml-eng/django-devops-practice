# DevOps Practice Project

Django practice apps with a starter Jenkins pipeline.

## Contents
- `Django-main/RecipesProject`: a recipe sharing app with user accounts.
- `Django-main/StudentTrainerReg`: student and trainer registration.
- `Jenkinsfile`: pipeline triggered by a GitHub push. It currently has a checkout stage only.

## Run an app
```
pip install -r requirements.txt
cd Django-main/RecipesProject
python manage.py migrate
python manage.py runserver
```
