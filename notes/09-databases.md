# Databases

The web application remembers nothing by itself. When the process restarts, variables are gone. A database is the service that keeps the data. The labs introduce two kinds, SQL and NoSQL, and then install one of each: MySQL and MongoDB.

## SQL is tables

A relational database stores rows in tables. Every row in a table has the same columns. This is the example I use, a `persons` table:

| Name | Age | Location | Salary | Grade |
| --- | --- | --- | --- | --- |
| John Doe | 45 | New York | 5000 | |
| Dave Smith | 34 | New York | 4000 | |
| Aryan Kumar | 10 | New York | | A |
| Lauren Rob | 13 | Bangalore | | C |
| Lily Oliver | 15 | Bangalore | | B |

The empty cells are already a hint. A table wants a stable shape. A child has a grade and no salary. An employee has a salary and no grade. I can still store both in one table, with nulls, and in real schemas I often split them into related tables. The language I query with is SQL:

```sql
SELECT * FROM persons WHERE age > 10;
```

MySQL, PostgreSQL, and SQL Server are all SQL databases. The labs install MySQL. The dialect details differ, and the idea of tables, rows, and SQL stays.

## NoSQL, the way these labs mean it: documents

A document database stores a document per item. Documents in the same collection do not have to share the same fields. Written as JSON:

```json
{ "name": "John Doe", "age": 45, "location": "New York", "salary": 5000 }
{ "name": "Dave Smith", "age": 34, "location": "New York", "salary": 4000, "organization": "ACME" }
{ "name": "Aryan Kumar", "age": 10, "location": "New York", "Grade": "A" }
```

Dave has an `organization`. Aryan has a `Grade` and no salary. That is legal. I did not alter a table first.

The matching query in MongoDB:

```javascript
db.persons.find({ age: { $gt: 10 } })
```

`$gt` means “greater than.” Same question as the SQL, different shape.

Words I line up so I stop translating them wrong:

| SQL | Document database |
| --- | --- |
| Database | Database |
| Table | Collection |
| Row | Document |

Other NoSQL engines exist. Redis is the key-value one the intro list names. DynamoDB and Cassandra show up when the material compares logos. I do not learn their query languages here. I learn the difference in shape: a fixed table versus a flexible document, and a key-value store as a third pattern I will meet later.

## MySQL

MySQL is an open-source SQL database. There is a community edition and a commercial edition. I use the community edition.

The CentOS install from the official repo looks like this:

```bash
wget https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm
sudo rpm -ivh mysql80-community-release-el7-3.noarch.rpm
sudo yum install mysql-server
sudo systemctl start mysqld
sudo systemctl status mysqld
```

The first `rpm` only installs the repository definition. `yum install mysql-server` installs the database. Status should say the server is operational. MySQL listens on port **3306**.

### The temporary root password

On first start, MySQL generates a random password for `root@localhost` and writes it to the log:

```bash
sudo grep 'temporary password' /var/log/mysqld.log
```

I log in with that password:

```bash
mysql -u root -p
```

`-p` with no password after it prompts me. That is the form I prefer. Putting the password on the command line works and gets me a warning that the password is visible in the process list. I avoid that habit.

Then I change the password immediately:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';
```

`mysql_secure_installation` walks through the same kind of hardening (password, remove test data, disallow remote root). I run it once on a new server.

### A database, a table, a row

```sql
SHOW DATABASES;
CREATE DATABASE school;
USE school;

CREATE TABLE persons (
  Name varchar(255),
  Age int,
  Location varchar(255)
);

SHOW TABLES;

INSERT INTO persons VALUES ("John Doe", 45, "New York");
SELECT * FROM persons;
```

`SHOW DATABASES` on a fresh server lists the system databases (`mysql`, `information_schema`, `performance_schema`, `sys`). `school` appears after I create it. `USE school` means “the next commands apply to this database.” `varchar(255)` is a short string. `int` is a whole number.

### Users are `name`@`host`

A MySQL account is not just a name. It is a name plus the host the person connects from.

```sql
CREATE USER 'john'@'localhost' IDENTIFIED BY 'MyNewPass4!';
```

`john`@`localhost` can connect only from this same server, through the local socket or via 127.0.0.1. An application on another machine using that account is rejected, even with the right password.

```sql
CREATE USER 'john'@'192.168.1.10' IDENTIFIED BY 'MyNewPass4!';
```

That account can connect from `192.168.1.10` only.

```sql
CREATE USER 'john'@'%' IDENTIFIED BY 'MyNewPass4!';
```

`%` means any host. I use it in a lab so I stop fighting host matching. On a real server I would rather name the application host.

From the allowed host:

```bash
mysql -u john -p -h 192.168.1.10
```

`-h` is the server to connect to. I leave it off when MySQL is on the same machine.

### Privileges

Creating a user does not let that user read `school`. I grant what I mean:

```sql
GRANT SELECT ON school.persons TO 'john'@'%';
GRANT SELECT, UPDATE ON school.persons TO 'john'@'%';
GRANT SELECT, UPDATE ON school.* TO 'john'@'%';
GRANT ALL PRIVILEGES ON *.* TO 'john'@'%';
SHOW GRANTS FOR 'john'@'localhost';
```

How I read `GRANT permission ON database.table TO user`:

| Privilege | Allows |
| --- | --- |
| `SELECT` | read rows |
| `INSERT` | add rows |
| `UPDATE` | change rows |
| `DELETE` | delete rows |
| `CREATE` | create databases and tables |
| `DROP` | delete databases and tables |
| `ALL PRIVILEGES` | everything |

`school.persons` is one table. `school.*` is every table in `school`. `*.*` is every database. I grant the narrow one in labs unless I am the admin. After a grant, if the client was already connected, it may need to reconnect before the new privilege shows up.

`SHOW GRANTS` prints the current list. A brand-new user usually has only `USAGE`, which means “you may log in, and that is all.”

## MongoDB

MongoDB is an open-source document database. There is a community server and an enterprise server. I use community. It is built to scale out and to stay fast as collections grow. For learning, one server is enough.

The structure on that server:

```text
MongoDB server
  └── databases
        └── collections
              └── documents
```

A document is the JSON object. A collection is a set of documents (like a table, with a flexible shape). A database is a set of collections. One MongoDB process hosts many databases.

I install the community package from MongoDB’s own repository. The project documents the current repo setup for Red Hat and CentOS. After the repo is configured:

```bash
sudo yum install mongodb-org
sudo systemctl start mongod
sudo systemctl status mongod
```

The unit is `mongod`. Status should be `active (running)`. The config file is `/etc/mongod.conf`. That file is where the port and the data directory are set. The log line in `status` shows the process was started with `-f /etc/mongod.conf`.

I confirm with the shell client once it is installed:

```bash
mongo
```

On newer MongoDB releases the shell is `mongosh`. If `mongo` is not found, I try `mongosh`. Inside, the same idea as the SQL session:

```javascript
use school
db.persons.insertOne({ name: "John Doe", age: 45, location: "New York", salary: 5000 })
db.persons.find({ age: { $gt: 10 } })
```

`use school` creates the database when I first write to it. I do not have to declare columns.

## Which one am I starting?

| | MySQL | MongoDB |
| --- | --- | --- |
| Data looks like | rows in a table | JSON documents |
| Query language | SQL | MongoDB query documents |
| Service name | `mysqld` | `mongod` |
| Default port | 3306 | set in `/etc/mongod.conf` (commonly 27017) |
| Client | `mysql -u root -p` | `mongo` or `mongosh` |

If the application cannot connect, I use the same checklist as any other service. Is the unit running? Is it listening on the address the app uses (`127.0.0.1` versus `0.0.0.0`)? For MySQL, does the account’s host part match the machine the app connects from, and does `SHOW GRANTS` include the database? A wrong password and a wrong host look similar from the application side. I read the database log, not only the application log.
