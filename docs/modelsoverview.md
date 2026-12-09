SchoolHeadOffice Backend — Complete Repository Architecture Analysis
I will approach this as a software architecture and reverse-engineering exercise, rather than simply producing a list of Ruby files.

The objective is to build documentation that allows you to:
1. Understand how the entire backend works.
2. Understand every model, its responsibilities and relationships.
3. Understand how controllers interact with models and services.
4. Trace API routes from the frontend to the controller, model and response.
5. Understand how the application is divided into functional areas such as Users, Parents, Teachers, Schools, Learners, Academics, Communications and Finance.
6. Give another AI coding agent enough documentation to understand the application before making changes.
1. Repository and branch inspected
kayjeee/sho_backend_v2

(Accessible)

Analysis target

fix/communications-auth-vulnerability-fix-14878092141397550967
Property	Value
Framework	Ruby on Rails
ORM	Mongoid
Database	MongoDB
Branch commit	381bde1d
Default branch	master
Visibility	Public


Branch commit dated 21 November 2026.

Open the inspected branch on GitHub

One important architectural detail: this is a Mongoid application, not a conventional ActiveRecord application. We therefore need to distinguish between actual MongoDB document relationships, embedded documents, manually maintained ID references and associations declared through Mongoid.

That distinction is especially important when creating an accurate database relationship diagram.
2. Initial architectural discovery
The repository contains several distinct architectural layers:

API ROUTES

config/routes.rb — HTTP entry points

CONTROLLERS

Authentication, authorization, request handling and responses

SERVICES

Reusable business operations and workflows

MODELS

MongoDB documents, associations, validations and business rules

MONGODB

Persistent application data
Additional components
- Serializers and API response formatting.
- ActionCable and real-time communications.
- Concerns for shared controller behaviour.
- Background processing and integrations.
- Tests that verify business rules and security.
An important observation: your backend already has a service layer. Another AI agent should not assume that all business logic belongs in controllers or models.
3. Functional groups within the application
I recommend dividing the backend into the following domains. This is more useful than simply grouping files alphabetically.
Domain	Main models	Main responsibilities
Identity & Users	User, UserSchoolRole	Profiles, roles, authentication, school membership
Schools	School, RequestAccess	School registration, administration and access
Parents	User, Learner, Invitation	Parent onboarding, learner linking and communication
Teachers	User, TeacherGradeAssignment, TeacherInvitation	Teacher onboarding, assignments and teaching responsibilities
Learners	Learner, LearnerInvitation	Learner records, contacts, admissions and promotion
Academic structure	Grade, SchoolClass, Subject, Term	Grades, classes, subjects and academic years
Assessments	Assessment, Result	Tests, marks, performance and report cards
Attendance	AttendanceRecord	Registers, attendance and absence tracking
Communications	Conversation, Message	Individual and group messaging
Finance	Account, Payment, Transaction	Balances, payments, debt and financial records
Administration	AdminUser, PrCode	Administrative access and registration codes
Operations	SupplyRequest, Event, Trip	School operational activities


4. Understanding the most important model relationships
A. User and school relationships

The User model is central to the application.

It contains:
- Auth0 identity.
- Email and profile information.
- Multiple roles.
- Cash account.
- School memberships.
- Conversations and messages.
- Teacher assignments.
- Invitations.
- Onboarding information.
The important relationships include:
- User has many UserSchoolRole records.
- User has many Accounts.
- User has many Conversations.
- User has many TeacherGradeAssignments.
- User has many created Learners.
- User has an embedded OnboardingStatus.
- User has and belongs to many Schools.
One architectural distinction: a user's global role and their role within an individual school are not necessarily the same thing. UserSchoolRole is intended to represent the latter.

B. School academic hierarchy

School

Grade

SchoolClass

Learner
Additional relationships
- Teachers are linked to grades through TeacherGradeAssignment.
- Subjects maintain grade IDs.
- Learners maintain parent IDs.
- Classes maintain class teacher and subject teacher IDs.
This is one of the most important parts of the system because it connects school administration, teacher dashboards, parent communication and learner academic records.

C. Parent and learner relationships

The current architecture uses Learner as the main academic learner document.

A learner contains:
- First and last name.
- Accession number.
- School and grade IDs.
- Class ID.
- Parent IDs.
- Contact information.
- Academic year and promotion history.
The parents method resolves parent_ids to User documents with the parent role.

This is an important distinction: the parent is not represented by a separate Parent model in this workflow. The parent is a User with a role.

There is also a separate Student model, with a separate Guardian model. These should not automatically be treated as aliases for Learner and Parent. They appear to represent a second or legacy student-management structure.

D. Communications relationships

The main communication models are:
- Conversation
- Message
- User
- School
Conversations support individual and group scopes:
- individual
- class
- grade
- school
- teachers
- self
GroupConversationService resolves eligible participants using learner-parent relationships, teacher roles and teacher-grade assignments.

This is particularly important because your communications module depends on the school academic hierarchy.
5. Controllers and their responsibilities
The controller layer should be understood as the API entry point for each functional domain.
Controller	Main duty	Primary models/services
UsersController	Profiles, roles, school membership	User, UserServices
SchoolsController	School CRUD, admins, teachers and parents	School, User
GradesController	Grade management and hierarchy	Grade, SchoolClass, Learner
ClassesController	Class management and assignments	SchoolClass, Learner
LearnersController	Learner CRUD, search, promotion and import	Learner, learner services
MyLearnersController	Parent-facing learner access	User, Learner
InvitationsController	General invitation lifecycle	Invitation
LearnerInvitationsController	Learner admission invitations	LearnerInvitation
TeacherInvitationsController	Teacher invitation workflow	TeacherInvitation
TeacherGradeAssignmentsController	Teacher-to-grade assignments	TeacherGradeAssignment
ConversationsController	Create, list and manage conversations	Conversation, User
MessagesController	Send and retrieve messages	Message, Conversation
AssessmentsController	Assessment management	Assessment
ResultsController	Marks, reporting and performance	Result, Assessment
AttendanceController	Attendance records	AttendanceRecord
TermsController	Academic term management	Term
TransactionsController	Financial transactions	Transaction
DebtManagementController	Debtor and payment management	Account, Payment
SubjectsController	Subject management	Subject
TimetableEntriesController	Timetable management	TimetableEntry
SupplyRequestsController	School supply requests	SupplyRequest


There are also administrative controllers under api/admin and controllers for authentication and onboarding.

The important thing to understand is that controllers do not all implement business logic in the same way. For example, UsersController delegates user creation to UserServices::CreateUserService, while some other controllers perform substantial operations directly.
6. Routes: how the frontend reaches the backend
Your config/routes.rb is the API directory.

For example:
Frontend operation	API route	Controller	Model
Fetch user	GET /api/v1/users/show	UsersController#show	User
Fetch schools	GET /api/v1/users/schools	UsersController#schools	User, School
Fetch parent learners	GET /api/v1/parents/my_learners	MyLearnersController#index	Learner
Fetch school grades	GET /api/v1/schools/:id/grades	GradesController#index	Grade
Fetch grade classes	GET /api/v1/grades/:id/classes	ClassesController#index	SchoolClass
Fetch learners	GET /api/v1/learners	LearnersController#index	Learner
Fetch conversations	GET /api/v1/conversations	ConversationsController#index	Conversation
Fetch messages	GET /api/v1/conversations/:id/messages	MessagesController#index	Message
Record attendance	POST /api/v1/attendance/bulk_mark	AttendanceController#bulk_mark	AttendanceRecord
Fetch assessments	GET /api/v1/assessments	AssessmentsController#index	Assessment
Fetch results	GET /api/v1/results	ResultsController#index	Result


These routes are representative examples from the route declarations, not a complete endpoint inventory.
7. Important architectural problems discovered
These are areas I would investigate before asking another AI agent to modify the backend.

1. Communications authentication (Critical)

In both ConversationsController and MessagesController, I found:
# before_action :authenticate_user!
before_action :set_current_user

The mandatory authentication callback is commented out.

Both controllers also contain fallback logic that attempts to identify a user through request parameters such as user_id.

This is a serious security concern. A caller may be able to impersonate another user by supplying an identifier. Participant checks alone do not establish the identity of the caller.

Recommendation: Require verified token authentication, derive the acting user exclusively from the verified token, and enforce school membership and conversation participation server-side.
2. Multiple learner structures (High priority)

You have both Learner and Student.

Learner is used extensively in academic and parent-facing functionality, whereas Student has a separate Account and Guardian structure.

This creates a risk of duplicate student records and inconsistent business logic.

Document which structure is authoritative for each feature before extending either one.
3. Association inconsistencies (High priority)

Some associations appear inconsistent:
- Message declares belongs_to :user with inverse_of: :conversations, which does not match the corresponding User association.
- Its School association also points to :conversations.
- User declares both sent_messages and received_messages, but Message's corresponding associations need reconciliation.
- Subject stores grade_ids rather than declaring a Grade association.
- AttendanceRecord and Result use manually maintained learner IDs.
- UserSchoolRole depends on RequestAccess::ROLES.
These relationships should be verified against actual stored MongoDB documents, not just the association declarations.
4. Controller and route naming (Investigate)

Some files use unconventional naming:
- usersController.rb
- schoolsController.rb
Rails autoloading conventions normally expect users_controller.rb and schools_controller.rb.

These files deserve a Zeitwerk compatibility check.
5. Route coverage (Investigate)

The routes file also references dashboard, reports, import/export, authentication and other controllers that were not present in the controller file inventory I inspected.

We should verify which routes resolve successfully and which are legacy, planned or missing implementations.
6. Serialization strategy

I found only one dedicated serializer file in app/serializers:

pr_code_serializer.rb

Several models instead implement their own to_api_hash methods, while controllers also construct response hashes.

This means API response formatting is distributed across multiple layers. A future architecture document should identify the actual response contract for each endpoint.

These are preliminary code-review findings, not confirmed runtime failures. They deserve dedicated tests.
8. Your Mermaid model relationship file
model_relationships.mmd

Mermaid architecture diagram · Editable source file

(Created)

[Download model_relationships.mmd](sandbox:/mnt/data/model_relationships.mmd)

The diagram groups the models into:
- Identity and school membership.
- School academic structure.
- Parents and invitations.
- Communications.
- Academic records.
- Finance.
- Other school operations.
Solid and dashed connections distinguish declared associations from manually maintained ID references.

The diagram is an initial architecture map, not yet a fully reconciled database schema. Some secondary model associations and polymorphic or legacy relationships still require verification.

You can open the file using Mermaid Live Editor to visualise it.

I attempted to commit it directly to your requested GitHub branch, but the GitHub connection returned a permission error. The downloadable file is ready; it has not been committed to the repository.
9. What documentation should you create for another AI agent?
This is arguably the most important part of your request.

I recommend creating an ARCHITECTURE documentation directory in the backend repository.

Do not give another AI agent just one massive README. Give it a structured knowledge base.

Here is the documentation structure I recommend:

docs/architecture/

00_SYSTEM_OVERVIEW.md

What the application does, architecture, technology stack and major subsystems.
01_DOMAIN_GROUPS.md

Users, parents, teachers, learners, schools, academics, communications, finance and administration.
02_MODEL_CATALOG.md

Every model, fields, validations, callbacks, scopes, methods and associations.
03_MODEL_RELATIONSHIPS.mmd

Mermaid entity and relationship diagram.
04_CONTROLLER_CATALOG.md

Every controller, action, duties, authorization and dependencies.
05_API_ROUTE_MAP.md

HTTP method, endpoint, controller action, model, request parameters and response.
06_SERVICE_CATALOG.md

Service objects, business workflows and which controllers call them.
07_SERIALIZATION_AND_API_CONTRACTS.md

JSON response structures, serializers, to_api_hash methods and frontend contracts.
08_AUTHENTICATION_AND_AUTHORIZATION.md

Auth0, roles, school permissions, ownership, participant access and security boundaries.
09_DATA_FLOWS.md

User registration, parent onboarding, teacher onboarding, invitations, messaging, assessments and payments.
10_TEST_COVERAGE.md

Which tests protect which models, controllers, services and business rules.
11_KNOWN_ISSUES_AND_TECHNICAL_DEBT.md

Inconsistencies, duplicated functionality, legacy models and security concerns.
AI_AGENT_GUIDE.md

Instructions for future AI coding agents, safe modification rules and documentation references.
10. How I would divide the documentation by application functionality
I would go a step further and create domain-specific documentation.
Document	What another AI must understand
USER_DOMAIN.md	Auth0, users, profiles, roles and school memberships
SCHOOL_DOMAIN.md	Schools, administrators, access requests and school settings
PARENT_DOMAIN.md	Parent onboarding, learner linking and parent dashboards
TEACHER_DOMAIN.md	Teacher invitations, assignments and teaching permissions
LEARNER_DOMAIN.md	Admissions, learner records, parents, promotion and transfers
ACADEMICS_DOMAIN.md	Grades, classes, subjects, terms and timetables
ASSESSMENT_DOMAIN.md	Assessments, results, marks and report cards
ATTENDANCE_DOMAIN.md	Attendance registers, status and reporting
COMMUNICATIONS_DOMAIN.md	Conversations, messages, participants and ActionCable
FINANCE_DOMAIN.md	Accounts, payments, debt and transactions
ADMIN_DOMAIN.md	Admin operations, registration codes and system access


The distinction is important:
- MODEL_CATALOG.md describes what each model does.
- CONTROLLER_CATALOG.md describes what each controller does.
- API_ROUTE_MAP.md explains how the frontend reaches those controllers.
- DOMAIN documents explain how the entire functionality works across all three layers.
This is what allows an AI agent to understand a feature instead of simply finding a file with a matching name.
11. Recommended order for studying your backend
I would study it in this order:
1. Application foundation
   config/routes.rb, ApplicationController, BaseController, authentication and authorization concerns.
2. Identity and school membership
   User, School, UserSchoolRole, OnboardingStatus.
3. School hierarchy
   Grade, SchoolClass, Learner, Subject, TeacherGradeAssignment.
4. Parent and teacher workflows
   Invitations, learner linking, parent access and teacher assignments.
5. Communications
   Conversation, Message, ConversationsController, MessagesController, GroupConversationService, ActionCable.
6. Academic functionality
   Assessments, results, attendance, terms and timetables.
7. Financial functionality
   Accounts, payments, transactions and debt management.
8. Services, serialization and tests
   Understand how business workflows are implemented and verified.
12. The next phase: a complete repository documentation exercise
I have established the initial architecture, but I would not honestly call this a complete line-by-line repository audit yet. The remaining work is to inspect every controller action, all model methods, every service, all route declarations, and the corresponding tests.

I recommend that the next deliverable be a complete documentation package committed to a dedicated documentation folder, rather than trying to squeeze the entire backend into one document.

One important decision before proceeding:

Would you like the documentation to be created directly inside your backend repository under docs/architecture/, on the same branch, so that the documentation becomes part of SchoolHeadOffice's permanent source code?

My recommendation is yes. It will give you and future AI agents a shared, version-controlled reference for understanding and maintaining the backend.