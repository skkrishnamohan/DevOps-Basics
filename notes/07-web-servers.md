# Web servers and web frameworks

A lot of the applications I deploy are web applications. Before I touch Apache or a framework, I want a clear picture of who talks to whom.

## Application shapes

I group programs loosely like this:

- **Desktop** programs run on the person’s computer.
- **Mobile** apps run on a phone.
- **Web** apps run in a browser and talk to a server.
- Some programs are analytics or one-off problem solving, and they may never listen on a port.

Another split I use constantly:

- A **standalone** program does its whole job on one machine. A desktop calculator is standalone.
- A **client-server** program splits the job. The client (browser, mobile app, desktop app) asks. The server answers.

A chat program is the picture I use. The chat server sits in the middle. A desktop client, a web client, and a mobile client all connect to it. The clients do not store the only copy of the conversation.

“Server” is also a role, not just a big computer. On one machine, or on several, I may run:

- a web server
- an application server
- a database server
- an email server
- a backup server

For the web labs, three of those matter: the web server, the application, and the database.

## What a web framework does

The browser sends an HTTP request (`GET /products`). Something on the server has to run code and return a response, often HTML, or JSON that the page’s JavaScript will draw.

A framework gives me that pattern in a few lines. The same `/products` idea in the three languages I meet:

Java, with Spring Boot:

```java
@GetMapping("/products")
public String[] getProducts() {
    return getProductList();
}
```

Python, with Flask:

```python
@app.route("/products")
def hello():
    return getProductList()
```

Node.js, with Express:

```javascript
app.get("/products", (req, res) =>
  res.send(getProductList()))
```

The browser-side page then calls `/products` and displays whatever came back. I do not memorise these frameworks. I recognise a route: a method, a path, and a function that builds the answer.

## Where a web server fits

The framework can listen on a port by itself. In production I usually put a web server in front, or I use a production server that the framework’s author recommends.

Two jobs I keep separate:

- **Static** files are the same for every visitor: HTML, CSS, JavaScript, images. Apache and NGINX are very good at serving these.
- **Dynamic** pages are built per request by application code. Java applications often run on Apache Tomcat. Python applications often run behind a WSGI server such as Gunicorn or uWSGI. Node applications often run under a process manager such as pm2.

A single web server can also host more than one site, by looking at the name in the request. That is a virtual host. I configure it on Apache below.

The browser only knows a URL. Default ports I memorise:

| URL scheme | Port I assume when none is written |
| --- | --- |
| `http://` | 80 |
| `https://` | 443 |

Frameworks in development pick higher ports so they do not need root: `8080`, `8000`, `5000`, `3000`. If the browser says the site cannot be reached, I check I used the port the process actually bound.

## Apache HTTP Server

Apache (`httpd` on CentOS) is an open-source web server. I use it for static sites and as the thing listening on port 80.

```bash
sudo yum install httpd
sudo systemctl start httpd
sudo systemctl status httpd
```

On a default CentOS install the firewall may drop port 80. The lab opens the HTTP service:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

If `status` is running and the browser still times out, the firewall is the next place I look.

### Logs

Access log, one line per request:

```bash
sudo cat /var/log/httpd/access_log
```

A line with `"GET / HTTP/1.1" 403` means Apache was reached and refused to serve. That is different from a timeout, which means I never got there.

Error log:

```bash
sudo cat /var/log/httpd/error_log
```

The error I hit on a fresh install is specific: there is no `index.html` in the document root, and directory listing is forbidden. The fix is to add an `index.html`, not to reinstall Apache.

### The two settings I edit first

The main file is `/etc/httpd/conf/httpd.conf`.

`Listen 80` is the port. 80 is the default HTTP port.

`DocumentRoot "/var/www/html"` is the folder Apache serves. A request for `http://server/` reads files from that folder.

`ServerName www.houses.com:80` is the name Apache uses for itself. The name still has to resolve to this machine’s IP. In a lab I add a line to my client’s `/etc/hosts`:

```text
192.168.1.10    www.houses.com
```

Then `http://www.houses.com/` lands on this Apache. I restart after config changes:

```bash
sudo systemctl restart httpd
```

If the config has a typo, Apache will refuse to restart and the error log says why. `apachectl configtest` checks the file before I restart.

### Two sites on one Apache

I want `www.houses.com` and `www.oranges.com` on the same IP, different folders. Each name is a virtual host:

```apache
<VirtualHost *:80>
    ServerName www.houses.com
    DocumentRoot /var/www/houses
</VirtualHost>

<VirtualHost *:80>
    ServerName www.oranges.com
    DocumentRoot /var/www/oranges
</VirtualHost>
```

`*:80` means every address on this machine, port 80. Apache picks the block by the `Host` header the browser sends, which is the name in the URL.

I can keep these in separate files, for example `/etc/httpd/conf/houses.conf` and `oranges.conf`, and include them from the main config:

```apache
Include conf/houses.conf
Include conf/oranges.conf
```

Both names point at the same IP in `/etc/hosts` or in DNS:

```text
192.168.1.10    www.houses.com www.oranges.com
```

I create the two document roots and put a different `index.html` in each so I can prove the right site answered. Then I restart httpd.

## NGINX

The course introduces NGINX as the other web server I will meet for static sites, next to Apache. These prerequisite slides do not walk through an NGINX config. I treat NGINX as “same job as Apache: listen on a port, serve a document root, choose a site by name,” and I learn its file layout when a lab actually uses it. Until then, Apache is the one I can install and explain.

## Apache Tomcat

Tomcat is a Java application server. It runs WARs. It is not the same program as the Apache HTTP Server, even though the names look related. HTTP Server serves files. Tomcat runs Java web applications.

I need a JDK, then the Tomcat tarball:

```bash
sudo yum install java-1.8.0-openjdk-devel
wget https://downloads.apache.org/tomcat/tomcat-8/v8.5.53/bin/apache-tomcat-8.5.53.tar.gz
tar xvf apache-tomcat-8.5.53.tar.gz
./apache-tomcat-8.5.53/bin/startup.sh
```

I open `http://localhost:8080`. Tomcat’s own welcome page listens on **8080**, not 80.

Folders inside the Tomcat directory:

| Folder | What I use it for |
| --- | --- |
| `bin` | `startup.sh` and `shutdown.sh` |
| `conf` | configuration, especially `server.xml` |
| `lib` | libraries Tomcat itself needs |
| `logs` | `catalina.out` and the access logs |
| `temp` | temporary files |
| `webapps` | where I drop applications |
| `work` | compiled JSP output |

In `conf/server.xml` the connector is the line that sets the port:

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

`redirectPort="8443"` is where Tomcat sends a request that must switch to HTTPS. I leave it alone until I am setting up TLS.

I build the Java web app into `app.war` (`jar -cvf app.war ...`, or `mvn package`, or `gradle build`) and copy that file into `webapps`. Tomcat unpacks it and serves it at `http://localhost:8080/app`.

A WAR contains `WEB-INF`, `META-INF`, HTML, JSPs, and images. I do not unpack it by hand unless I am debugging. I watch the log:

```bash
cat ~/apache-tomcat-8.5.53/logs/catalina.out
```

I look for `Deployment of web application archive ... app.war has finished` and `Server startup`. If the WAR failed, the reason is in this file, a few lines above the failure.

## A Python app with Flask

A small project looks like this:

```text
my-application/
  main.py
  requirements.txt
  config/
  routes/
  services/
  db/
  tests/
```

```bash
pip3 install -r requirements.txt
python3 main.py
```

`main.py` in the simplest form:

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, World!"

if __name__ == "__main__":
    app.run()
```

The development server prints that it is listening on `http://127.0.0.1:5000/` and warns me not to use it in production. I take that warning seriously. For a real deployment I run a WSGI server. The ones I will see are Gunicorn, uWSGI, Gevent, and Twisted. Gunicorn is the one I practice:

```bash
gunicorn main:app -w 2
```

`main:app` means “in the file `main.py`, use the object named `app`.” `-w 2` starts two worker processes. Gunicorn listens on port 8000 by default. The log line `Listening at: http://127.0.0.1:8000` is the address I test with curl.

## A Node.js app with Express

```text
my-application/
  package.json
  app.js
  public/
  routes/
  services/
  config/
  tests/
```

`app.js`:

```javascript
const express = require("express");
const app = express();

app.get("/products", (req, res) =>
  res.send(getProductList()));

app.listen(3000);
```

`package.json` also holds scripts:

```json
{
  "scripts": {
    "start": "NODE_ENV=production node app.js",
    "start:dev": "NODE_ENV=dev node app.js"
  }
}
```

```bash
npm install
npm run start:dev
```

I then open `http://localhost:3000`. `npm run` looks up the script name. `node app.js` is the same start without the environment variable the script sets.

The development process is still one fragile process. In production I put a process manager in front so a crash restarts the app. Names I remember: pm2, forever, supervisord. pm2 is the one I practice:

```bash
pm2 start app.js
pm2 start app.js -i 4
```

`-i 4` runs four instances and shares the port among them.

## Which server am I looking at?

| I was given | I start it with | Default port in these labs |
| --- | --- | --- |
| Static files, Apache | `systemctl start httpd` | 80 |
| A `.war` | Tomcat `startup.sh`, file in `webapps` | 8080 |
| Flask `main.py` | `gunicorn main:app` | 8000 |
| Express `app.js` | `npm start` or `pm2 start app.js` | 3000 |

If two of these fail to start, I check whether they are fighting over the same port. The next note is about which address and which port I should actually open in the browser.
