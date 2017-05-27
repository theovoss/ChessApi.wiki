# Things you need on your computer:
A running postgres server
Ability to run makefiles on your computer

# Code
Check out this Chess API project (https://github.com/theovoss/ChessApi)
Check out the Chess project (https://github.com/theovoss/Chess)

# Dependencies
'pip install -r requirements.txt' in both projects
If you don't have pip, 'easy_install pip'

# Project Command Line Commands
Chess API:
'python manage.py server' (starts server on your system, if it fails, not everything is set up correctly)
'python3 manage.py test' (runs all the non-existent tests, add tests to tests/test_routes.py)
see commands in manage.py file for commands you can use with 'python manage.py <command>' (several commands are imported from standard flask libraries)

Chess:
'make test'
'make develop' to install locally and use with chess api
see commands in Makefile for other command line commands