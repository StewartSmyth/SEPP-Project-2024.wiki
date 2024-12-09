enter the following 2 commands into the Cmd or the Powershell when in the folder containing the service.py:
docker-compose up

either enter the following command to the cmd or powershell to query through the app.py to be able to get data back, or enter the link into a browser. Changing query to whatever you would like the query to be.
curl "http://localhost:5000/query?username=query"