Deliverable 3: MVP 

 

 

 

 

____________________________________________________________ 

 

1. Architecture & Data 

 

1.1 Deployment Diagram
Here is the Deployment Diagram of EAFINDERS website:

https://github.com/JoseDanielCU/Eafinders-Project/blob/main/Deployment%20Diagram.jpg

Python, django, javascript, framework, bootstrap (last versions) 

Pycharm IDE 

 

No changes were made 









1.2 Component Diagram
Here is the Component Diagram of EAFINDERS website:

https://github.com/JoseDanielCU/Eafinders-Project/blob/main/Component%20Diagram.jpg

Descriptions for each module: 

-Login system: Initializes user panel and deploys the login and register options as buttoms. 


-User panel: The User panel is the main dashboard for logged-in users and provides an overview and view of registered users. From here, users can navigate to different sections of the platform.  

 

-Admin panel: manages the user accounts and the forums with report systems and besides has log out system. 

 

-User login: The user login feature allows individuals to sign into their accounts using their credentials. It verifies user identity and grants access to personalized content and features. 

 

-Edit profile: This feature enables users to update their personal information, such as their name, bio, profile picture, and other preferences. Users can also customize their settings. 

 

-Search forums and people: It has the modules of search people and forums by name with the option to look at the profile info. 

 

-Add friends: Users can send friend requests to others on the platform, building a network of contacts. Once a request is accepted, both users can communicate directly and see each other’s activities. 

 

-Delete friends: This feature lets users remove friends from their network. Once removed, the connection between the two users is terminated, and they no longer have access to each other’s content. 

 

-Report log: The report log module allows users to report inappropriate content or behavior within the platform. Admins can view these reports and take appropriate action based on the severity of the issue. 

 

-Log out: This feature allows users to securely log out of their accounts, ending their session and preventing unauthorized access to their profile on shared devices. 

 

-Manage users: Admins can use this module to view and manage user accounts, based on platform rules or user behavior 

 

-Manage reports: Admins review and handle reports submitted by users regarding inappropriate content or behavior 

 














1.3 Data Model
Here is the data model (RDS) of EAFINDERS website in png and xmi format:

https://github.com/JoseDanielCU/Eafinders-Project/blob/main/DatabaseDiagram(RDS).png
https://github.com/JoseDanielCU/Eafinders-Project/blob/main/EafindersDatabase(RDS).xmi
Data dictionary (all elements of the data model are listed and briefly described): 

1. Users Module 

-Manages user-related information such as personal details (name, email, career), profile picture, and authentication data (password). 

-Acts as a central entity connecting other modules, such as friends, chats, forums, and comments. 

2. Friends Module 

-Handles friend relationships between users. 

-Includes attributes to indicate if two users are friends (e.g., Is_Friend as a boolean value). 

3. Chats Module 

-PrivateChats: Manages one-on-one private messages between users. Includes the message content, sender, and timestamp. 

-PublicChats: Handles messages in public chat rooms, storing the content, sender, and timestamp. 

4. Forums Module 

-Manages user-created discussion forums. 

-Includes forum details such as the title, content, creator, and creation timestamp. 

-Connected to forum comments, allowing users to engage in discussions. 

5. Forum Comments Module 

-Allows users to comment on forum discussions. 

-Stores the comment details, including the user who posted it, the associated forum, and the timestamp. 

6. Likes Module 

-Manages user "likes" on forum comments or public chat messages. 

-Tracks which comments or messages have been liked by users. 

7. Reports Module 

-Handles the reporting of inappropriate content by users. 

-Supports reporting for forum comments, public chat messages, and other users. 

These modules work together to support a social platform with user interactions, messaging, forums, and content moderation functionalities. 
 

 

 

 

 





















2. Corporate Image 

![Captura de pantalla 2024-10-25 164645](https://github.com/user-attachments/assets/7c8edde6-9d71-4b43-b69b-cd2561d8dd3a)


![Captura de pantalla 2024-10-25 164830](https://github.com/user-attachments/assets/4342a341-7257-42da-be5a-e491ce75f201)

Elements that determine the identity of your brand (project):  

EAFINDERS aims to simplify social connections for eafit university students by using their university email addresses, avoiding the problem of searching for usernames on platforms like Instagram or Twitter. The platform is designed to help new students easily find others in their academic program or with similar interests through hobbies or career forums. It provides a structured environment where students can engage in focused discussions and quickly gather opinions from other people. The main advantage is the ease of connecting with people in the same field or with shared interests, improving the overall university experience. 























3. Repository 

 

Here is the link of the repository of the actual development:

https://github.com/JoseDanielCU/Eafinders-Project/tree/Development

 

 



















4. Format for Acceptance and Usability Testing (Developed in spanish) 

 

Protocolo de investigación de usuarios 

EAFINDERS 

Objetivo Principal 

Evaluar la usabilidad de la aplicación web eafinders, con el fin de garantizar una experiencia eficaz, eficiente y satisfactoria para los estudiantes que deseen en la aplicación agregar amigos, eliminar amigos, etc. 

 

Metodología 

Para llevar a cabo esta prueba, se contará con la participación de tres estudiantes, quienes serán convocados por el equipo de trabajo del equipo EAFINDERS. Se les presentará la aplicación web eafinders, se les asignarán tareas específicas y, con el apoyo de un sistema de grabación y observación, se registrarán los elementos y funcionalidades en las que se centren principalmente. 

 

Logística de la Prueba 

Lugar: El estudio se llevará a cabo en la universidad EAFIT. 

Fecha: Martes 25 de abril de 2024. 

Hora: La preparación de la prueba iniciará a las 5:00 pm, seguida por la realización de la prueba con los usuarios a las 5:30 pm. 

 

Personas: 

1 persona estará a cargo de operar el sistema de grabación. 

2 moderadores serán responsables de liderar la prueba y tomar notas durante su desarrollo. 

3 usuarios finales quienes realizarán la prueba. 

 

Equipos: 

Sistema de grabación. 

2 computadores. 

 

Prueba: 

Aplicación web eafinders. 

 

Muestra 

2 estudiantes: Estudiantes que buscan establecer conexiones y amistades. 

2 estudiantes de segundo y tercer año: Estudiantes que pueden ofrecer monitorías y desean compartir su experiencia. 

 

Flujo de Actividades de una Sesión 

Una vez se encuentre el equipo, se realizarán las siguientes actividades: 

Adecuación del equipo para la prueba. 

Contextualización del usuario de prueba. 

Ejecución de la sesión (realización de tareas y preguntas). 

Agradecimiento al usuario por su participación en la investigación. 

 

Hipótesis, Tareas y Preguntas 

 

Hipótesis #1 

El usuario puede conectarse con otros estudiantes y hacer amigos de manera eficaz y eficiente 

. 

Preguntas Previas: 

¿Cómo ha sido su experiencia al hacer nuevos amigos en la universidad? 

¿Qué características considera importantes en una aplicación para conocer nuevos amigos? 

 

Tarea #1: Usted desea hacer nuevos amigos en la universidad. Por favor, utilice la aplicación eafinders para enviar una solicitud de amistad a un compañero que comparta sus intereses académicos. 

 

Preguntas Posteriores: 

¿Le resultó fácil encontrar compañeros con intereses similares? 

¿Qué funcionalidades adicionales le gustaría ver en la aplicación para facilitar la conexión con otros? 

 

 

Criterio de Evaluación: 

2 de 4 usuarios completan correctamente la tarea. 

3 de 4 usuarios completan la tarea en un rango de tiempo de 1 a 2 minutos. 

 

Hipótesis #2 

El usuario puede eliminar amigos de manera eficaz y eficiente. 

 

Preguntas Previas: 

¿Qué tan fácil le resulta administrar su lista de amigos actualmente? 

¿Qué consideraciones tiene al eliminar amigos en una aplicación? 

 

Tarea #2: Usted desea eliminar a un amigo de su lista en la aplicación eafinders. Por favor, proceda a eliminar a un amigo de su lista de contactos. 

 

Preguntas Posteriores: 

¿Fue sencillo encontrar la opción para eliminar a un amigo? 

¿Qué mejoras sugeriría para hacer este proceso más claro o fácil? 

 

Criterio de Evaluación: 

2 de 4 usuarios completan correctamente la tarea. 

3 de 4 usuarios completan la tarea en menos de 60 segundos 

 

Hipótesis #3

El usuario puede crear un nuevo foro de manera eficaz y eficiente.

Preguntas Previas:

¿Qué tan fácil le resulta crear foros actualmente?


¿Qué características considera importantes al crear un nuevo foro en una aplicación?


Tarea #2: Usted desea crear un nuevo foro en la aplicación eafinders. Por favor, proceda a crear un nuevo foro y complete los detalles necesarios para su configuración.

Preguntas Posteriores:

¿Fue sencillo encontrar la opción para crear un nuevo foro?

¿Qué mejoras sugeriría para hacer este proceso más claro o fácil?

Criterio de Evaluación:

2 de 4 usuarios completan correctamente la tarea.

3 de 4 usuarios completan la tarea en menos de 60 segundos.



Hipótesis #4

El usuario puede editar su perfil de manera eficaz y eficiente.

Preguntas Previas:

¿Qué tan fácil le resulta modificar la información de su perfil actualmente?

¿Qué aspectos considera más importantes al editar su perfil en una aplicación?

Tarea #2: Usted desea editar su perfil en la aplicación eafinders. Por favor, proceda a actualizar la información de su perfil, como nombre, foto de perfil o cualquier otro detalle.

Preguntas Posteriores:

¿Fue sencillo encontrar la opción para editar el perfil?


¿Qué mejoras sugeriría para hacer este proceso más claro o fácil?
Criterio de Evaluación:

2 de 4 usuarios completan correctamente la tarea.


3 de 4 usuarios completan la tarea en menos de 60 segundos.


 

 

 

Videos:

https://youtu.be/WQuA4EHxPh8?si=CGjazS8qhczUInZx



https://youtu.be/fJAXdgIQX00?si=_DNPumN3tKbJir5q

 

 

















5. Project Management 

 

5.1. Backlog 

Requirement: Login System

Acceptance Criteria:
Users can log in with their email and password.
The system displays error messages for incorrect credentials.
The user's session remains active until manually logged out.
Status: Complete
Tasks:
Implement the login functionality (Camilo Melo).
Add error handling and credential validation (Camilo Melo).
Test the login flow (Jose Castañeda).
Requirement: Reporting System for Forums and Public Chats

Acceptance Criteria:
Users can report inappropriate posts and messages.
The system logs reports for review by an administrator.
A confirmation is displayed to the user after submitting a report.
Status: Complete
Tasks:
Implement the interface for reporting posts and messages (Nicol Garcia).
Develop the logic for storing and managing reports (Nicol Garcia).
Test the reporting flow and error handling (Martin Caballero).
Requirement: View User Profiles

Acceptance Criteria:
Users can view their own profile and other users' profiles.
Profile information includes name, photo, friends, and posts.
Status: Complete
Tasks:
Implement the user profile view (Miguel Gomez).
Integrate the functionality for viewing other users' profiles (Miguel Gomez).
Test profile viewing and access permissions (Jose Castañeda).
Requirement: Search Panel

Acceptance Criteria:
Users can search for other users and forums.
The search panel displays relevant results based on keywords.
Status: Complete
Tasks:
Develop the search interface (Camilo Melo).
Implement the logic for search and result filtering (Martin Caballero).
Test search functionality and result relevance (Nicol Garcia).
Requirement: Forum Creation

Acceptance Criteria:
Users can create a new forum with a title, description, and category.
The created forums appear in the list of available forums.
Status: Complete
Tasks:
Design the interface for forum creation (Martin Caballero).
Implement the functionality to save forum data (Camilo Melo).
Validate required fields when creating a forum (Miguel Gomez).
Test forum creation and error handling (Nicol Garcia).
Requirement: Notification System

Acceptance Criteria:
Users receive notifications about relevant activities (new friends, messages, etc.).
Notifications can be marked as read or deleted.
Status: Complete
Tasks:
Develop the notification system (Nicol Garcia).
Implement the display and management of notifications (Jose Castañeda).
Test notification delivery and display (Martin Caballero).
Requirement: Private Chats

Acceptance Criteria:
Users can send private messages to other users.
The system displays notifications for new messages.
Status: Complete
Tasks:
Implement private messaging functionality (Miguel Gomez).
Design the private chat interface (Camilo Melo).
Test message sending and receiving (Nicol Garcia).
Requirement: Edit User Profile

Acceptance Criteria:
Users can edit their name, profile picture, and other details.
Changes are immediately reflected in the profile.
Status: Complete
Tasks:
Implement profile editing functionality (Martin Caballero).
Add validation and error handling for profile edits (Jose Castañeda).
Test profile editing and data updates (Camilo Melo).

      
 

 

5.2. Weekly Meetings 

What did you do last week? 
R//: Last week we were finishing some of the requirement and functionalities of our project, with the aim of improving it and have a better version of it  

 

What are you going to do this week? 

R//: This week we are going to prepare the request for stage 3, right after the usability test of the webpage. 

 

Are there any obstacles in the way? 

R//: Nothing to report, everything is going very well. 

 

 

 

 

 

5.3. Retrospective 

What should we continue to do (best practices)? 

Weekly Stand-ups: Maintain daily stand-up meetings to ensure clear communication and alignment within the team. 

Code Reviews: Continue conducting thorough code reviews to improve code quality and knowledge sharing among team members. 

User Feedback: Keep gathering user feedback after each sprint to understand their needs and enhance the product accordingly. 

 

What should we start doing (process improvements)? 

Timeboxing Meetings: Implement strict time limits for meetings to ensure they remain focused and efficient. 

Retrospective Action Items: Establish a dedicated follow-up process for action items from retrospectives to ensure they are addressed in future sprints. 

 

What should we stop doing (process problems and bottlenecks)? 

Overcommitting: Stop taking on more work than the team can handle in a sprint, as this leads to burnout and incomplete tasks. 

 

6. Sprint Review 

 

During the recent sprint, our team successfully completed the development and integration of several core features for the EAFINDERS platform. This includes the login system, reporting functionalities for forums and chats, user profile viewing, search panel, forum creation, notification system, private messaging, and profile editing. Each task was distributed among the team members, who collaborated to ensure seamless implementation and testing.

2. The demos were tested in the following videos:
-https://youtu.be/fJAXdgIQX00?si=_DNPumN3tKbJir5q

-https://youtu.be/WQuA4EHxPh8?si=CGjazS8qhczUInZx

 

Note: Review is made during class time. 

 

 

 

 

 

 

 

 

 