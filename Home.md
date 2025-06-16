# Smart Study Planner

## Project Scope

Group Name: shark

Team Members: Sahil Patel, Gustavo Sanchez

## Project Summary

Smart Study Planner is a Kotlin-based Android application developed using Jetpack 
Compose and RoomDB. The application enables students to plan, 
track, and manage their study-related tasks through structured input, 
deadline monitoring, reminders, and visual feedback. It functions fully 
offline using a local Room database and will be structured to optionally support login 
and synchronization through Firebase services in a later 
sprint. 

The app is targeted for deployment on a medium phone AVD (Android API 26) and 
will be developed incrementally across three sprints. Each sprint will deliver a 
clear subset of working functionality based on defined user stories.

## Key Features

- Add, edit, and delete study tasks with support for subjects, descriptions, and 
priorities  
- View upcoming tasks in a weekly calendar layout  
- Filter tasks by subject, priority, or completion status  
- Mark tasks as completed, and monitor overdue items  
- Receive deadline reminders using Android notifications  
- Track weekly completion progress and cumulative task statistics  
- Store task data locally using RoomDB  
- Implement MVVM architecture for maintainable codebase structure  
- Integrate Firebase Authentication and Firestore task syncing in Sprint 3 as an 
advanced module

## Table: study_tasks

| Field         | Type     | Notes                         |
|--------------|----------|-------------------------------|
| id           | Int      | Primary key (auto-generated)  |
| title        | String   | Task title                    |
| subject      | String   | Custom-defined label or tag   |
| description  | String   | Optional                      |
| due_date     | DateTime | Stored in ISO 8601 format     |
| priority     | Int      | 1 (Low), 2 (Medium), 3 (High) |
| is_completed | Boolean  | true if task is complete      |
| created_at   | DateTime | Timestamp of creation         |

## Application Architecture

Modules will be organized under ui/ , data/ , domain/ , and network/ directories. 
Navigation will be handled through Compose’s Navigation library with 
screen-level view model scoping.

## User Interface Design

The following screen structure will be implemented:

- Task List Screen – Displays upcoming tasks with color-coded status indicators     
- Calendar View – Weekly grid showing task density and links to specific dates  
- Task Editor – Allows creating and editing tasks with validation  
- Analytics Dashboard – Displays statistics such as weekly completion rate, total 
tasks, and overdue count
