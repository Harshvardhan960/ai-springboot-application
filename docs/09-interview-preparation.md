# Project Learning and Interview Q&A

Each topic records an interview-ready explanation and repeatable steps, including where to make the change and what result to expect. Never put credentials or secrets in this document.

## Project planning and documentation

### What does a project charter explain, and where do you write it?
**Interview answer:** A project charter summarizes the problem, intended users, proposed user experience, and desired outcome. It gives the team a shared purpose and scope before detailed requirements and implementation decisions are made.

**Steps and where:**
1. Open `docs/01-project-charter.md` from the repository root.
2. Under **Project**, describe the problem small software agencies face after meetings, who will use the tracker, how AI suggestions from transcripts are reviewed by a person, and the outcome the team wants.
3. Keep technical choices in a separate section such as **Technology**.
4. Save the file, then use it as input for `docs/02-requirements.md`.

## Spring Boot and Maven

### Why did IntelliJ report that Spring Boot packages could not be found?
**Interview answer:** The IDE was compiling the class without the Spring Boot Maven dependencies on its classpath. Linking the backend `pom.xml` as a Maven project and using the Spring Boot run configuration makes those dependencies available.

**Steps and where:**
1. In the Project pane, right-click `backend/pom.xml` and choose **Add as Maven Project**; if it is already linked, reload Maven projects from the Maven tool window.
2. In **Run → Edit Configurations**, choose the Spring Boot configuration for `MeetingTrackerApiApplication`, not the generic **Application → Unnamed** configuration.
3. Run the application. The Run window should show Spring Boot starting with its Maven dependencies available.

## PostgreSQL

### Why did Hibernate report that it could not determine the database dialect?
**Interview answer:** Hibernate could not connect to PostgreSQL to read its metadata because the database rejected the app user’s password. The dialect message was a follow-on error; correcting the database credentials fixed the connection.

**Steps and where:**
1. In `backend/src/main/resources/application.properties`, confirm the username is `meeting_tracker_app` and the URL points to `meeting_tracker_db`.
2. If the role password is unknown, connect to PostgreSQL as an administrator and run `\password meeting_tracker_app` in `psql`; enter a new password at the prompts.
3. In **Run → Edit Configurations → Spring Boot → MeetingTrackerApiApplication**, set `DB_PASSWORD` to that same password. Keep it out of source files and this Q&A document.
4. Make sure `application.properties` uses `spring.datasource.password=${DB_PASSWORD}`.
5. Restart the app. A successful startup should show Hikari adding a PostgreSQL connection and Hibernate displaying database information.

### How did you verify that the application and database were running?
**Interview answer:** The application log showed Tomcat listening on port 8080 and Hikari successfully opening a PostgreSQL connection. The Actuator health endpoint then returned `status: UP`.

**Steps and where:**
1. Start `MeetingTrackerApiApplication` from its Spring Boot run configuration in IntelliJ.
2. In the Run window, look for `Tomcat started on port 8080` and `HikariPool-1 - Added connection`.
3. Open `http://localhost:8080/actuator/health` in a browser. The expected JSON includes `"status":"UP"`.
