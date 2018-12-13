

#### Restarting AirFlow Web Server
Was unable to restart AirFlow web server to use another port.  Every time I run $ airflow webserver -p 8002, the message comes back saying it is already running. 

Fix was to run delete the file in $AIRFLOW_HOME/airflow-webserver.pid and then run 

    $ airflow webserver -p {port#}

Source: https://stackoverflow.com/questions/39073443/how-do-i-restart-airflow-webserver


