
Maven is a project management tool.

## JAR files

You may have hundreds of files in your project, when you compile each of them, you will get several `.class` files. How do you send these files to someone? You can't send one file at a time, that's too tedious. Instead, you can zip them. This is what a JAR (Java Archive) does. 

![](../assets/Pasted%20image%2020261225094945.png)
Advantages:

- Allows sharing of java code easily.
- Allows use of external libraries. (Difference between a library and application? - libraries do not contain executable code)
	Note: When you create a jar file, it doesn't include the external jar files IF you're making a library. It will contain a special file (`pom.xml`) to specify the dependencies. If you're creating an application, it will be self contained, ie, it will contain all jar dependencies. 

![](../assets/Pasted%20image%2020261225095823.png)

How does the JVM know where to find the classes? - The answer is classpath. Basically JVM searches in your `.class` files first, then it searches into the 3rd part `.jar` files. 


## Why maven?

Your project may have a lot of dependencies. It is stupid to manually download all of them. Plus how would you match the versions? Also, if you make a library, you would have to specify the dependencies, which would require other people to again download these dependencies. These dependencies can also have their own dependencies. 

Problems:

- Manual work
- Version mismatch
- Transitive/recursive dependencies


## Maven

Maven does the following:

- Maintains a standard folder structure
- Helps compiling java code
- Creates JAR files
- Downloads dependencies

Maven maintains the following folder structure:

```
my-app/
├── pom.xml                  # Project Object Model: dependencies, plugins, build config
└── src/
    ├── main/                # Code and resources that go into the final artifact
    │   ├── java/            # Application Java source code
    │   ├── resources/       # Runtime non-Java files (application.properties, XML, templates)
    │   └── webapp/          # Web resources (HTML, CSS, JS) if packaging as a WAR
    └── test/                # Code and resources used only during testing of your java application
        ├── java/            # Unit & integration tests (mirrors main/java package structure)
        └── resources/       # Test-only configs and test data
target/                      # Build output (auto-generated; do not commit to Git)
├── classes/                 # Compiled .class files + copied main/resources
├── test-classes/            # Compiled test .class files + copied test/resources
└── my-app-1.0.0.jar         # Final packaged artifact (.jar or .war)
```

![](../assets/Pasted%20image%2020261225102022.png)

`com.example` = Group
`demo` = Artifact
`com.example.demo` = Package name

This can be set using spring initializr.

Your application root should be the package name (`com.example.demo`). You should create files and directories inside here!


Spring Boot keeps Maven's exact `src/main/java` and `src/main/resources` layout, then adds **auto-configured conventions** inside `resources/` and a standard **layered package structure** inside `java/`:
```
my-app/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/app/
    │   │   ├── Application.java          # @SpringBootApplication entry point
    │   │   ├── controller/               # @RestController / @Controller (HTTP layer)
    │   │   ├── service/                  # @Service (business logic)
    │   │   ├── repository/               # @Repository / JpaRepository (DB layer)
    │   │   ├── model/ (or entity/)       # @Entity classes mapped to DB tables
    │   │   ├── dto/                      # Request/response payload objects
    │   │   └── config/                   # @Configuration beans (Security, CORS, etc.)
    │   └── resources/
    │       ├── application.properties    # (or .yml) Spring Boot config
    │       ├── static/                   # Served directly as-is (CSS, JS, images, index.html)
    │       └── templates/                # Server-side view templates (Thymeleaf, Mustache)
    └── test/
        └── java/com/example/app/
            └── ApplicationTests.java     # @SpringBootTest
```


## How maven manages dependencies (`pom.xml`)

```xml

Every pom.xml file starts with a <project>
The part from xmlns=... describes the pom.xml schema
<project xmlns="http://maven.apache.org/POM/4.0.0" ...> 

	version of pom:
    <modelVersion>4.0.0</modelVersion>

    1. Parent (Inheritance)
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.x.x</version>
    </parent>

    2. Project name (Uniquely identifies the project)
    convention: reverse your domain name!
    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>0.0.1-SNAPSHOT</version> (SNAPSHOT means the project is in working phase and may have bugs)
    <packaging>jar</packaging> <!-- defaults to jar -->

    3. Properties (key value pairs)
    <properties>
	    java.version=21
        <java.version>21</java.version>
	    You can cook your own key-value pairs too. To use them in the pom.xml file, do ${author.name}
        <author.name>Romit</author.name>
    </properties>

    4. Dependencies (Libraries your code needs)
    <dependencies>
	    
	    Every dependency must have a groupid and artifactid
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        To get dependencies for your project, go to mavenrepository.com and copy the dependency code
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    5. Build (Plugins & compilation/packaging rules)
    <build>
	    required for maven lifecycle
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

In Maven, external dependencies (the downloaded `.jar` files) are **not** stored inside your project folder, they live in your global local repository on disk, and VS Code just references them from there.

- **On disk (Linux / macOS):** `~/.m2/repository/`
- **On disk (Windows):** `C:\Users\<your-username>\.m2\repository\`

They are nested by `groupId` / `artifactId` / `version` (e.g., `spring-boot-starter-web` sits under `~/.m2/repository/org/springframework/boot/spring-boot-starter-web/<version>/`).

Take a look at this:

![](../assets/Pasted%20image%2020261225111353.png)

This folder structure actually means the dependency has dependencies.


### Inheritance in `pom.xml`?

pom.xml supports inheritance. Every pom.xml file inherits from the super pom.

```
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>4.2.1</version>
	<relativePath/> <!-- lookup parent from repository -->
</parent>
```

This is done because pom files actually contain more information than you think they do. A child combines its information from the parent. The *Effective POM* is what gets used. 

For example, 

```xml
  <repositories>
    <repository>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
      <id>central</id>
      <name>Central Repository</name>
      <url>https://repo.maven.apache.org/maven2</url>
    </repository>
  </repositories>
```

You may find `<repositories>` tag in the effective POM. This actually specifies the repositories to fetch dependencies from.


## Maven repositories

Maven actually uses these kind of repositories:

- Central repository
- Local repository (cached dependencies under `~/.m2/repository/`). This is why build is slow the first time.
- Other remote repositories

	Edit your pom.xml to add one:
	
	![](../assets/Pasted%20image%2020261225113249.png)


Complete flow:

![](../assets/Pasted%20image%2020261225113411.png)


## Maven lifecycle

Your project, during development goes through many phases. Maven handles this.

### Maven lifecycle commands

| Command / Option | What It Does                                                                                                  | Folder Structure / Files Changed                                                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`clean`**      | Deletes the entire build output directory to start fresh.                                                     | Removes **`target/`** and everything inside it.                                                                                                                                                                                   |
| **`validate`**   | Checks that `pom.xml` is valid and all required project metadata is present.                                  | None.                                                                                                                                                                                                                             |
| **`compile`**    | Compiles application source code (`src/main/java`) and copies `src/main/resources`.                           | Creates **`target/classes/`** (with `.class` files + copied resources) and **`target/generated-sources/`** (if annotation processors run, e.g., Lombok).                                                                          |
| **`test`**       | Runs unit tests (JUnit/TestNG) after compiling both main and test sources. Tests should be under `src/test`.  | Creates **`target/test-classes/`** (compiled test `.class` files + test resources) and **`target/surefire-reports/`** (text/XML test reports).                                                                                    |
| **`package`**    | Packages the compiled code into a distributable artifact (e.g., `.jar` or `.war`) as defined in `pom.xml`.    | Adds **`target/<artifactId>-<version>.jar`** (or `.war`), **`target/maven-archiver/pom.properties`**, and (if using Spring Boot) renames the plain jar to **`.jar.original`** while making the main `.jar` an executable fat jar. |
| **`verify`**     | Runs integration tests and quality checks on the packaged artifact (your application!)                        | Adds **`target/failsafe-reports/`** (if integration tests are configured).                                                                                                                                                        |
| **`install`**    | Installs the packaged artifact into your **local** Maven repository so other local projects can depend on it. | No new files in your project. Copies the `.jar` and `pom.xml` to **`~/.m2/repository/<groupId>/<artifactId>/<version>/`**. So this means `./m2` repository also holds your project jar file!                                      |
| **`site`**       | Generates HTML project documentation and reports.                                                             | Creates **`target/site/`** (HTML/CSS documentation files).                                                                                                                                                                        |
| **`deploy`**     | Uploads the final artifact to a **remote** repository (e.g., Nexus, Artifactory, Maven Central).              | No new files in your project; pushes your application `.jar` and `pom.xml` over the network.                                                                                                                                      |


Maven divides lifecycle into 3 parts:

1. clean lifecycle (`clean`)
2. default lifecycle (validate->compile->test->package->verify->install->deploy)

	Important: If you try one command, the commands before it also run! (example- `test` causes `validate` and `compile` to run)
3. site lifecycle (`site`)


You can also chain commands. For example, a popular command is:

```
./mvnw clean install
```

This cleans, then installs.


Sources: https://www.youtube.com/watch?v=N2EXGMJVwUU&list=PLEYgx5hMdopw&index=3, Gemini Helium

