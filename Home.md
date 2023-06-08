Welcome to the software_architecture_project wiki!

## Feedback service
Displays feedbacks of other users and allows to submit your own feedback. It can be found at /feedback page. 

It is implemented using cassandra database. To run this service you should download cassandra for your system and start its service, e.g. on linux you would do
```
sudo systemctl start cassandra
```

Then, run init.cql script, which will create keyspace & feedback database, and add some entries to database.
```
cqlsh -f init.cql
```

Now our cassandra database is configured, so install requirements for python application and run flask application
