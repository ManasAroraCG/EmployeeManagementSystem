# Employee Management System

A Git and Github assignment demonstrating repo creation, version control, branching, merging, remote repo management and merge conflict resolution.

## Features
- Employee Registration
- Employee Dashboard
- Git Branching Workflow
- Merge Conflict Resolution 

## Branch Structure
```
main
├── feature/employee-registration
├── feature/employee-dashboard
├── feature/login
├── feature/dashboard-conflict
```

## Screenshots

### Commit History

![Commit History](screenshots/commit_history.png)

### All Branches

![All Branches](screenshots/all_branches.png)

### Successful Merge

![Successful Merge](screenshots/task9.png)

![Successful Merge 2](screenshots/task14.png)

### Merge Conflict Resolution

![Merge Conflict Resolution](screenshots/task16.1.png)
![Merge Conflict Resolution](screenshots/task16.2.png)

## Task wise Screenshots

### Task 3 

![Task 3](screenshots/task3-status.png)

### Task 4 

![Task 4](screenshots/task4.png)

### Task 5 

![Task 5](screenshots/task5.png)

### Task 8 

![Task 8](screenshots/task8.png)

### Task 9 

![Task 9](screenshots/task9.png)

### Task 13 

![Task 13](screenshots/task13.png)

### Task 14 

![Task 14](screenshots/task14.png)

### Task 15 

![Task 15](screenshots/task15.png)

### Task 16 

![Task 16](screenshots/task16.1.png)
![Task 16](screenshots/task16.2.png)

## Branching Strategy

A feature-based branching strategy suitable for a team of multiple developers

### Main Branches

- `main` contains stable and production ready code.
- `develop` serves as the integration branch where completed features are merged before release.

### Supporting Branches

- `feature/*` branches are created for new features.
  - Example : `feature/employee-registration`
  - Example: `feature/employee-dashboard`

- `bugfix/*` branches are used to fix defects found during development.
  - Example : `bugfix/login-validation`

- `release/*` branches are created when preparing a production release.
  - Example : `release/v1.0`

### Workflow

1. Developers create feature branches from `develop`.
2. Features are developed and commited independently.
3. Completed features are merged back to `develop`.
4. Bugfixes are handled through dedicated bugfix branches.
5. Release branches are created from `develop` for final testing. 
6. Stable releases are merged into `main`

### Benifits

- Supports parallel development by multiple developers. 
- Keeps production code stable.
- Simplifies bug fixing and feature tracking.
- Reduces merge conflicts through isolated development.
