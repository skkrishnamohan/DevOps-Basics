# How applications run

DevOps work is full of other people’s applications. I do not need to be a developer in Java, Node.js, and Python. I need to recognise which kind of program I was handed, how it is built, where its libraries live, and how to start it.

The three languages I keep meeting, and the ones these labs use, are Java, JavaScript on Node.js, and Python.

## Compiled and interpreted

Some languages are compiled. C and C++ are the classic examples, and Java starts life the same way: a compiler reads the source. Some languages are interpreted: I hand the source to a program that runs it, which is how I experience Python and Node.js day to day.

The source file is text a person can read. The CPU wants machine code, the `0`s and `1`s. Something in the middle has to translate.

### A compiled program, using Java as the example

1. I write `MyClass.java`.
2. `javac MyClass.java` compiles it to `MyClass.class`.
3. `java MyClass` runs it and prints `Hello World`.

```java
public class MyClass {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

The `.class` file is not source anymore. I cannot usefully edit it with vi. If I only have the `.class` or a jar, I can run it, and I need the source (or a new build) to change it.

### An interpreted program, using Python as the example

1. I write `main.py`.
2. `python main.py` runs it.

```python
def print_message():
    print("Hello World")

if __name__ == "__main__":
    print_message()
```

There is no separate compile step I have to remember before the lab. The `python` program reads the file and runs it.

Under the hood both worlds often use a middle form called bytecode. Python compiles `main.py` to bytecode (`main.pyc`) and a Python virtual machine executes that. Java compiles to bytecode in the `.class` file and the Java Virtual Machine executes that. I remember this so that “interpreted” does not make me think the CPU runs my `.py` file directly. It also explains why the runtime (`python`, `java`, `node`) has to be installed on the server even after the application is “built.”

## Libraries

Applications do not reimplement files, math, HTTP, or encryption. They call libraries (also called packages or modules). A large part of “the install failed” is a missing library. Each language has a package manager so I can install those libraries by name:

- Java: the build tool (Maven, Gradle, or Ant) downloads libraries while it builds.
- Node.js: npm.
- Python: pip.

## What a build is

A build is the recipe that turns source into something I can ship. The steps I expect:

1. Compile, when the language has a compile step.
2. Run tests.
3. Package (a jar, a folder of JavaScript, a wheel).
4. Deliver that artifact to the server.

I always look for the project’s own build instructions. They differ. The filenames that tell me which world I am in:

| I see this file | I am in |
| --- | --- |
| `pom.xml` or `build.gradle` | Java, Maven or Gradle |
| `package.json` | Node.js |
| `requirements.txt` | Python |
| `*.java` | Java source |
| `*.py` | Python source |

## Java

Java is free and open source, with a long history of versions. I only need to read version numbers without getting tricked.

| Marketing version | What `java -version` often prints |
| --- | --- |
| 8 | `1.8` |
| 11 | `11` |
| 13 | `13` |

Older releases were numbered `1.5`, `1.6`, `1.7`, `1.8`. From 9 onward the leading `1.` dropped. If a lab says “install Java 8” and the version command prints `1.8.0_242`, that is Java 8. It is the right one.

### Install

One way is a tarball from the JDK site:

```bash
wget <the openjdk archive url>
tar -xvf openjdk-13.0.2_linux-x64_bin.tar.gz
/opt/jdk-13/bin/java -version
```

`tar -xvf` unpacks the archive. The binary is inside the unpacked folder, under `bin`. If `java -version` still prints an older system Java, I am running a different `java` than the one I just unpacked. I call it by the full path, or I put that `bin` directory first on my `PATH`.

On CentOS I can also install a package such as `java-1.8.0-openjdk-devel` with yum. The `-devel` package matters: it includes the compiler, `javac`. A runtime-only package can run a jar and still leave me unable to compile.

### JRE and JDK

- The **JRE** (Java Runtime Environment) runs Java programs. The `java` command lives here.
- The **JDK** (Java Development Kit) develops and builds them. It includes `javac` (compile), `jar` (package), `javadoc` (documentation), and debuggers such as `jdb`.

To run a program someone else already built, a JRE is enough. To compile on the server, I need a JDK. Current JDKs include the runtime, so installing a JDK gives me both. Before Java 9 the JRE was a separate piece people installed on production servers. I still read “JRE” in old docs and know it means “enough to run, not enough to compile.”

### Compile, package, document

```bash
javac MyClass.java
java MyClass
```

A real application is many classes plus libraries. A **JAR** (Java archive) is a zip-like file that holds them. A **WAR** (web archive) is the same idea for a web application, including HTML and images.

The manifest tells Java which class contains `main`:

```text
Main-Class: MyClass
```

```bash
jar cf MyApp.jar MyClass.class Service1.class Service2.class
java -jar MyApp.jar
```

`javadoc -d doc MyClass.java` writes HTML documentation into a `doc` folder. I rarely run javadoc by hand. The build tool does it.

The build I remember:

```text
develop  ->  javac  ->  jar  ->  javadoc
```

Doing those steps by hand gets old, so projects use a build tool:

- **Maven**
- **Gradle**
- **Ant**

Each of them compiles, packages, and documents. When a Java lab says “build the app,” I look for `mvn package` or `gradle build` rather than a list of `javac` lines. The output I then deploy is usually a `.jar` or a `.war`.

## Node.js

Node.js runs JavaScript on the server. It is free, open source, and runs on Linux, Windows, and macOS. Releases are numbered (12.x, 13.x, and so on). I install the major version the project asks for.

On CentOS, one path the labs use is NodeSource, then yum:

```bash
curl -sL https://rpm.nodesource.com/setup_13.x | bash -
yum install nodejs
node -v
```

`node -v` prints the version, for example `v13.10.1`.

A tiny program, `add.js`:

```javascript
let add = function (a, b) {
  return a + b;
};
const a = 10, b = 5;
console.log("Addition : " + add(a, b));
```

```bash
node add.js
```

prints `Addition : 15`. `node file.js` is the “run it” command, the same role as `python main.py`.

### npm

npm is the Node package manager. The public registry is npmjs.com. Packages cover files, web servers, databases, security, and a lot more.

```bash
npm -v
npm search file
npm install file
```

`npm install file` downloads the package into a `node_modules` folder next to my application and records what it installed. Inside the package I find `package.json`, a license, a readme, and the code.

`package.json` is the identity card of a package: name, version, the entry file (`main`), the license, and the other packages it needs (`dependencies` and `devDependencies`).

My application loads it with:

```javascript
var file = require("file");
file.mkdirs("/tmp/dir1");
```

Node looks for that package in a path list. I can print the list:

```bash
node -e "console.log(module.paths)"
```

It searches `node_modules` in the current project, then parent folders. `npm install file -g` installs it globally, which I use for tools I want on the whole machine. Libraries that belong to one app stay local, installed without `-g`, so the project carries its own versions.

Built-in modules ship with Node. I do not `npm install` them:

| Module | I use it to |
| --- | --- |
| `fs` | read and write files |
| `http` | run an HTTP server |
| `os` | ask the operating system questions |
| `events` | react to events |
| `tls` | speak TLS/SSL |
| `url` | take a URL string apart |

Modules I install because an application names them:

| Module | Role |
| --- | --- |
| `express` | a small web framework |
| `react` | user interfaces |
| `debug` | debug logging |
| `async` | asynchronous flow |
| `lodash` | helpers for arrays, objects, and strings |

An application’s `package.json` lists its dependencies with a version range. The usual way to prepare a project is:

```bash
npm install
```

with no package name. npm reads `package.json` and installs all of them into `node_modules`.

## Python

Python is free, open source, and cross-platform. Two generations matter:

- **Python 2**, roughly 2000–2020. Old labs still use it. It is end of life.
- **Python 3**, 2008 to today. This is the one I install for anything new.

They can live side by side. I always type the version explicitly so I do not “fix” the wrong one:

```bash
yum install python2
yum install python36
python2 -V
python3 -V
```

`python2` and `python3` open a prompt if I run them with no file. `exit()` leaves it. `python2 main.py` runs a file.

The `if __name__ == "__main__"` test means “only run this when the file is executed directly, not when another file imports it.” I leave that line alone when I am only trying to start an app.

### pip

pip installs Python libraries. Python 2 and Python 3 have different pips:

```bash
pip2 -V
pip3 -V
```

The version line tells me which interpreter the pip belongs to, for example `pip 9.0.3 from /usr/lib/python3.6/site-packages (python 3.6)`. If I use the wrong pip, the install succeeds and the program still says the module does not exist, because I installed it for the other Python.

```bash
pip3 install flask
pip3 show flask
```

`show` prints the version, the summary, and the location on disk. Flask lands in `site-packages`. That folder is on Python’s search path. I can print the path:

```bash
python3 -c "import sys; print(sys.path)"
```

A one-file web app then does `from flask import Flask`.

Projects pin versions in `requirements.txt`:

```text
Flask==0.10.1
Jinja2==2.7.3
MarkupSafe==0.23
Werkzeug==0.9.6
requests==2.3.0
gunicorn==18.0
```

Install every line:

```bash
pip3 install -r requirements.txt
```

Upgrade and remove:

```bash
pip3 install flask --upgrade
pip3 uninstall flask
```

I confirm the prompt before uninstall finishes. It lists the files it will delete.

Two older formats I still trip over in old docs:

- **easy_install** and eggs (`.egg`), from setuptools. I treat these as historical.
- **wheels** (`.whl`), which pip already knows how to install: `pip install app.whl`.

When a README says `pip install -r requirements.txt`, I check `pip -V` and use `pip3` if the app is Python 3.

## What I do when someone hands me an application

1. List the files. `package.json`, `requirements.txt`, or `pom.xml` tells me the language.
2. Install the runtime: JDK, Node, or Python, at the major version the project asks for.
3. Install dependencies: `mvn package` or `gradle build`, `npm install`, or `pip install -r requirements.txt`.
4. Run the start command the README gives (`java -jar`, `node app.js`, `python main.py`).
5. If it says a module is missing, I installed dependencies with the wrong package manager or the wrong language version. I check `java -version`, `node -v`, or `python3 -V` against the docs.
