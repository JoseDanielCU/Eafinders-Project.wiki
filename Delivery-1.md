# Introduction
Eafinder is a social network hosted on a webpage meant to help students at the Universidad EAFIT form connections with their fellow students and facilitate discussions. The page is presented in a forum format.

## Purpose
This project is being developed to help students at the university form connections more easily at earlier semesters by being able to comment on internet discussions related to their major choice and hobbies, allowing each student to know what people share common interests.

## Scope
For the purposes of this project we will require a DBMS [alguien porfis complemente esto me quede sin ideas], the purpose of our DBMS is to keep track of our users' login information as keeping it safe, given that legal names and other potentially sensitive information could be stored in our databases [y pues, el propósito de cualquier otro producto que tengamos que añadir, no sé cuáles más poner]. [ni idea de cómo cumplir con el c y el d]

## Product Overview
This software is developed for the enjoyment of students in our university.

### Product Perspective
Our webpage is self-sustained and doesn't necessarily rely on other systems developed for the university thus far, mainly given the less professional and academic nature of the project.

### Product Functions
Our webpage is meant to connect people together using a forum format. At its core, our webpage can:
* Allow users to register and login,
* Allow guests to read forums, and users to create and participate in existing discussions.
* Allow users to join different forum communities.

### Limitations
Some possible limitations for the reach of our page include:
* Hardware limitations such as limited server capacity on our end, or lack of stable internet connection on the user's end.
* Security considerations regarding the type of information that can be posted by users and that can be stored on our databases.

## Definitions
DBMS: DataBase Management System

# Requirements

* User Registration:

Input: Username, Email, Password, Profile Picture.

Output: Confirmation message, User ID creation, Profile page initialization.

* Group Chat Creation:

Input: Group Name, Description, Privacy Settings (Public/Private).

Output: Confirmation message, Group ID creation, Redirect to group page.

* Forum Posting:

Input: Post Title, Content, Tags, Attached Files (if any).

Output: Post ID creation, Post visibility on forum, Confirmation message.


Difficulty making friends on campus: The platform takes on the challenge of forming connections in a college environment, particularly for introverted students or those new to campus.

Lack of specialized discussion platforms: It solves the problem of students not having a dedicated space to discuss specific study topics in depth, unlike generalized social media platforms.

Fragmented communication channels: The website integrates multiple communication channels (forums, chats, private groups) into a single platform, reducing the need for multiple apps or services.



# Specific requirements
1. Open Posts 

* Requirement: The system shall allow users to create and publish posts of up to 5,000 characters with the option to include images up to 10 MB in size. 

* Necessary: Essential for user interaction and content sharing. 

* Implementation Free: 

* Unambiguous: Clearly specifies the character and file size limits. 

* Consistent: Aligns with other content-sharing features. 

* Complete: No further explanation needed to understand what is required. 

* Singular: Only one capability is described (post creation). 

* Feasible: Technically achievable within standard web development practices. 

* Traceable: Can be traced to user needs for content creation and sharing. 

* Verifiable: Can be tested by creating posts within the defined constraints. 

2. User Registration 

* Requirement: The system shall require users to register with a valid email address and a password containing at least 8 characters, including one uppercase letter, one lowercase letter, one number, and one special character. 

* Necessary: Essential for user account creation and security. 

* Implementation Free: 

* Unambiguous: Clearly defines the password complexity requirements. 

* Consistent: Aligns with standard security practices. 

* Complete: Fully describes the requirement without needing further clarification. 

* Singular: Describes only the registration requirement. 

* Feasible: Achievable with current password management systems. 

* Traceable: Tied to security needs and user authentication. 

* Verifiable: Can be tested by attempting to register with passwords that meet or fail to meet the criteria. 

3. User Login 

* Requirement: The system shall authenticate users by matching the provided email and password with stored credentials, allowing access to the platform if the credentials are valid. 

* Necessary: Critical for user authentication and access control. 

* Implementation Free:  

* Unambiguous: Clearly describes the login process. 

* Consistent: Fits with other security and access requirements. 

* Complete: No further explanation required. 

* Singular: Focuses solely on user authentication. 

* Feasible: Implementable with standard authentication methods. 

* Traceable: Tied to user access requirements. 

* Verifiable: Testable by attempting to log in with valid and invalid credentials. 

4. Edit Profile 

* Requirement: The system shall allow users to edit their profile information, including username, bio, and profile picture, with changes being saved and reflected immediately. 

* Necessary: Essential for user customization and profile management. 

* Implementation Free:  

* Unambiguous: Clearly defines what can be edited and the expected outcome. 

* Consistent: Aligns with user control over their profile. 

* Complete: Fully describes the editing functionality. 

* Singular: Describes the profile editing capability. 

* Feasible: Achievable within the scope of user profile management. 

* Traceable: Linked to user personalization needs. 

* Verifiable: Can be tested by editing and saving profile information. 

5. Forums 

* Requirement: The system shall provide a forum feature that allows users to create threads and reply to existing threads

* Necessary: Critical for enabling discussions and information exchange. 

* Implementation Free:  

* Unambiguous: Clearly defines the capabilities and constraints of forum posts. 

* Consistent: Aligns with user interaction and content-sharing goals. 

* Complete: Fully describes the forum functionality. 

* Singular: Focuses solely on forum creation and interaction. 

* Feasible: Technically achievable with standard web forum frameworks. 

* Traceable: Tied to user needs for discussion and community engagement. 

* Verifiable: Can be tested by creating and interacting with forum threads. 

6. Global Chat 

* Requirement: The system shall provide a global chat feature that allows all online users to send and receive messages in real-time

* Necessary: Essential for real-time communication among users. 

* Implementation Free:  

* Unambiguous: Clearly defines the character limit and real-time requirement. 

* Consistent: Fits with the need for instant communication. 

* Complete: Fully describes the global chat functionality. 

* Singular: Describes only the chat capability. 

* Feasible: Achievable with current real-time communication technologies. 

* Traceable: Linked to user needs for communication. 

* Verifiable: Can be tested by sending and receiving messages within the chat. 

7. Add Friends 

* Requirement: The system shall allow users to send friend requests to other users and accept or decline incoming friend requests. 

* Necessary: Critical for social interaction and networking. 

* Implementation Free:  

* Unambiguous: Clearly describes the process of adding friends. 

* Consistent: Aligns with the social networking aspect of the platform. 

* Complete: Fully describes the friend request functionality. 

* Singular: Describes only the process of adding friends. 

* Feasible: Technically achievable within the platform’s social features. 

* Traceable: Linked to user needs for social connections. 

* Verifiable: Can be tested by sending and accepting friend requests. 

8. Delete Friends 

* Requirement: The system shall allow users to remove friends from their friend list, with the change being reflected immediately. 

* Necessary: Important for managing social connections. 

* Implementation Free:  

* Unambiguous: Clearly defines the capability to remove friends. 

* Consistent: Aligns with user control over social connections. 

* Complete: Fully describes the friend removal functionality. 

* Singular: Focuses solely on the removal process. 

* Feasible: Technically achievable. 

* Traceable: Linked to user needs for managing friendships. 

* Verifiable: Can be tested by removing a friend and checking the list. 

9. User and Forums Search 

* Requirement: The system shall provide a search feature that allows users to search for other users and forum topics using keywords, with results displayed in real-time. 

* Necessary: Critical for navigating and finding content within the platform. 

* Implementation Free:  

* Unambiguous: Clearly defines the scope and function of the search feature. 

* Consistent: Aligns with the need for content discovery. 

* Complete: Fully describes the search capability. 

* Singular: Describes only the search functionality. 

* Feasible: Achievable with current search technologies. 

* Traceable: Linked to user needs for finding information and users. 

* Verifiable: Can be tested by searching for specific keywords and validating the results. 

10. Monitors System 

* Requirement: The system shall allow designated monitors to provide academic advice to students through a dedicated interface. 

* Necessary: Essential for the academic support feature. 

* Implementation Free:  

* Unambiguous: Clearly defines the role and function of the monitors system. 

* Consistent: Aligns with the educational goals of the platform. 

* Complete: Fully describes the capability of the monitors system. 

* Singular: Describes only the advice-giving function. 

* Feasible: Technically achievable within the platform’s design. 

* Traceable: Linked to the need for academic support. 

* Verifiable: Can be tested by having a monitor provide advice through the system. 

11. University News 

* Requirement: The system shall display university news articles. 

* Necessary: Important for keeping users informed. 

* Implementation Free:  

* Unambiguous: Clearly defines the content limits for news articles. 

* Consistent: Aligns with the informational aspect of the platform. 

* Complete: Fully describes the university news feature. 

* Singular: Focuses only on the display of news articles. 

* Feasible: Achievable with standard content management systems. 

* Traceable: Linked to the need for distributing news. 

* Verifiable: Can be tested by posting and viewing a news article within the specified constraints. 

12. Reporting System 

* Requirement: The system shall allow users to report posts or users for inappropriate content, with reports being sent to moderators for review. 

* Necessary: Critical for maintaining community standards. 

* Implementation Free:  

* Unambiguous: Clearly defines the reporting process. 

* Consistent: Aligns with moderation and community management needs. 

* Complete: Fully describes the reporting functionality. 

* Singular: Describes only the process of reporting content. 

* Feasible: Technically achievable. 

* Traceable: Linked to the need for community safety. 

* Verifiable: Can be tested by submitting a report and verifying that it reaches moderators. 

13. Moderation System 

* Requirement: The system shall provide a moderation interface that allows moderators to review reported content and take actions such as deletion, warnings, or bans. 

* Necessary: Essential for maintaining platform integrity. 

* Implementation Free:  

* Unambiguous: Clearly defines the moderation capabilities. 

* Consistent: Aligns with community management needs. 

* Complete: Fully describes the moderation functionality. 

* Singular: Focuses solely on moderation actions. 

* Feasible: Achievable with standard moderation tools. 

* Traceable: Linked to the need for content and user management. 

* Verifiable: Can be tested by reviewing and taking action on reported content. 

14. Post Like System 

* Requirement: The system shall allow users to like posts, with each like being recorded and the like count being updated immediately. 

* Necessary: Important for user interaction and engagement. 

* Implementation Free:  

* Unambiguous: Clearly defines the liking process. 

* Consistent: Aligns with other interaction features. 

* Complete: Fully describes the post like functionality. 

* Singular: Describes only the process of liking posts. 

* Feasible: Technically achievable. 

* Traceable: Linked to the need for user engagement. 

* Verifiable: Can be tested by liking posts and checking the like count. 

15. Carpool System 

* Requirement: The system shall allow users to offer and join carpools, with each carpool listing including departure time, location, and number of available seats. 

* Necessary: Important for organizing shared travel. 

* Implementation Free:  

* Unambiguous: Clearly defines the information required for a carpool listing. 

* Consistent: Aligns with transportation needs of users. 

* Complete: Fully describes the carpool functionality. 

* Singular: Describes only the process of offering and joining carpools. 

* Feasible: Technically achievable. 

* Traceable: Linked to user needs for travel coordination. 

* Verifiable: Can be tested by creating and joining carpools. 

16. Student Store 

* Requirement: The system shall allow users to list items for sale, with each listing including a description, price, and images, and shall support transactions between users. 

* Necessary: Important for enabling an online marketplace. 

* Implementation Free:  

* Unambiguous: Clearly defines the requirements for item listings and transactions. 

* Consistent: Aligns with user needs for buying and selling. 

* Complete: Fully describes the student store functionality. 

* Singular: Describes only the process of listing and selling items. 

* Feasible: Technically achievable. 

* Traceable: Linked to the need for a marketplace. 

* Verifiable: Can be tested by listing items and completing transactions. 

17. Polls System 

* Requirement: The system shall allow users to create polls with up to 10 options and shall display the results in real-time as users vote. 

* Necessary: Important for gathering opinions and feedback. 

* Implementation Free:  

* Unambiguous: Clearly defines the poll creation and voting process. 

* Consistent: Aligns with user interaction needs. 

* Complete: Fully describes the polls system functionality. 

* Singular: Describes only the process of creating and voting in polls. 

* Feasible: Technically achievable. 

* Traceable: Linked to the need for user feedback and engagement. 

* Verifiable: Can be tested by creating polls and verifying the accuracy of the results. 

 

## External interfaces

1. Open Posts

* Name: Open Posts

* Description of Purpose: Allows users to create and share posts publicly in forums or specific groups.

* Source of Input: User-generated content.

* Destination of Output: Displayed in forums, user profiles, and group pages.

* Valid Range: Text length between 1 and 5000 characters, image files up to 10 MB.

* Units of Measure: Characters for text, MB for images.

* Timing: Immediate posting upon submission, visible in real-time.

* Relationships: Linked to user profiles, forums, and potentially other posts.

* Screen Formats/Organization: Post editor with a text box, media upload options, and post buttons.

* Window Formats/Organization: Main content area with sidebar options for category selection.

* Data Formats: UTF-8 for text, JPEG/PNG for images.

* Command Formats: Submit, cancel, preview.

* End Messages: "Your post has been successfully submitted."

2. User Register

* Name: User Registration

* Description of Purpose: Allows new users to create an account on the platform.

* Source of Input: User-provided details (name, email, password, etc.).

* Destination of Output: User database.

* Valid Range: Email in standard format, password with at least 8 characters.

* Units of Measure: Characters.

* Timing: Immediate account creation upon submission, redirect to login page.

* Relationships: Initial input for all other functions (login, profile creation).

* Screen Formats/Organization: Form fields for name, email, password, and other optional details.

* Window Formats/Organization: Full-screen form with progress indicators.

* Data Formats: JSON for data submission.

* Command Formats: Submit, reset.

* End Messages: "Registration successful. Please check your email to confirm your account."

3. User Login

* Name: User Login

* Description of Purpose: Authenticates users to access their accounts.

* Source of Input: Username/email and password.

* Destination of Output: Authentication system and user session creation.

* Valid Range: Email/username in standard format, valid password.

* Units of Measure: Characters.

* Timing: Immediate authentication and session creation upon submission.

* Relationships: Prerequisite for accessing user-specific content (profile, posts, etc.).

* Screen Formats/Organization: Login fields for email/username and password.

* Window Formats/Organization: Compact login window with options for forgotten password recovery.

* Data Formats: Encrypted JSON.

* Command Formats: Submit, forgot password.

* End Messages: "Login successful. Redirecting to your dashboard."

4. Edit Profile

* Name: Edit Profile

* Description of Purpose: Allows users to modify personal information and preferences.

* Source of Input: User-provided updates (bio, profile picture, etc.).

* Destination of Output: Updated user profile in the database.

* Valid Range: Text fields, image file size.

* Units of Measure: Characters, MB for images.

* Timing: Immediate update upon submission.

* Relationships: Updates linked to user posts, comments, and profile display.

* Screen Formats/Organization: Editable fields for profile information.

* Window Formats/Organization: Profile editing window with sections for different information.

* Data Formats: JSON, JPEG/PNG.

* Command Formats: Save, cancel.

* End Messages: "Your profile has been successfully updated."

5. Forums

* Name: Forums

* Description of Purpose: Facilitates discussions among users on various topics.

* Source of Input: User-generated content (posts, comments).

* Destination of Output: Forum pages, notifications to subscribed users.

* Valid Range: Text length and media attachments.

* Units of Measure: Characters, MB for media.

* Timing: Immediate post visibility, real-time updates.

* Relationships: Linked to user profiles, specific topics, and categories.

* Screen Formats/Organization: Organized by categories, threads, and posts.

* Window Formats/Organization: Main forum page with category navigation.

* Data Formats: UTF-8, JSON, JPEG/PNG.

* Command Formats: Post, reply, subscribe.

* End Messages: "Your post has been added to the forum."

6. Global Chat

* Name: Global Chat

* Description of Purpose: Allows real-time communication among all users.

* Source of Input: User messages.

* Destination of Output: Displayed in the chat window for all participants.

* Valid Range: Text length, media file size.

* Units of Measure: Characters, MB for media.

* Timing: Real-time message delivery.

* Relationships: Linked to user profiles and online status.

* Screen Formats/Organization: Chat window with input box and message history.

* Window Formats/Organization: Chat panel within the main site layout.

* Data Formats: JSON, UTF-8.

* Command Formats: Send, upload, emoji.

* End Messages: No end message; ongoing communication.

7. Add Friends

* Name: Add Friends

* Description of Purpose: Allows users to send and accept friend requests.

* Source of Input: User-initiated friend request.

* Destination of Output: Notification to the recipient and update in both users' friend lists.

* Valid Range: User IDs.

* Units of Measure: N/A.

* Timing: Immediate notification upon request and acceptance.

* Relationships: Linked to user profiles and friend-related features.

* Screen Formats/Organization: Profile page with friend request button.

* Window Formats/Organization: Pop-up or modal for sending/accepting requests.

* Data Formats: JSON.

* Command Formats: Add, accept, reject.

* End Messages: "Friend request sent" or "Friend request accepted."

8. Delete Friends

* Name: Delete Friends

* Description of Purpose: Allows users to remove someone from their friend list.

* Source of Input: User-initiated removal.

* Destination of Output: Update in both users' friend lists.

* Valid Range: User IDs.

* Units of Measure: N/A.

* Timing: Immediate update upon action.

* Relationships: Linked to user profiles and friend-related features.

* Screen Formats/Organization: Friend list with remove option.

* Window Formats/Organization: Pop-up confirmation window.

* Data Formats: JSON.

* Command Formats: Remove, confirm.

* End Messages: "Friend removed from your list."

9. User and Forums Search

* Name: User and Forums Search

* Description of Purpose: Allows users to search for other users or specific forum posts/topics.

* Source of Input: User search query.

* Destination of Output: Search results displayed on the screen.

* Valid Range: Keywords in various fields (username, post title, content).

* Units of Measure: Characters.

* Timing: Real-time or near-real-time search results.

* Relationships: Linked to user profiles, forums, posts.

* Screen Formats/Organization: Search bar with filter options.

* Window Formats/Organization: Search results page with categories for users, posts, topics.

* Data Formats: JSON.

* Command Formats: Search, filter.

* End Messages: No specific end message; display of results.

10. Monitors System

* Name: Monitors System

* Description of Purpose: Allows designated students (monitors) to provide academic advice to others.

* Source of Input: Advice or guidance from monitors.

* Destination of Output: Advice displayed to students seeking help.

* Valid Range: Text length and content relevance.

* Units of Measure: Characters.

* Timing: Real-time or scheduled advice sessions.

* Relationships: Linked to user profiles, academic topics.

* Screen Formats/Organization: Advice interface with input fields for monitors and display sections for students.

* Window Formats/Organization: Dedicated monitor dashboard and student view.

* Data Formats: JSON, UTF-8.

* Command Formats: Submit, schedule.

* End Messages: "Advice successfully submitted."

11. University News

* Name: University News

* Description of Purpose: Displays news and updates related to the university.

* Source of Input: University administration or authorized users.

* Destination of Output: News feed on the homepage or a dedicated section.

* Valid Range: Text length, media file size.

* Units of Measure: Characters, MB for media.

* Timing: Scheduled or immediate publication.

* Relationships: Linked to user profiles and homepage display.

* Screen Formats/Organization: News feed layout with headlines, images, and summaries.

* Window Formats/Organization: Homepage section or dedicated news page.

* Data Formats: JSON, UTF-8, JPEG/PNG.

* Command Formats: Publish, schedule.

* End Messages: "News successfully published."

12. Reporting System

* Name: Reporting System

* Description of Purpose: Allows users to report inappropriate content or behavior.

* Source of Input: User-generated reports.

* Destination of Output: Notifications to moderators, entry in the moderation queue.

* Valid Range: Report reason codes, description text.

* Units of Measure: Characters.

* Timing: Immediate notification to moderators.

* Relationships: Linked to moderation system and reported content.

* Screen Formats/Organization: Reporting interface with options for report reasons and additional comments.

* Window Formats/Organization: Pop-up report form.

* Data Formats: JSON.

* Command Formats: Submit, cancel.

* End Messages: "Report submitted. Thank you for helping us maintain a safe community."

13. Moderation System

* Name: Moderation System

* Description of Purpose: Enables moderators to review and manage reported content or behavior.

* Source of Input: Reports from users, content flagged for review.

* Destination of Output: Actions taken on content (deletion, warnings, bans).

* Valid Range: Content IDs, user IDs, action codes.

* Units of Measure: N/A.

* Timing: Real-time or scheduled moderation actions.

* Relationships: Linked to reporting system, user profiles, posts.

* Screen Formats/Organization: Moderator dashboard with tools for managing reports and actions.

* Window Formats/Organization: Moderation queue and detailed content review screens.

* Data Formats: JSON.

* Command Formats: Approve, delete, warn, ban.

* End Messages: "Action taken successfully."

14. Post Like System

* Name: Post Like System

* Description of Purpose: Allows users to like or react to posts.

* Source of Input: User interactions (likes).

* Destination of Output: Updated like count on posts, notifications to post authors.

* Valid Range: User IDs, post IDs.

* Units of Measure: N/A.

* Timing: Immediate update upon interaction.

* Relationships: Linked to user profiles and posts.

* Screen Formats/Organization: Like buttons on posts.

* Window Formats/Organization: Posts display with like counts.

* Data Formats: JSON.

* Command Formats: Like, unlike.

* End Messages: No specific end message; visual confirmation of the action.

15. Carpool System

* Name: Carpool System

* Description of Purpose: Enables users to organize or join carpools.

* Source of Input: User-generated carpool offers or requests.

* Destination of Output: Carpool listings, notifications to interested users.

* Valid Range: User locations, available seats, date/time.

* Units of Measure: Characters, dates, times.

* Timing: Scheduled rides, real-time matching.

* Relationships: Linked to user profiles and travel schedules.

* Screen Formats/Organization: Carpool creation form, search interface.

* Window Formats/Organization: Carpool dashboard with listings.

* Data Formats: JSON.

* Command Formats: Offer ride, search ride, join.

* End Messages: "Carpool created successfully."

16. Student Store

* Name: Student Store

* Description of Purpose: An online marketplace for students to buy or sell items.

* Source of Input: User-generated listings.

* Destination of Output: Storefront display, transaction records.

* Valid Range: Item descriptions, prices, images.

* Units of Measure: Characters, currency, MB for images.

* Timing: Listings are immediate or scheduled.

* Relationships: Linked to user profiles and transactions.

* Screen Formats/Organization: Product listing forms, shopping cart interface.

* Window Formats/Organization: Storefront with categories and filters.

* Data Formats: JSON, JPEG/PNG.

* Command Formats: Add to cart, purchase, list item.

* End Messages: "Item listed successfully."

17. Polls System

* Name: Polls System

* Description of Purpose: Allows users to create and participate in polls.

* Source of Input: Poll creator’s questions, user responses.

* Destination of Output: Poll results display, notifications to participants.

* Valid Range: Question text, options, response data.

* Units of Measure: Characters.

* Timing: Real-time voting and result updates.

* Relationships: Linked to user profiles, forum posts, and discussions.

* Screen Formats/Organization: Poll creation interface, voting interface.

* Window Formats/Organization: Polls section with active and closed polls.

* Data Formats: JSON.

* Command Formats: Create poll, vote, view results.

* End Messages: "Poll created successfully."


## Functions

* Open Posts: The ability for users to create, view, and manage public posts.

* User Register: The process of allowing new users to sign up and create an account.

* User Login: Authentication process for users to access their accounts.

* Edit Profile: Functionality allowing users to modify their personal information and preferences.

* Forums: A system for organizing discussions into categories or topics where users can post and interact.

* Global Chat: A real-time messaging system available to all users for general discussions.

* Add Friends: The ability for users to send and accept friend requests.

* Delete Friends: The option for users to remove someone from their friend list.

* User and Forums Search: A search functionality that allows users to find other users and specific forum posts or topics.

* Monitors System: A functionality that allows designated students (monitors) to provide academic advice to others, supporting peer-to-peer learning and 
guidance.

* University News: A section or feature dedicated to sharing updates and news related to the university.

* Reporting System: Functionality for users to report inappropriate content or behavior, triggering a review process.

* Moderation System: Tools and processes for moderators to manage content, enforce rules, and handle reports.

* Post Like System: A feature that allows users to like or react to posts.

* Carpool System: A feature enabling users to organize or join carpools, potentially with a matching and communication system.

* Student Store: An online marketplace or store where students can buy or sell items.

* Polls System: A feature allowing users to create and participate in polls.

## Usability requirements
* Effectiveness:
1. At least 95% of users should be able to complete key tasks (such as creating a forum, posting a message, or joining a carpool) without assistance or errors on their first attempt.
2. The system must have an error rate of less than 2% on critical tasks. Any errors that occur must be reported.
3. Users should be able to navigate to the desired section ( forums, carpooling , tutoring services) easily.

* Efficiency:
4. The application should minimize loading times, with a target of page load times under 2 seconds on average.
5. The application should be optimized to use minimal system resources (CPU, memory), ensuring smooth performance.
6. New users should require no more than 10 minutes to become familiar with the primary functions of the application.

* Satisfaction:
7. The interface should be visually appealing. The design should be consistent with the university's brand and be eye-catching for the target group of students.
8. The application should provide a mechanism for users to give feedback on their experience. This feedback should be monitored to continuously improve the usability of the system.

* Accessibility:
10. Users should have the option to customize certain aspects of the interface, such as text size, color contrast, and language, to suit their personal needs and preferences.

* Recovery:
11. The system should provide features that enable users to reverse actions, like deleting a post or exiting a forum, to avoid unintentional data loss.



## Performance requirements


* Initial Load Time: The webpage should load within 3 seconds for first-time visitors with a standard broadband connection (5 Mbps).

* Subsequent Load Time: The webpage should load within 1.5 seconds for returning visitors, taking advantage of caching mechanisms.

* Time to Interactive: The webpage should become fully interactive within 5 seconds for first-time visitors.

* Above-the-Fold Content: The content visible above the fold should load within 1 second.

* Time to First Byte (TTFB): The TTFB should be less than 200 ms.

* Input Latency: The delay between user input and visible response should be less than 100 ms.

* Animation Smoothness: All animations and transitions should run at a minimum of 60 frames per second (FPS).

* Performance for Low-End Devices: The webpage should be optimized to load within 5 seconds on low-end devices with a 3G connection.

* Graceful Degradation: The website should maintain core functionality and accessibility when JavaScript is disabled or on older browsers.

* Cross-Browser Performance: Ensure that the website performs consistently across all major browsers (Chrome, Firefox, Safari, Edge) and versions released within the last two years.

* Device Responsiveness: The site should be fully responsive and perform optimally on various devices, including desktops, tablets, and smartphones.

* Initial Load Time: The webpage should load within 3 seconds for first-time visitors with a standard broadband connection (5 Mbps).

* Subsequent Load Time: The webpage should load within 1.5 seconds for returning visitors, taking advantage of caching mechanisms.

* Time to Interactive: The webpage should become fully interactive within 5 seconds for first-time visitors.

* Above-the-Fold Content: The content visible above the fold should load within 1 second.

* Time to First Byte (TTFB): The TTFB should be less than 200 ms.

* Input Latency: The delay between user input and visible response should be less than 100 ms.

* Animation Smoothness: All animations and transitions should run at a minimum of 60 frames per second (FPS).

* Performance for Low-End Devices: The webpage should be optimized to load within 5 seconds on low-end devices with a 3G connection.

* Graceful Degradation: The website should maintain core functionality and accessibility when JavaScript is disabled or on older browsers.

* Cross-Browser Performance: Ensure that the website performs consistently across all major browsers (Chrome, Firefox, Safari, Edge) and versions released within the last two years.

* Device Responsiveness: The site should be fully responsive and perform optimally on various devices, including desktops, tablets, and smartphones.

## Logical database requirements
### **- Login:**

1. Types of data involved:

* Email Address (String)
* Password (String)
* Profile Picture (String - URL or Binary)
* User Description (String)

2. Frequency of use:

* Each time a user attempts to log in.

3. Access capabilities:

* Users can enter their email and password to access their account.
* The system verifies the email and password against the stored records.
* The profile picture and user description are loaded upon successful login for display purposes.

4. Data entities and their relationships:

* User ↔ Email Address (One-to-One): Each user has a unique email address.
* User ↔ Password (One-to-One): Each user has a password associated with their account.
* User ↔ Profile Picture (One-to-One): Each user has one profile picture.
* User ↔ User Description (One-to-One): Each user has a description associated with their profile.

5. Integrity constraints:

* The email address must be unique in the database.
* The password must be stored securely.
* The profile picture must be in a valid format and size.
* The user description should have a character limit to ensure it fits within the design of the platform.

6. Data retention requirements:

* The email, password, profile picture, and user description are retained as long as the user's account is active.

### **- Create Forums:**

1. Types of Data Involved:

* ForumID (Integer, Primary Key): Unique identifier for each forum.
* Forum Title (String): The name or title of the forum.
* Forum Description (String): Brief description of the forum and its purpose.
* Creation Date (Date): The date when the forum was created.
* Forum Owner (User Reference): The user who created the forum.

2. Frequency of Use:

* Each time a user wants to create a new forum.
* Each time a user joins or interacts with a forum.

3. Access Capabilities:

* Users must provide a title and a description to create a forum.
* The system records the creation date of the forum.
* Users can join or leave forums, and their membership is tracked.
* The forum is linked to the user who created it and to the users who join it.

4. Data Entities and Their Relationships:

* Forum ↔ ForumID (One-to-One): Each forum has a unique identifier.
* Forum ↔ Forum Title (One-to-One): Each forum has a unique title.
* Forum ↔ Forum Description (One-to-One): Each forum has a description.
* Forum ↔ Creation Date (One-to-One): Each forum has a creation date.
* Forum ↔ Forum Owner (Many-to-One): Each forum is created by a single user, but a user can create multiple forums.
* User ↔ Forum (Many-to-Many): Users can join multiple forums and each forum can have multiple users. This is managed through the ForumMemberships table.

5. Integrity Constraints:

* The ForumID must be unique.
* The title of the forum should be unique within the context of forums created by the same user.
* The description of the forum should fit within a character limit to ensure proper display.
* The creation date should be recorded automatically when the forum is created.
* The association between users and forums should be tracked accurately.

6. Data Retention Requirements:

* Information about the forum (ForumID, title, description, creation date, owner) is retained as long as the forum is active.
* Membership information (which users are members of which forums) is retained as long as the forum is active and as long as the user’s membership status is valid.
* If a forum is deleted, the related information should be removed.
* Membership records are updated when users join or leave forums.

### **-Create Posts:**

1. Types of Data Involved:

* PostID (Integer, Primary Key): Unique identifier for each post.
* Content (String): The content of the post.
* ImageURL (String, Nullable): URL or binary data for an image associated with the post; can be null if no image is included.
* Creation Date (Date): The date when the post was created.
* IsPublic (Boolean): Indicates if the post is public or specific to a forum.
* ForumID (Integer, Foreign Key, Nullable): References the ForumID of the forum if the post is specific to a forum; null if the post is public.
* UserID (Integer, Foreign Key): References the UserID of the user who created the post.

2. Frequency of Use:

* Each time a user creates a new post.

3. Access Capabilities:

* Users can create posts with content and optionally add an image.
* Users can specify whether the post is public or related to a specific forum.
* Public posts can be viewed by all users.
* Forum-specific posts are visible only to users who are members of the forum.

4. Data Entities and Their Relationships:

* Post ↔ PostID (One-to-One): Each post has a unique identifier.
* Post ↔ Content (One-to-One): Each post has content.
* Post ↔ ImageURL (One-to-One, Nullable): Each post can have an associated image.
* Post ↔ Creation Date (One-to-One): Each post has a creation date.
* Post ↔ IsPublic (One-to-One): Each post has a visibility status (public or forum-specific).
* Post ↔ ForumID (Many-to-One, Nullable): If the post is related to a forum, it references the ForumID; null for public posts.
* Post ↔ UserID (Many-to-One): Each post is created by a single user.
* User ↔ Post (One-to-Many): A user can create multiple posts.
* Forum ↔ Post (One-to-Many, Nullable): A forum can have multiple posts if the post is specific to a forum.

5. Integrity Constraints:

* PostID must be unique.
* Content should not be empty and should fit within character limits.
* ImageURL should be in a valid format and within size limits, if provided.
* Creation Date should be recorded automatically when the post is created.
* ForumID should be null for public posts and valid for forum-specific posts.

6. Data Retention Requirements:
 
* Information about posts (PostID, content, image, creation date, visibility, forum association, user) is retained as long as the post is active.
* If a post is deleted, related images should be removed.

### **- Add Friends:**

1. Types of Data Involved:

* FriendshipID (Integer, Primary Key): Unique identifier for each friendship.
* UserID1 (Integer, Foreign Key): References the UserID of the first user in the friendship.
* UserID2 (Integer, Foreign Key): References the UserID of the second user in the friendship.
* Request Date (Date): The date when the friend request was sent.
* Status (String): The status of the friendship (e.g., "Pending," "Accepted," "Rejected").

2. Frequency of Use:

* Each time a user sends or responds to a friend request.

3. Access Capabilities:

* Users can send friend requests to other users.
* Users can accept or reject friend requests.
* The system tracks the status of each friend request.
* Accepted friend requests create a bi-directional friendship between two users.

4. Data Entities and Their Relationships:

* Friendship ↔ FriendshipID (One-to-One): Each friendship has a unique identifier.
* Friendship ↔ UserID1 (Many-to-One): Each friendship involves one user as the requester.
* Friendship ↔ UserID2 (Many-to-One): Each friendship involves another user as the recipient.
* Friendship ↔ Request Date (One-to-One): Each friendship has a request date.
* Friendship ↔ Status (One-to-One): Each friendship has a status indicating its current state.

5. Integrity Constraints:

* FriendshipID must be unique.
* UserID1 and UserID2 must reference valid users.
* Status should be constrained to valid values (e.g., "Pending," "Accepted," "Rejected").
* A friendship should only be created once both users have accepted the friend request.
* Users should not be able to send multiple friend requests to the same user if a request is already pending.

6. Data Retention Requirements:

* Information about friendships (FriendshipID, users involved, request date, status) is retained as long as the friendship is active or until a friendship is ended (e.g., one user unfriends the other).
* If a friendship is ended, related records should be removed.

### **- Edit Profile:**

1. Types of Data Involved:

* UserID (Integer, Primary Key): Unique identifier for each user.
* Profile Picture (String - URL or Binary): The user’s profile picture.
* Career (String): The user’s academic career or major.
* Semester (Integer): The semester the user is currently enrolled in.
* Description (String): A brief personal description or bio of the user.
* Name (String): The full name of the user.

2. Frequency of Use:

* Each time a user updates their profile information.

3. Access Capabilities:

* Users can update their profile picture, career, semester, description, and name.
* The system saves the updated information and reflects it in the user's profile immediately.

4. Data Entities and Their Relationships:

* Profile ↔ UserID (One-to-One): Each user has a unique profile.
* Profile ↔ Profile Picture (One-to-One): Each user can have one profile picture.
* Profile ↔ Career (One-to-One): Each user can specify their academic career.
* Profile ↔ Semester (One-to-One): Each user specifies their current semester.
* Profile ↔ Description (One-to-One): Each user can have one personal description.
* Profile ↔ Name (One-to-One): Each user has a name associated with their profile.

5. Integrity Constraints:

* UserID must be unique.
* Profile Picture should be in a valid format and within size limits.
* Career should be a valid string within predefined options (if applicable).
* Semester should be a valid number reflecting the user’s current progress.
* Description should have a character limit to fit within the platform’s design.
* Name should be a valid string with a character limit.

6. Data Retention Requirements:

* All profile information (UserID, profile picture, career, semester, description, name) is retained as long as the user’s account is active.

## Design constraints
* University platform compatibility: The application must integrate with the existing university system. No significant changes in this system are allowed, so the new platform must be compatible and respect the existing data structure.

* Compliance with Privacy Regulations: The application must comply with data protection regulations. This includes implementing security measures to protect students' personal information and obtaining consent for data usage.

* Performance and Scalability: The system must handle a large number of simultaneous users, especially during peak periods like the start of the semester or university events. 

* Content Regulations: All user-generated content, including forums and posts, must include a moderation and reporting system to ensure compliance with these guidelines.

* Data Backup and Recovery: The system must include a reliable data backup and recovery plan to prevent data loss in case of hardware failures, software issues, or other emergencies. This includes regular backups and a well-defined process for restoring data.

* User Feedback and Support: The platform should include mechanisms for users to provide feedback and report issues.


# Video
This is the video that explains the EAFINDERS website project

* Link https://www.youtube.com/watch?v=lwAEEipru8o

# Project Managment
Here is the link of the actual developments of the project managment

https://github.com/users/JoseDanielCU/projects/6/views/1
