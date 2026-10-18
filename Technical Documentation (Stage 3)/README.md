# Kaboom! — Technical Documentation
 
## Table of Contents
 
1. [User Stories and Mockups](#1-user-stories-and-mockups)
   - [User Stories (MoSCoW)](#user-stories-moscow)
   - [Mockups](#mockups)
2. [System Architecture](#2-system-architecture)
3. [Components, Classes, and Database Design](#3-components-classes-and-database-design)
   - [3.1 Class Diagram](#31-class-diagram)
   - [3.2 Class Descriptions](#32-class-descriptions)
   - [3.3 ER Diagram](#33-er-diagram)
   - [3.4 Database Schema (MySQL 8)](#34-database-schema-mysql-8)
   - [3.5 Front-end Components](#35-front-end-components)
4. [Sequence Diagrams](#4-sequence-diagrams)
   - [4.1 Start a focus session](#41-start-a-focus-session-user-story-4)
   - [4.2 Detect and report focus state](#42-detect-and-report-focus-state-user-story-5)
   - [4.3 End a session and earn coins](#43-end-a-session-and-earn-coins-user-story-8)
5. [API Specifications](#5-api-specifications)
   - [5.1 API Style and Authentication](#51-api-style-and-authentication)
   - [5.2 External APIs and Local Technology Integrations](#52-external-apis-and-local-technology-integrations)
   - [5.3 Robot Pairing and Device Access](#53-robot-pairing-and-device-access)
   - [5.4 Internal API Endpoint Contracts](#54-internal-api-endpoint-contracts)
   - [5.5 Key Request and Response Examples](#55-key-request-and-response-examples)
   - [5.6 Session and Reward Rules](#56-session-and-reward-rules)
   - [5.7 Live Updates](#57-live-updates)
   - [5.8 Error Response Format](#58-error-response-format)
   - [5.9 Database Alignment Required for These Endpoints](#59-database-alignment-required-for-these-endpoints)
6. [SCM and QA Plan](#6-scm-and-qa-plan)
   - [6.1 Source Control Management](#61-source-control-management)
   - [6.2 QA Strategy](#62-qa-strategy)
   - [6.3 Detection Accuracy Evaluation](#63-detection-accuracy-evaluation)
   - [6.4 Critical Test Scenarios](#64-critical-test-scenarios)
   - [6.5 Continuous Integration and Deployment](#65-continuous-integration-and-deployment)
7. [Technical Justifications](#7-technical-justifications)
## 1. User Stories and Mockups
 
### User Stories (MoSCoW)
 
### Must Have
1. As a user, I want to register as a new user, so that I can create an account and use the application.
2. As a user, I want to log in with my email and password, so that I can securely access my account, my robot, and my session history.
3. As a user, I want to link my robot to my account using the code on its screen, so that my sessions are tracked by my robot.
4. As a user, I want to start a focus session and select a target duration, so that I can begin working with a clear, time-bound goal.
5. As a user, I want the robot to detect whether I'm FOCUSED, DISTRACTED, or AWAY, so that my attention is tracked accurately without manual input.
6. As a user, I want the robot's screen to show a facial expression matching my current focus state, so that I get immediate, non-intrusive feedback.
7. As a user, I want to see my live session status in the mobile app, so that I can monitor progress alongside the robot's feedback.
8. As a user, I want to receive coins when I complete a session, so that I feel rewarded for staying focused.
9. As a user, I want the app to confirm when a session ends (completed or cut short), so that I know the outcome clearly.
   
10. As a user, I want to spend earned coins to customize the robot with clothes and accessories, so that I feel a sense of progression and ownership.
11. As a user, I want a short summary after each session (e.g., time focused vs. distracted), so that I understand how well I actually focused.
   
12. As a user, I want to view a history of past sessions, so that I can track my focus trends over time
13. As an admin, I want to log in and see my admin dashboard, so that I can manage the shop.
14. As an admin, I want to add a new product to the shop, so that users have new items to spend their coins on. 
### Should Have
 
1. As a user, I want to pause a session, so that I can take a short break without losing my progress or streak.
2. As a user, I want different expression "themes" for the robot, so that I can personalize how it communicates with me.
### Could Have
1. As a user, I want to set daily or weekly focus goals, so that I can build consistent study habits.
2. As a user, I want to compare my stats with friends, so that I stay motivated through light competition.
3. As a user, I want a gentle audio or light cue when I'm distracted, so that I can self-correct without a jarring interruption.
### Won't Have
1. As a user, I want the robot to physically move or gesture, so that it feels more lifelike — out of scope for a simple 3D-printed prototype.
2. As a user, I want the robot to sync with third-party calendars, so that sessions are scheduled automatically.
3. As a user, I want multiple user profiles on one robot, so that my family/roommates can each track their own sessions.
4. As a user, I want voice control, so that I can start/stop sessions hands-free.
### Mockups
 
Interactive Figma prototype: [Kaboom! (Kaboom) Mockups](https://www.figma.com/design/av0ip8R6icJggihhZaXFMo/Kaboom-?node-id=1-3&p=f&t=6P1tw5wPOf7ddRQe-0)
 
#### Mockup overview
 
| Screen | Preview | Covers |
|---|---|---|
| Sign Up | <img width="150" alt="Sign Up" src="./asset/Sign%20Up.png" /> | Must Have 1 (register) |
| Login | <img width="150" alt="Login" src="./asset/Login.png" /> | Must Have 2 (account access) |
| Connect | <img width="150" alt="Connect" src="./asset/Connect.png" /> | Must Have 2 (pair the robot with the app) |
| Homepage | <img width="150" alt="Homepage" src="./asset/Homepage.png" /> | Must Have 3 (select a target duration and start a session) |
| Focused Status in Session | <img width="150" alt="Focused Status in Session" src="https://github.com/user-attachments/assets/e264f748-ef59-4142-b5b3-35c31276ef8e" /> | Must Have 4, 5, 6 (focus state, expression, live status) |
| Distracted Status in Session | <img width="150"  alt="Distracted Status In Session" src="https://github.com/user-attachments/assets/0956e7fb-4e2e-49f2-a643-91c5e1564c62" /> | Must Have 4, 5, 6 |
| Session Complete | <img width="150" alt="Session Complete" src="./asset/Session Complete.png" /> | Must Have 7, 8, 10 (coins earned, outcome, summary) |
| Shop | <img width="150" alt="Shop" src="./asset/Shop.png" /> | Must Have 9 (spend coins on hats, screens and effects) |
| Admin | <img width="150" alt="Shop" src="./asset/Admin Dashboard.png" /> | Must Have 13 (Admin dashboard) |
| Admin Add product | <img width="150" alt="Shop" src="./asset/Admin · Add Product.png" /> | Must Have 14 (Admin Add product) |
 
 
 
## 2. System Architecture
 
**Tech stack:** MySQL 8 (database)
 
 
```mermaid
flowchart TB
    User(["USER"])
 
    Frontend["<b>FRONTEND</b><br/>Flutter<br/><br/>• Login / Register<br/>• Focus Session<br/>• Timer<br/>• Robot Status<br/>• Rewards / Store"]
 
    subgraph Cloud["Cloud Hosting"]
        Backend["<b>BACKEND</b><br/>Spring Boot<br/><br/>• Authentication<br/>• Session Management<br/>• Robot Management<br/>• Reward Management"]
        DB[("<b>DATABASE</b><br/>MySQL<br/><br/>• Users<br/>• Robots<br/>• Sessions<br/>• Events<br/>• Rewards<br/>• Store")]
    end
 
    subgraph Robot["Robot Device"]
        Pi["<b>RASPBERRY PI 4</b><br/><br/>• OpenCV<br/>• MediaPipe<br/>• Focus Detection<br/>• Robot Control"]
        Camera["Camera"]
        Screen["Screen<br/>(facial expressions)"]
    end
 
    Behavior(["User Behavior"])
 
    User <-->|"uses app"| Frontend
    Frontend <-->|"REST API + WebSocket<br/>requests / live status"| Backend
    Backend <-->|"SQL<br/>read / write"| DB
    Backend <-->|"REST over HTTPS: polls active session, posts focus states"| Pi
    Behavior -->|"observed"| Camera
    Camera -->|"video frames<br/>(stay on device)"| Pi
    Pi -->|"expression"| Screen
```
 
## 3. Components, Classes, and Database Design
 
This section describes the back-end classes, the database design, and the main front-end components of the Kaboom system. Kaboom is a physical robot named Sparky, paired with a mobile app, that helps users stay focused during study or work sessions.
 
### 3.1 Class Diagram
 
```mermaid
classDiagram
    class User {
        +UUID id
        +string name
        +string email
        -string passwordHash
        +int coins
        +string role
        +datetime createdAt
        +register() bool
        +login() bool
        +update() bool
        +delete() bool
        +addReward(amount) void
        +buy(productId) bool
        +equip(productId) bool
    }
 
    class Admin {
        +addProduct(product) bool
    }
 
    class FocusSession {
        +UUID sessionId
        +UUID userId
        +UUID robotId
        +int plannedDurationSeconds
        +datetime startTime
        +datetime endTime
        +int durationSeconds
        +int pausedSeconds
        +int focusedSeconds
        +float focusedPercentage
        +int rewardEarned
        +string status
        +startSession() void
        +endSession() void
        +pauseSession() void
        +continueSession() void
        +calculateReward() int
        +sessionSummary() dict
    }
 
    class StateLog {
        +UUID id
        +UUID sessionId
        +string state
        +datetime startedAt
        +datetime endedAt
    }
 
    class Robot {
        +UUID robotId
        +UUID userId
        +string currentExpression
        +string connectionState
        +updateExpression(state) void
        +connect() bool
    }
 
    class ComputerVision {
        +bool eyesDetection
        +string state
        +detectState() string
    }
 
    class Product {
        +UUID id
        +string name
        +string category
        +int price
        +string description
        +bool isAvailable
        +getProducts(category)$ list
    }
 
    class Purchase {
        +UUID id
        +UUID userId
        +UUID productId
        +int pricePaid
        +datetime purchasedAt
        +bool isEquipped
    }
 
    User <|-- Admin
    User "1" --> "0..1" Robot : owns
    User "1" --> "0..*" FocusSession : starts
    Robot "0..1" --> "0..*" FocusSession : runs
    FocusSession "1" --> "0..*" StateLog : records
    Robot "1" --> "1" ComputerVision : uses
    ComputerVision ..> StateLog : provides state
    User "1" --> "0..*" Purchase : makes
    Purchase "0..*" --> "1" Product : for
    Admin ..> Product : manages
    User ..> Purchase : creates via buy
```
 
---
 
### 3.2 Class Descriptions
 
#### 3.2.1 User
 
**Purpose:** Represents a person who uses the Kaboom mobile app. It stores the account information and the coin balance, and it handles everything related to the account, to buying products from the shop, and to equipping the products that the user owns.
 
**Stored in table:** `users`
 
| Attribute | Type | Description |
|---|---|---|
| `id` | UUID | Unique identifier of the user. |
| `name` | string | The user's display name. |
| `email` | string | The user's email address. It must be unique and is used to log in. |
| `passwordHash` | string | The user's password, stored in hashed form. The plain password is never stored. This attribute is private. |
| `coins` | int | The user's current coin balance. It increases when a session is completed and decreases when the user buys products. It can never be negative. |
| `role` | string | Either `user` or `admin`. |
| `createdAt` | datetime | The date and time when the account was created. |
 
| Method | Returns | Description |
|---|---|---|
| `register()` | bool | Creates a new account after validating the name, email, and password.|
| `login()` | bool | Checks the email and password. If they are correct, the user is authenticated and receives an access token. |
| `update()` | bool | Updates the account information (name, email, or password). |
| `delete()` | bool | Deletes the account together with its robot, sessions, and purchases. |
| `addReward(amount)` | void | Adds the given number of coins to the user's balance. It is called when a focus session ends. |
| `buy(productId)` | bool | Buys one product. It checks that the product is available and not already owned by the user, and that the balance covers the price. Then it deducts the coins and creates a `Purchase`. All of these steps happen in a single transaction, so either everything succeeds or nothing changes. Returns `false` if the balance is not enough or the product cannot be bought. |
| `equip(productId)` | bool | Equips a product that the user owns, so that it appears on the robot. Only one product per category can be equipped at a time, so any other equipped product of the same category is unequipped. Returns `false` if the user does not own the product. |
 
**Relationships:** A user owns at most one robot, starts many focus sessions, and makes many purchases. `Admin` inherits from `User`.
 
---
 
#### 3.2.2 Admin
 
**Purpose:** Represents the administrator of the shop. The system has exactly one admin. The admin is a normal user with `role = 'admin'`, so `Admin` inherits all attributes and methods of `User`.
 
**Stored in table:** `users` (there is no separate table).
 
| Method | Returns | Description |
|---|---|---|
| `addProduct(product)` | bool | Adds a new product to the shop, with its name, category, price, and description. Only the admin can call this method. |
 
**Relationships:** Inherits from `User`. Manages `Product`.
 
---
 
#### 3.2.3 FocusSession
 
**Purpose:** Represents one focus session, from the moment the user starts it until it ends. It tracks the time, the paused time, the focused time, and the reward earned.
 
**Stored in table:** `focus_sessions`
 
| Attribute | Type | Description |
|---|---|---|
| `sessionId` | UUID | Unique identifier of the session. |
| `userId` | UUID | The user who owns the session. |
| `robotId` | UUID | The robot used in the session. It can be empty if no robot was connected. |
| `plannedDurationSeconds` | int | The duration chosen by the user before starting, in seconds. |
| `startTime` | datetime | When the session started. |
| `endTime` | datetime | When the session ended. It is empty until the session ends. |
| `durationSeconds` | int | The actual length of the session, in seconds. |
| `pausedSeconds` | int | The total time the session was paused, in seconds. |
| `focusedSeconds` | int | The total time in which the user was focused, in seconds. It is shown as "Time Focused" on the session summary screen. |
| `focusedPercentage` | float | The percentage of the active time in which the user was focused. It is empty until the session ends. |
| `rewardEarned` | int | The number of coins earned from this session. |
| `status` | string | One of `active`, `paused`, or `completed`. |
 
| Method | Returns | Description |
|---|---|---|
| `startSession()` | void | Creates the session with the status `active` and records the start time. |
| `pauseSession()` | void | Pauses an active session. The paused time is not counted as focus time.  |
| `continueSession()` | void | Resumes a paused session and adds the pause length to `pausedSeconds`. |
| `endSession()` | void | Ends the session. It sets the end time and the duration, calculates the focused time, and the reward, and sets the status to `completed`. |
| `calculateReward()` | int | Calculates the number of coins earned, based on the reward rule defined by the team. |
| `sessionSummary()` | dict | Returns the summary shown to the user: the focused time, and the coins earned. |
 
**Relationships:** Belongs to one user. May use one robot. Has many `StateLog` records.
 
---
 
#### 3.2.4 StateLog
 
**Purpose:** Records each period in which the user stayed in one state during a session. The user's state can change many times in one session, for example from focused to distracted and back to focused. These records are used to calculate the focused time and the focus percentage.
 
**Stored in table:** `state_logs`
 
| Attribute | Type | Description |
|---|---|---|
| `id` | UUID | Unique identifier of the record. |
| `sessionId` | int | The session that this record belongs to. |
| `state` | string | One of `focused`, `distracted`, or `away`. |
| `startedAt` | datetime | When the user entered this state. |
| `endedAt` | datetime | When the user left this state. It is empty while this is the current state. |
 
**Meaning of the states:**
 
| State | Meaning |
|---|---|
| `focused` | The user is looking at the work and paying attention. |
| `distracted` | The user is present but not paying attention. |
| `away` | The user is not in front of the camera. |
 
**Relationships:** Belongs to one `FocusSession`. 
 
---
 
#### 3.2.5 Robot
 
**Purpose:** Represents the physical robot that belongs to a user. It shows a face expression on its screen that reflects the user's current state, and it keeps track of whether it is connected to the app. Each user has at most one robot.
 
**Stored in table:** `robots`
 
| Attribute | Type | Description |
|---|---|---|
| `robotId` | UUID | Unique identifier of the robot. |
| `userId` | UUID | The user who owns the robot. Each user can have only one. |
| `currentExpression` | string | The face currently shown on the robot's screen. |
| `connectionState` | string | Either `connected` or `disconnected`. |
 
| Method | Returns | Description |
|---|---|---|
| `updateExpression(state)` | void | Changes the robot's face according to the user's state.|
| `connect()` | bool | Pairs the robot with the user's account using the 6-digit code shown on the robot's screen, and sets `connectionState` to `connected`. Returns `false` if the code is wrong or expired. |
 
**Relationships:** Belongs to one user. Runs many focus sessions. Uses one `ComputerVision` module.
 
---
 
#### 3.2.6 ComputerVision
 
**Purpose:** The module that analyzes the camera image and decides the user's current state. It works with live images only. It does not store any video or photo, and only the resulting state is saved in `state_logs`.
 
**Stored in table:** None. This is a logic class only.
 
| Attribute | Type | Description |
|---|---|---|
| `eyesDetection` | bool | Whether the user's eyes are detected in the current camera image. |
| `state` | string | The state detected most recently: `focused`, `distracted`, or `away`. |
 
| Method | Returns | Description |
|---|---|---|
| `detectState()` | string | Analyzes the current camera image and returns `focused`, `distracted`, or `away`. The exact detection rules are defined by the Computer Vision team. For example, no face in the image means `away`. |
 
**Relationships:** Used by one `Robot`. Provides the state that is recorded in `StateLog`.
 
---
 
#### 3.2.7 Product
 
**Purpose:** Represents an item that users can buy in the shop with their coins.
 
**Stored in table:** `products`
 
| Attribute | Type | Description |
|---|---|---|
| `id` | UUID | Unique identifier of the product. |
| `name` | string | The product name. |
| `category` | string | One of `hat`, `screen`, or `effect`. It matches the shop tabs Hats, Screens, and Kaboom FX. |
| `price` | int | The price in coins. It must be greater than zero. |
| `description` | string | An optional description of the product. |
| `isAvailable` | bool | Whether the product can currently be bought.|
 
| Method | Returns | Description |
|---|---|---|
| `getProducts(category)` | list | A static method that returns all available products to show in the shop. If a category is given, it returns only the products of that category. |
 
**Relationships:** Added and managed by `Admin`. Appears in many `Purchase` records.
 
---
 
#### 3.2.8 Purchase
 
**Purpose:** Represents one purchase made by a user. Each purchase is for exactly one product. It stores the price paid, so the purchase history stays correct even if the product price changes later. It also records whether the user has equipped the product on the robot, which is shown as "Equipped" in the shop.
 
**Stored in table:** `purchases`
 
| Attribute | Type | Description |
|---|---|---|
| `id` | UUID | Unique identifier of the purchase. |
| `userId` | UUID | The user who made the purchase. |
| `productId` | UUID | The product that was bought. |
| `pricePaid` | int | The price of the product at the time of the purchase. |
| `purchasedAt` | datetime | When the purchase was made. |
| `isEquipped` | bool | Whether the user has currently equipped this product on the robot. The default is `false`. |
 
**Relationships:** Belongs to one user. Is for one `Product`.
 
---
 
### 3.3 ER Diagram
 
```mermaid
erDiagram
    USERS ||--o| ROBOTS : owns
    USERS ||--o{ FOCUS_SESSIONS : starts
    ROBOTS ||--o{ FOCUS_SESSIONS : runs
    FOCUS_SESSIONS ||--o{ STATE_LOGS : has
    USERS ||--o{ PURCHASES : makes
    PRODUCTS ||--o{ PURCHASES : "bought in"
 
    USERS {
        int id PK
        varchar name
        varchar email UK
        varchar password_hash
        int coins
        enum role "user or admin"
        tinyint admin_flag UK "generated, NULL for non-admin"
        datetime created_at
    }
 
    ROBOTS {
        int id PK
        int user_id FK, UK
        enum current_expression "smile, eyes_closed, wink, distressed, round_eyes"
        enum connection_state "connected, disconnected"
    }
 
    FOCUS_SESSIONS {
        int id PK
        int user_id FK
        int robot_id FK "nullable"
        int planned_duration_seconds
        datetime start_time
        datetime end_time "nullable"
        int duration_seconds
        int paused_seconds
        int focused_seconds
        decimal focused_percentage "nullable"
        int reward_earned
        enum status "active, paused, completed"
    }
 
    STATE_LOGS {
        bigint id PK
        int session_id FK
        enum state "focused, distracted, away"
        datetime started_at
        datetime ended_at "nullable"
    }
 
    PRODUCTS {
        int id PK
        varchar name
        enum category "hat, screen, effect"
        int price
        text description "nullable"
        boolean is_available
    }
 
    PURCHASES {
        int id PK
        int user_id FK
        int product_id FK
        int price_paid
        datetime purchased_at
        boolean is_equipped
    }
```
 
**Key**
 
| Abbreviation | Meaning |
|---|---|
| PK | Primary Key: uniquely identifies each row. |
| FK | Foreign Key: refers to a row in another table. |
| UK | Unique Key: the value cannot be repeated in another row. |
 
**Relationships**
 
| Relationship | Meaning |
|---|---|
| User 1 : 0..1 Robot | Each user has at most one robot. |
| User 1 : N FocusSession | A user can start many sessions. |
| Robot 0..1 : N FocusSession | A session can use one robot, or none. |
| FocusSession 1 : N StateLog | A session records many state changes. |
| User 1 : N Purchase | A user can make many purchases. |
| Purchase N : 1 Product | Each purchase is for one product, and a product can appear in many purchases. |
 
---
 
### 3.4 Database Schema (MySQL 8)
 
Create the tables in the order shown, because later tables depend on earlier ones through foreign keys. 
 
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    coins INT NOT NULL DEFAULT 0 CHECK (coins >= 0),
    role ENUM('user','admin') NOT NULL DEFAULT 'user',
    admin_flag TINYINT GENERATED ALWAYS AS (IF(role = 'admin', 1, NULL)) VIRTUAL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uq_single_admin (admin_flag)
);
 
CREATE TABLE robots (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL UNIQUE,
    current_expression ENUM('smile','eyes_closed','wink','distressed','round_eyes') NOT NULL DEFAULT 'smile',
    connection_state ENUM('connected','disconnected') NOT NULL DEFAULT 'disconnected',
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
 
CREATE TABLE focus_sessions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    robot_id INT NULL,
    planned_duration_seconds INT NOT NULL DEFAULT 1800,
    start_time DATETIME NOT NULL,
    end_time DATETIME NULL,
    duration_seconds INT NOT NULL DEFAULT 0,
    paused_seconds INT NOT NULL DEFAULT 0,
    focused_seconds INT NOT NULL DEFAULT 0,
    focused_percentage DECIMAL(5,2) NULL,
    reward_earned INT NOT NULL DEFAULT 0,
    status ENUM('active','paused','completed') NOT NULL DEFAULT 'active',
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (robot_id) REFERENCES robots(id) ON DELETE SET NULL
);
 
CREATE TABLE state_logs (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    session_id INT NOT NULL,
    state ENUM('focused','distracted','away') NOT NULL,
    started_at DATETIME NOT NULL,
    ended_at DATETIME NULL,
    FOREIGN KEY (session_id) REFERENCES focus_sessions(id) ON DELETE CASCADE
);
 
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    category ENUM('hat','screen','effect') NOT NULL,
    price INT NOT NULL CHECK (price > 0),
    description TEXT NULL,
    is_available BOOLEAN NOT NULL DEFAULT TRUE
);
 
CREATE TABLE purchases (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    price_paid INT NOT NULL,
    purchased_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    is_equipped BOOLEAN NOT NULL DEFAULT FALSE,
    UNIQUE KEY uq_user_product (user_id, product_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
);
```
 
---
 
### 3.5 Front-end Components
 
The mobile app is built with Flutter. It uses the font **Readex Pro** for text and **JetBrains Mono** for timers and numbers. The main screens and their interactions are:
 
- **Sign Up Screen:** Lets a new user create an account with a name, email, and password, and then moves the user to the Login screen.
- **Login Screen:** Lets the user sign in with an email and password and moves the user to the Homepage. 
- **Homepage:** Shows the robot face, the "Ready to Focus?" timer, and the Start Session button. It also opens the side menu.
- **Focus Session Screen:** Shows the countdown timer, the user's current state (focused, distracted, or away) through a status chip and the robot face, and an End Session button. It updates the state every few seconds. 
- **Session Complete Screen:** Shows a celebration animation, the time focused, and the coins earned, with buttons that lead to the Shop or back to the Homepage.
- **Shop Screen:** Shows the coin balance, the category filters (All, Hats, Screens, and Kaboom FX), and the product cards, and lets the user buy a product. Products that the user has equipped show the label "Equipped".
- **Robot Connection Screen:** Asks the user to enter the 6-digit code shown on the robot's screen, then pairs the robot with the user's account.
- **Progress / History Screen:** Lists the user's past sessions with their focused time and coins.
- **Add Product Screen (admin only):** Lets the admin add a product to the shop.
**Reusable components:**
 
- **RobotFace:** Shows one of the five robot faces.
- **StatusChip:** Shows the current state with an icon (Focused, Distracted, or Away).
- **CircularTimer:** Shows a progress ring with the time in the center.
- **PrimaryButton and SecondaryButton:** The filled and the outlined buttons.
- **AppTextField:** An input field with a label, an icon, and a placeholder.
- **FilterChip:** A selectable chip used for the shop categories.
- **ProductCard:** Shows a product preview, its name, and its price or the label "Equipped".
- **CoinBadge:** Shows the coin balance.
- **SummaryCard:** Shows the time focused and the coins earned.
- **ConfettiOverlay:** The celebration animation.
- **HamburgerButton and BackButton:** Open the side menu and return to the previous screen.
## 4. Sequence Diagrams
 
### 4.1 Start a focus session (User Story 4)
 
```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant Backend as Spring Boot Backend
    participant DB as MySQL Database
    participant Robot as Robot

    User->>App: Select target duration
    App->>Backend: POST /sessions (robotId, plannedDurationSeconds)
    Backend->>DB: Create focus session (status = active)
    DB-->>Backend: Session created
    Backend-->>App: 201 Created (sessionId, startTime, status)
    App-->>User: Display active session

    loop Every 5 seconds
        Robot->>Backend: GET /robots/me/active-session (device JWT)
        alt No active session
            Backend-->>Robot: 204 No Content
        else Session is active
            Backend->>DB: Find active session for this robot
            DB-->>Backend: Session data
            Backend-->>Robot: 200 OK (sessionId, plannedDurationSeconds, startTime)
        end
    end

    Robot->>Robot: Start local monitoring (camera + focus detection)
```
 
### 4.2 Detect and report focus state (User Story 5)
 
```mermaid
sequenceDiagram
    participant Camera
    participant Robot as  Robot
    participant CV as OpenCV / MediaPipe
    participant Backend as Spring Boot Backend
    participant DB as MySQL Database
    participant App as Mobile App
    participant Screen as Robot Display
 
    Camera->>Robot: Capture video frames
    Robot->>CV: Process video frame
    CV->>CV: Detect focus state
 
    alt User is focused
        CV-->>Robot: FOCUSED
        Robot->>Screen: Display focused expression
    else User is distracted
        CV-->>Robot: DISTRACTED
        Robot->>Screen: Display distracted expression
    else User is away
        CV-->>Robot: AWAY
        Robot->>Screen: Display away expression
    end
 
    Robot->>Backend: Send focus state
    Backend->>DB: Save focus event
    Backend-->>App: Send live focus status
    App-->>User: Display current focus state
```
 
### 4.3 End a session and earn coins (User Story 8)
 
```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant Backend as Spring Boot Backend
    participant DB as MySQL Database

    User->>App: End or complete focus session
    App->>Backend: PATCH /sessions/{id}/end
    Backend->>DB: Read state_logs for this session
    DB-->>Backend: State intervals (focused, distracted, away)
    Backend->>Backend: Calculate focusedSeconds, focusedPercentage, and reward

    Note over Backend,DB: One transaction
    Backend->>DB: Update focus_sessions (status = completed, end_time, focused_seconds, focused_percentage, reward_earned)
    Backend->>DB: Update users.coins (coins + reward)
    DB-->>Backend: Changes saved

    Backend-->>App: 200 OK (status, durationSeconds, focusedPercentage, rewardEarned, totalCoins)
    App-->>User: Display session summary and earned coins
```
 
---
 
## 5. API Specifications
 
### 5.1 API Style and Authentication
 
Kaboom! uses a REST API built with Spring Boot. REST endpoints use JSON request and response bodies over HTTPS. The Flutter mobile app and Raspberry Pi communicate with the Spring Boot backend. The Raspberry Pi does not communicate directly with the Flutter app.
 
REST base path:
 
```text
/api/v1
```
 
User endpoints require a user JWT access token:
 
```text
Authorization: Bearer <user_access_token>
```
 
The Raspberry Pi is a device, not a user. It receives a device JWT during pairing. A device JWT contains a `robotId` claim and can only submit data for that robot.
 
### 5.2 External APIs and Local Technology Integrations
 
The MVP uses no third party cloud API.
 
The following local technologies are used on the Raspberry Pi:
 
| Technology | Purpose | Reason for selection |
| --- | --- | --- |
| OpenCV | Capture and process camera frames | Reliable computer vision support for Raspberry Pi. |
| MediaPipe | Detect face and eye landmarks | Efficient prebuilt models for focus related behavior detection. |
| STOMP over WebSocket | Send live backend updates to Flutter | Supported by Spring Boot and suitable for authenticated live updates. |
 
Camera frames are processed on the Raspberry Pi and are not stored in the backend. The Pi sends only the detected state and its metadata.
 
The Pi sends one event when the state changes and sends a heartbeat every 30 seconds during an active session. It does not send one request for every camera frame.
 
### 5.3 Robot Pairing and Device Access
 
The robot shows a pairing code on its screen and the user types it into the app. The robot has a display but no keyboard, so the code always goes from the robot to the app.
 
1. When the robot starts and has no device tokens, it requests a pairing code from the backend with its serial number.
2. The backend returns a 6-digit `pairingCode` and a one-time `pairingSecret`. The robot shows the code on its screen and keeps the secret in memory.
3. The user opens the Connect screen in the app and enters the code.
4. The app sends the code with the user JWT. The backend links the robot to that user.
5. The robot checks the pairing status every 3 seconds with its `pairingSecret`. Once the user has claimed the code, the backend returns the robot identifier, device access token, and device refresh token, one time only.
6. The robot stores its tokens securely and uses the device access token for robot endpoints.
Request a pairing code (robot):
 
```text
POST /api/v1/robots/pairing-codes
```
 
Claim a pairing code (app):
 
```text
POST /api/v1/robots/pair
```
 
Collect device tokens (robot):
 
```text
POST /api/v1/robots/pairing-status
```
 
A pairing code expires after ten minutes and can be claimed once. The robot then requests a new code. The `pairingSecret` is sent in the request body, never in the URL, and only its hash is stored. If a device token does not match the robot identifier in the URL, the backend returns `403 Forbidden`.
 
### 5.4 Internal API Endpoint Contracts
 
#### Authentication and User Endpoints
 
| Method and path | Access | Input JSON | Output JSON |
| --- | --- | --- | --- |
| `POST /auth/register` | Public | `name`, `email`, `password` | `message`, `user` |
| `POST /auth/login` | Public | `email`, `password` | `accessToken`, `refreshToken`, `expiresInSeconds`, `user` |
| `POST /auth/refresh` | Refresh token | `refreshToken` | `accessToken`, `expiresInSeconds` |
| `POST /auth/logout` | User or device token | `refreshToken` | `message` |
| `GET /users/me` | User JWT | None | `id`, `name`, `email`, `coins`, `role` |
| `PUT /users/me` | User JWT | Optional `name`, `email`, `password` | Updated `user` |
| `DELETE /users/me` | User JWT | None | `message` |
 
#### Robot Endpoints
 
| Method and path | Access | Input JSON or query | Output JSON |
| --- | --- | --- | --- |
| `POST /robots/pairing-codes` | Robot, no token | `serialNumber` | `pairingCode`, `pairingSecret`, `expiresAt` |
| `POST /robots/pair` | User JWT | `pairingCode` | `robotId`, `serialNumber`, `connectionState`; `404 Not Found` for an unknown or expired code; `409 Conflict` if the user already has a different robot |
| `POST /robots/pairing-status` | Valid `pairingSecret` | `pairingSecret` | `{"status": "pending"}` until claimed, then `robotId`, `deviceAccessToken`, `deviceRefreshToken`, `expiresInSeconds` (returned once); `410 Gone` if expired |
| `GET /robots/me` | User JWT | None | `id`, `currentExpression`, `connectionState` |
| `GET /robots/me/active-session` | Device JWT | None | `sessionId`, `plannedDurationSeconds`, `startTime`, `status`; or `204 No Content` |
| `POST /robots/{robotId}/focus-states` | Device JWT with matching robot claim | `sessionId`, `state`, `timestamp`, `sequenceNumber`, `eventType` | `message`, `robotExpression`, `acceptedSequenceNumber` |
| `POST /robots/{robotId}/disconnect` | User JWT and owner check | None | `message` |
 
The Pi checks `GET /robots/me/active-session` every five seconds. A returned active session starts local monitoring. A `204 No Content` response means no session is active.
 
The `focus-states` endpoint accepts `STATE_CHANGE` or `HEARTBEAT` values for `eventType`. `state` must be `FOCUSED`, `DISTRACTED`, or `AWAY`.
 
#### Focus Session Endpoints
 
| Method and path | Access | Input JSON or query | Output JSON |
| --- | --- | --- | --- |
| `POST /sessions` | User JWT | `robotId`, `plannedDurationSeconds` | `id`, `robotId`, `plannedDurationSeconds`, `startTime`, `status` |
| `PATCH /sessions/{id}/pause` | User JWT and owner check | None | Updated session `status` |
| `PATCH /sessions/{id}/resume` | User JWT and owner check | None | Updated session `status` |
| `PATCH /sessions/{id}/end` | User JWT and owner check | None | `status`, `durationSeconds`, `focusedPercentage`, `rewardEarned`, `totalCoins` |
| `GET /sessions?page=0&size=20&sort=startTime,desc` | User JWT | Pagination query parameters | `content`, `page`, `size`, `totalElements`, `totalPages` |
| `GET /sessions/{id}` | User JWT and owner check | None | Session summary and state statistics |
 
#### Store and Purchase Endpoints
 
| Method and path | Access | Input JSON or query | Output JSON |
| --- | --- | --- | --- |
| `GET /products` | User JWT | None | Available product list |
| `POST /products` | Admin JWT only | `name`, `price`, optional `description` | Created product |
| `POST /purchases` | User JWT | `productId` | `purchase`, `remainingCoins` |
| `GET /purchases?page=0&size=20` | User JWT | Pagination query parameters | Paginated purchase history |
| `GET /users/me/items` | User JWT | None | Previously purchased products |
 
`POST /products` checks the existing `role` field. Only a user with `role = admin` can create a product. All other users receive `403 Forbidden`.
 
### 5.5 Key Request and Response Examples
 
#### Log in
 
```text
POST /api/v1/auth/login
```
 
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123"
}
```
 
```json
{
  "accessToken": "user_access_token",
  "refreshToken": "user_refresh_token",
  "tokenType": "Bearer",
  "expiresInSeconds": 900,
  "user": {
    "id": 1,
    "name": "Example User",
    "coins": 120,
    "role": "user"
  }
}
```
 
#### Pair a robot
 
The robot requests a code:
 
```text
POST /api/v1/robots/pairing-codes
```
 
```json
{
  "serialNumber": "KABOOM-PI-001"
}
```
 
```json
{
  "pairingCode": "483921",
  "pairingSecret": "one_time_pairing_secret",
  "expiresAt": "2026-10-07T14:10:00Z"
}
```
 
The user enters the code shown on the robot's screen in the app:
 
```text
POST /api/v1/robots/pair
```
 
```json
{
  "pairingCode": "483921"
}
```
 
```json
{
  "robotId": 1,
  "serialNumber": "KABOOM-PI-001",
  "connectionState": "connected"
}
```
 
The robot collects its device tokens:
 
```text
POST /api/v1/robots/pairing-status
```
 
```json
{
  "pairingSecret": "one_time_pairing_secret"
}
```
 
```json
{
  "robotId": 1,
  "deviceAccessToken": "device_access_token",
  "deviceRefreshToken": "device_refresh_token",
  "expiresInSeconds": 900
}
```
 
#### Start a focus session
 
```text
POST /api/v1/sessions
```
 
```json
{
  "robotId": 1,
  "plannedDurationSeconds": 1800
}
```
 
```json
{
  "id": 25,
  "robotId": 1,
  "plannedDurationSeconds": 1800,
  "startTime": "2026-10-07T14:00:00Z",
  "status": "active"
}
```
 
#### Send a focus state from the Raspberry Pi
 
```text
POST /api/v1/robots/1/focus-states
```
 
```json
{
  "sessionId": 25,
  "state": "FOCUSED",
  "timestamp": "2026-10-07T14:05:30Z",
  "sequenceNumber": 42,
  "eventType": "STATE_CHANGE"
}
```
 
```json
{
  "message": "Focus state recorded successfully",
  "robotExpression": "happy",
  "acceptedSequenceNumber": 42
}
```
 
#### End a focus session
 
```text
PATCH /api/v1/sessions/25/end
```
 
```json
{
  "id": 25,
  "status": "completed",
  "durationSeconds": 1800,
  "focusedPercentage": 88.5,
  "rewardEarned": 26,
  "totalCoins": 146
}
```
 
### 5.6 Session and Reward Rules
 
1. A user may have only one active or paused focus session. Starting another session returns `409 Conflict`.
2. Only an active session can be paused. Pausing an already paused or completed session returns `409 Conflict`.
3. Only a paused session can be resumed. Resuming an active or completed session returns `409 Conflict`.
4. Only an active or paused session can be ended. Ending an already completed session returns `409 Conflict`.
5. A user can access only their own sessions. An attempt to access another user session returns `404 Not Found`.
The Spring Boot backend calculates rewards. The Flutter app and Raspberry Pi never calculate or submit a reward amount.
 
```text
rewardEarned = min(30, floor(focusedDurationSeconds / 60))
```
 
The backend derives `focusedDurationSeconds` from timestamped state intervals. Paused time does not count. Sessions shorter than 60 seconds earn zero coins. The maximum reward per session is 30 coins.
 
For a 30 minute session with 88.5 percent focus, the user has approximately 1,593 focused seconds and earns 26 coins.
 
### 5.7 Live Updates
 
Spring Boot is the STOMP over WebSocket server. The Pi posts states to the REST API. The backend publishes live session updates to Flutter.
 
The Flutter app connects to:
 
```text
/ws
```
 
The app supplies its user JWT in the STOMP `CONNECT` header. Spring Security validates the token. The app subscribes to its own session updates only:
 
```text
/user/queue/sessions/{sessionId}
```
 
The backend verifies that the authenticated user owns the session before allowing the subscription or publishing updates.
 
### 5.8 Error Response Format
 
```json
{
  "timestamp": "2026-10-07T14:10:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/v1/sessions",
  "fieldErrors": [
    {
      "field": "plannedDurationSeconds",
      "message": "must be greater than zero"
    }
  ]
}
```
 
Common status codes are `200` for success, `201` for creation, `204` for no active session, `400` for invalid input, `401` for missing or invalid authentication, `403` for insufficient permission, `404` for unavailable resources, `409` for conflicts, and `500` for unexpected server errors.
 
### 5.9 Database Alignment Required for These Endpoints
 
The existing Stage 3 schema already includes `users`, `robots`, `focus_sessions`, `state_logs`, `products`, and `purchases`. To fully support the API contracts above, the database design owner must add the following before implementation:
 
1. A unique `serial_number` field in `robots` for device pairing.
2. A `pairing_codes` table containing the code, the robot's serial number, a hash of the `pairingSecret`, the user who claimed it (empty until claimed), expiration time, and status (`pending`, `claimed`, or `used`).
3. A `refresh_tokens` table containing a hashed token, token type, owner identifier, expiry time, and revocation status.
4. `sequence_number` and `event_type` fields in `state_logs`.
5. A uniqueness rule for `session_id` and `sequence_number` in `state_logs` to prevent duplicate buffered events.
These additions support the same existing project scope and do not change the core entity relationships.
 
## 6. SCM and QA Plan
 
### 6.1 Source Control Management
 
The team uses Git and GitHub.
 
| Branch | Purpose |
| --- | --- |
| `main` | Stable release ready code only. |
| `develop` | Shared integration branch. |
| `feature/<feature-name>` | New feature development. |
| `fix/<issue-name>` | Bug fixes. |
| `docs/<topic>` | Documentation changes. |
 
Examples:
 
```text
feature/user-authentication
feature/focus-session-api
feature/robot-state-detection
feature/flutter-session-screen
fix/coin-calculation
docs/api-specifications
```
 
Each contributor creates a branch from `develop`, makes focused commits, and opens a pull request to `develop`. At least one teammate must approve the pull request before merge.
 
At a release milestone, the team creates a release pull request from `develop` to `main`. It requires passing CI checks, one approval, and a successful final demo smoke test.
 
`main` and `develop` are protected branches. Direct pushes are disabled. Pull requests require passing checks and one approval.
 
### 6.2 QA Strategy
 
| Test area | Tool or method | Coverage |
| --- | --- | --- |
| Backend unit tests | JUnit 5 and Mockito | Reward calculation, pairing expiry, session rules, and authorization. |
| Backend integration tests | Spring Boot Test with MySQL compatible test database | Authentication, endpoint contracts, and database persistence. |
| API tests | Swagger | Inputs, outputs, validation, authentication, and error responses. |
| Flutter tests | Flutter test framework | Timer logic, state management, and user interface widgets. |
| Pi unit tests | Pytest | State filtering, heartbeat timing, buffering, and sequence numbering. |
| Pi linting | Ruff or Flake8 | Python style and common errors. |
| Hardware tests | Raspberry Pi, camera, and display | Detection state, connection, and robot expressions. |
| End to end tests | Manual scenario checklist | Login, focus session, reward, and purchase flow. |
 
### 6.3 Detection Accuracy Evaluation
 
Stage 2 requires at least 80 percent correct focus detection across five users. The team will evaluate that goal using the following test matrix. Each condition is tested at least three times per user and recorded as correct or incorrect.
 
| Condition | Test cases | Expected outcome |
| --- | --- | --- |
| Lighting | Bright indoor, dim, side light | Stable state or reduced confidence. |
| Glasses | With and without glasses | Face and eye detection works where possible. |
| Head angle | Forward, left, right, downward | Short natural movements are not classified as away. |
| Distance | Near, normal desk distance, far | System identifies when the user is outside reliable camera range. |
| Focus state | Focused, distracted, away | Displayed state matches observed behavior. |
 
The MVP does not claim medical grade attention or sleep detection.
 
### 6.4 Critical Test Scenarios
 
1. Valid registration creates an account.
2. Existing email registration returns `409 Conflict`.
3. Valid login returns access and refresh tokens.
4. Expired or invalid token returns `401 Unauthorized`.
5. Starting a second active session returns `409 Conflict`.
6. Pausing an already paused session returns `409 Conflict`.
7. Ending an already completed session returns `409 Conflict`.
8. Accessing another user session returns `404 Not Found`.
9. Invalid fields return `400 Bad Request` with `fieldErrors`.
10. A device may submit focus states only for its own robot.
11. Duplicate buffered events create only one state log.
12. Focused, distracted, and away states update the robot expression correctly.
13. The server calculates focus percentage and coins correctly.
14. Concurrent purchases cannot spend more coins than the user owns.
15. A nonadmin cannot create products and receives `403 Forbidden`.
16. The Pi buffers and resubmits events after a network dropout.
### 6.5 Continuous Integration and Deployment
 
GitHub Actions runs on every pull request to `develop` and `main`.
 
1. Build the Spring Boot backend.
2. Run backend unit and integration tests.
3. Run Flutter tests.
4. Run Python linting and Pytest for Raspberry Pi logic.
5. Run formatting and static analysis checks.
6. Report whether the pull request can merge.
Local development runs on each team member machine. Staging runs Spring Boot and MySQL in Docker services for integration and Raspberry Pi hardware testing. The production demo uses the stable final release.
 
Database credentials, JWT signing keys, and deployment credentials are stored in GitHub Environment secrets and deployment environment variables. They are never committed to the repository or mobile application source code.
 
## 7. Technical Justifications
 
| Choice | Why we chose it | Alternatives considered |
| --- | --- | --- |
| **Flutter** (mobile app) | One codebase for Android and iOS, fast UI iteration with hot reload, and good STOMP and HTTP client packages. | Native Kotlin or Swift would double the front-end work for a 4 person team. |
| **Spring Boot** (backend) | Structured REST APIs, STOMP WebSocket support, Spring Security for our own JWT auth, Bean Validation, and strong testing with JUnit and Spring Boot Test. | Django and Node/Express are lighter, but the team wanted strong typing and Spring Security for device and user tokens. |
| **MySQL 8** (database) | Our data is structured and relational (users, robots, sessions, state logs, products, purchases). Transactions protect coin balances, and CHECK and UNIQUE constraints enforce rules in the database. | MongoDB fits less well because purchases and coins need multi row transactions. |
| **Raspberry Pi 4** (robot) | Enough CPU to run MediaPipe face landmarks in real time, a camera interface, and a display output, at low cost. | Arduino or ESP32 cannot run the vision models; a laptop would not fit inside the robot. |
| **OpenCV + MediaPipe** (vision) | Prebuilt face and eye landmark models that run on device, so camera frames never leave the robot. | Cloud vision APIs would send user video off the device, which conflicts with our privacy scope. |
| **Own JWT auth with device tokens and pairing codes** | Meets the Holberton rule that authentication is built by the team. The Pi is a device, not a user, so device tokens limit each robot to its own data. | Auth0 or Firebase Auth are not allowed as the main authentication. |
| **REST for the Pi, STOMP for the app** | The Pi only needs to poll and post small events, which REST handles simply and survives network drops with buffering. The app needs push updates, which STOMP over WebSocket gives without polling. | A WebSocket from the Pi would need reconnect handling on unstable Wi-Fi. |
| **Feature branches and protected `main` and `develop`** | Every change is reviewed and passes CI before it reaches the stable demo build. | Pushing directly to `main` risks breaking the demo. |
| **Automated plus manual hardware tests** | Kaboom! spans a mobile app, a backend, a database, a Raspberry Pi, a camera, and a physical robot, so unit tests alone cannot prove the full flow works. | |
 
 
