Once the Piecewise SaaS service is deployed, the public site should be accessible
using the domain you used when configuring it. To administer the instance, login
to the web admin page at `<your-domain-here.org>/login`. You will be redirected
to the dashboard at ``<your-domain-here.org>/dashboard`.

## Managing Instances and Users

The Piecewise SaaS interface allows an admin to add new instances of Piecewise,
and assign users to those instances.

### Creating a Piecewise Instance

#### Add a DNS Record for Each Instance

Each instance of Piecewise can have it's own unique URL. Before adding a new
instance, the person managing DNS for the URL must add an A/AAAA record pointing
to the IP address of the Piecewise SaaS server or VM. 

Once this record is created and resolving, the administrator may create a new
instance by clicking the "ADD" button, entering the Instance Name, and Domain,
and finally clicking "SAVE".

The application backend will create a new Piecewise instance which will be
available after ~10 minutes.

## Adding New Users

Once a new Instnace is created, an administrator can create a user and assign
them to the instance. The user may be assigned one of three roles:

* **Admin** - may login to any Piecewise instance managed by the Piecewise SaaS
  application, and also may login and manage the SaaS application itself.
* **Editor** - may login and manage the Piecewise instance to which they are assigned.
* **Viewer** - planned for future release. do not use.

Typically you might assign a new user the admin role to enable multiple people
to manage instances. The Editor role is useful to assign an admin to manage
single instances.

The user administration and password functions are very basic, unless you are
using a third party Oauth provider. In other words, an admin must currently
assign usernames, passwords, and emails to users, and there is not a
self-service password reset function. To enable these features, configure an
Oauth provider.

## Backups
To backup an instance of Piecewise running in a Docker container, run the following command:

```
docker exec <name of postgres container> pg_dumpall -c -U <database user, default piecewise> dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql
```

To restore:
```
cat <backup file>.sql | docker exec -t <name of postgres container> pg_dumpall -c -U <database user, default piecewise > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql
```
