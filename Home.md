Welcome to the software_architecture_project wiki!

## Login service
Login service manages registration and login of users.
On registration, login and password of user gets stored in MongoDB database together with generated uuid
On successful login, specific user get redirected to tasks microserice.

To provide redundancy and high availability, database runs as replica set with 3 members in it and if any member gets disconnnected, database runs in read-only mode.

To start service run start_mongo.sh script and python file
```
./mongo_start.sh
python login_microservice/authentication_service.py
```

## Tasks service
This service contains tasks themselves. You can add and remove tasks, and also go to feedback service. Login page redirects to this service. 

It works with hazelcast, so whenever a new task is added or deleted, it is added/deleted from hazelcast. To run it, install hazelcast to docker and start a couple of hazelcast members (be sure to have docker downloaded and its service running, e.g. with `sudo systemctl start docker.service`): 
```
docker pull hazelcast/hazelcast:5.3.0      # pull hazelcast to docker
docker network create hazelcast-network    # create hazelcast network (if it is created, skip this step)

# start hazelcast members on different ports
docker run --name first-memeber -it --network hazelcast-network --rm -e HZ_CLUSTERNAME=tasks -p 5701:5701 hazelcast/hazelcast:5.3.0
docker run --name second-memeber -it --network hazelcast-network --rm -e HZ_CLUSTERNAME=tasks -p 5702:5701 hazelcast/hazelcast:5.3.0
docker run --name third-memeber -it --network hazelcast-network --rm -e HZ_CLUSTERNAME=tasks -p 5703:5701 hazelcast/hazelcast:5.3.0

# open hazelcast manager to see distribution of data etc. (it will be started on localhost port 8080)
docker run --network hazelcast-network -p 8080:8080 hazelcast/management-center:latest-snapshot
```

Also note that it is important to install `hazelcast-python-client` to run code. Then you can run the service with the following line in tasks service folder:
```
python app.py
```

#### Examples
At first, we have 3 hazelcast members, and we added 5 tasks. We can see how they are distributed among members:

![Hazelcast 3 Members](https://github.com/hannusia/software_architecture_project/blob/main/images/hz3.jpg)

![HZ Manager 3 Members](https://github.com/hannusia/software_architecture_project/blob/main/images/hzMan3.jpg)


After that we stop one member, and see that tasks are redistributed among remaining hazelcast members without loss:
 
![Hazelcast 2 Members](https://github.com/hannusia/software_architecture_project/blob/main/images/hz2.jpg)

![HZ Manager 2 Members](https://github.com/hannusia/software_architecture_project/blob/main/images/hzMan2.jpg)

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
