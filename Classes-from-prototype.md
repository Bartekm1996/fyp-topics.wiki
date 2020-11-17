Menus
-

These are the menu we are thinking of so far for the Roles

Student

    MyProfile
    My Requests
    My Progress
    Messages
    FYP Topics
    Supervisors
    Login/Logout

Faculty

    MyProfile
    Students
    Topic Requests
    Messages
    Login/Logout

Admin

    Users
    UserManagement
    Login/Logout

### Roles

    Student
    Faculty
    Admin

These are only sudo classes and not the actual schema, only here to give an idea of what the fields are.
#### Classes

Profile (Links to a User)

    -user_id int FK
	-address varchar(250)
	-name varchar(100)
	-qca float
	-course varchar(100)
	-profile_imgb4 (base64 string)
User

    -Student

    -student_id int (unique)
	-email varchar(250)
	-first_seen timestamp
	-last_seen timestamp
	-is_blocked boolean
	-is_verified boolean
	-role_id int (0:student, 1:faculty,2:admin)

Message

    -user_id int FK (User who sent message)
    -reciever_id int FK (Reciever who the message was sent to)
    -timestamp timestamp
    -title varchar(200)
    -body TEXT
    -request_id FK(all the messages should be linked to a Request)

Request

    -user_id FK (Student)
    -topic_id FK
    -supervisor_id int FK (Faculty)
    -timestamp timestamp (Date student sent request)
    -state int (0:Idle, 1:Reviewing, 2:Successful, 3:Failed)
    -decission_date (Date of the outcome)
    -note TEXT (Thank you but I have given this to someone else | Thank you, I have decided to select you for this topic please come to my office)

Topic

    -Title varchar(250) NOT NULL
    -body TEXT NOT NULL
    -supervisor_id int FK (Faculty aka the supervisor)
    -timestamp timestamp
    -qca float DEFAULT 2.0 required at least
    -max_requests int default 0 (0 unlimited, limit how many students can apply, first come first serve)


FYPEvent

    -title varchar(250) (Example: FYP Signoff)
    -description varchar(250) (Example: You must get FYP sign off to complete this step)
    -start_date timestamp <-- we can use this to show the position of the item on the timeline
    -end_date timestamp
    -event_grade float <-- 20% 30% etc. We define these when system is implemented


FYPEventState (This is a join table to line the user events)

    -user_id int FK
    -fypevent_id int FK
    -state int (0:Idle, 1:InProgress, 2:Complete) <--- if in state 2 then this stage is complete
    -finished_grade float grade(60/100) 14/20 etc <---- set by the supervisor when student has completed a stage
    -started_on
    -completed_on timestamp

Progress

    -user_id int FK
    -fypevent_state_id int FK <--- current state the user is in (refs: UserFYPEvent )
    -last_updated timestamp

Document

    -user_id
    -user_fypevent_id
    -data <----- base64 of document
    -timestamp
