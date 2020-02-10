Welcome to the questioning_model wiki!

This is an ionic application. Necessary dependencies: ionic cli, node red, npm..


NOTES for releasing to ibm CF: 

ionic build --prod

-> add Staticfile to ./www with contents: pushstate: enabled

ibmcloud cf push
