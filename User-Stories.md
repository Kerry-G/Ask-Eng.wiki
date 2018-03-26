## Reasons for User Stories
When a feature is proposed there needs to be a concrete idea of what is involved to deliver the feature: the high level steps to implement, the time allocated, risk, priority and most importantly the purpose to the user of the feature.

## User Stories
1 point is ~ 10-15 minutes, 5 points is ~ 1 hour

***
id = 1

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Home Page Questions| As any `user`, I want to be able to `view, sort and visit` questions that other's have asked so that I can `view answers` to questions.           	| 20       | Low | High |

Tasks
1. Question Model must be created - Jon, Nico, Megan
2. API Routing for Questions and Answers must be available (sort on backend) - Jon, Nico
3. Front-end component for Question must be coded - Kerry
4. Front-end component for listing Questions (sorting the list) must be coded - Kerry
5. Have Question and Answer page made - Jon

***
id = 2

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Login| As a `logged out user with an account`, I want to be able to `login` so that I can `ask and answer` questions.           	| 20       | High | High |

Tasks
1. User Model must be created - Jon, Nico
2. API Routing for users must be available  - Jon
3. Password must be correctly hashed - Jon
4. Front-End Component must be coded for logging in - Kerry
5. Ability to register must be integrated into system

***
id = 3

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|User Registration| As a `logged out user without an account`, I want to be able to `register` so that I can begin to `ask and answer` questions.           	| 20       | High | High |

Tasks
1. User Model must be created - Jon, Nico
2. API Routing for users must be available  - Jon
3. Password must be correctly hashed - Jon
4. Front-End registration component must be coded for registration - Kerry, Ramez

***
id = 4


| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Ask Question| As a `logged in user`, I want to be able to `ask` questions by a type of `engineering` so that I can `get answers` to my questions.           	| 15       | Medium | High |

Tasks
1. Question Model must be created - Jon, Nico, Megan
2. API Routing for accepting new Questions must be available - Jon, Nico
3. Front-end component for asking question (title, text, engineer) - Kerry
4. Visual Confirmation for user must be coded

***
id = 5

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Answer Question| As a `logged in user`, I want to be able to `answer` questions so that I can `get ups and downs` to increase my `score`.           	| 30       | Medium | High |

Tasks
1. Question and Answer Model must be created - Jon, Nico, Megan
2. API Routing for accepting new Answers must be available - Jon, Nico
3. Front-end component for question (title, text, engineer, ups, downs) - Jon
4. Front-end component for answering question (text) - Jon
5. Front-end component for answer (text, ups, downs) - Jon

***
id = 6

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Profile| As a `logged in user`, I want to be able to `view and edit` my `profile` so that I can update my email, change my password, change my engineering type and change my display image.           	| 35       | Medium | Low |

Tasks
1. User model must be created - Jon
2. API routing for Users must be available for accepting and sending user data - Jon
3. Front-End routing must be created for Profile page - Jamal
4. Profile Page component - Ramez, Sharon
5. Ability to change email - Jamal
6. Ability to change password - Jamal
7. Ability to change engineering type - Jamal
8. Ability to change profile picture - Jon

***
id = 7

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|User information dropdown| As a `logged in user`, I want to be able to have a `dropdown with actions` so that I can get to my profile, update settings and logout.           	| 15       | Medium | Low |

Tasks
1. User model must be created - Jon
2. API routing for Users must be available for accepting and sending user data - Jon
3. Dropdown component must be created - Ramez
4. Profile page must be available
5. Logout function must be coded - Kerry

***
id = 8

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Email Registration| As an `administrator`, I want to be able to have `verification emails sent` so that users can verify that they attempted to `create an account`.           	| 15       | High | Low |

Tasks
1. User model must be created - Jon
2. API routing for Users must be available for accepting and sending user data - Jon
3. Registration component must be coded - Ramez, Kerry
4. Backend must mail user attempting to register - Nico


***
id = 9

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Search| As a `user`, I want to be able to `search` questions from the home page.           	| 25       | High | High |

Tasks
1. Backend Search API must be created - Megan
2. Backend Model must be created - Megan
3. Frontend must call backend API when searching - Ramez

***
id = 10

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Testing| As an `admin`, I want to be able to `test` all components on front-end and assert that all backend-models work properly.           	| 30       | Low | High |

Tasks
1. Front-end tests need to be configured - Kerry
2. Front-end tests need to be developed - Kerry
3. Back-end tests need to be configured - Nico
4. Back-end tests need to be developed - Nico, Jon

***
id = 11

| Title | Story Description	| Points | Risk	| Priority           |
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|Tags| As a `logged-in user`, I want to be able to `add` tags to questions after I ask them.           	| 10       | Low | Medium |

Tasks
1. Backend-end schema changes to question must be added - Jon
2. Ability to add new tags must be added to the question component - Kerry
