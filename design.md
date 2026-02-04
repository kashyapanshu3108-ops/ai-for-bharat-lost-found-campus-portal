Design Document: Lost & Found Campus Portal (AI for Bharat)
1. System Overview
~This system is designed to help college students report lost and found items in a simple and organized way.
~The platform uses cloud services so that it can work smoothly even when many users are active at the same time.
2. System Components (Simple View)
~The system consists of the following main parts:
Frontend:
~A simple web interface where users can log in and post lost or found items.
Backend APIs:
~Handles requests like saving item details, searching items, and sending notifications.
Database:
~Stores user details and lost/found item information.
Image Storage:
~Stores images uploaded by users.
Notification Service:
~Sends alerts when a possible match is found.
Authentication System:
~Ensures only registered users can access the platform.
~Optional services may be used later for better matching and language support.
3. How the System Works (Step-by-Step Flow)
~User registers or logs in to the system.
~User creates a Lost Item or Found Item post.
~If an image is uploaded, it is saved securely.
~Item details are stored in the database.
~The system checks if similar items already exist.
~If a possible match is found, the user is notified through email or SMS.
4. Database Design (Basic)
~Users Table
~Stores information about users.
~User ID
~Name
~Email or phone number
~Role (student or admin)
~Account creation date
~Items Table
~Stores lost and found item details.
~Item ID
~Item type (lost or found)
~Item title
~Category
~Short description
~Location
~Date and time
~Image reference
~Posted by (user ID)
~Status (open or closed)
~Created date
~Matches Table (Optional)
~Used to store matched items.
~Match ID
~Lost item ID
~Found item ID
~Match score
~Created date
5. API Functionality (High Level)
~The system provides APIs for:
~User login and registration
~Creating lost item posts
~Creating found item posts
~Searching items using filters
~Viewing item details
~Running item matching logic
~Viewing matched items
~Exact API implementation will be done during development.
6. Matching Logic (Beginner Level)
~The system compares item titles and descriptions to find similar items.
~Items from the same category and nearby locations are given higher priority.
~Image comparison can be added later to improve accuracy.
~The top few matching results are shown to the user.
~Final confirmation is always done by the user.
7. Security and Access Control
~Only logged-in users can create posts.
~Students can create and view posts.
~Admin users can remove incorrect or spam posts.
~User data is protected using secure authentication.
8. Future Improvements
~WhatsApp-based notifications
~Support for multiple campuses
~Dashboard to view statistics and reports
~Better image-based matching
~Support for more Indian languages
