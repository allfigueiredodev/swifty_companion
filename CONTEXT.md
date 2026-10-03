# Swifty Companion

Swifty Companion is an Android application for retrieving and presenting information about 42 students.

## Language

**42 Login**:
The login identifier entered to retrieve a specific 42 student's information.
_Avoid_: Username, search term

**Student**:
A 42 account with a Common Core record that can be presented by Swifty Companion.
_Avoid_: Any 42 account, user

**Student Lookup**:
A request to retrieve one Student's information using their exact 42 Login.
_Avoid_: Search, user search

**Student Profile**:
The student details, skills, and project history presented after a successful Student Lookup.
_Avoid_: User page, account

**Common Core**:
The 42 cursus whose level and skills are presented in a Student Profile.
_Avoid_: 42 Cursus, cursus

**Project Result**:
A finished Common Core project attempt, whether passed or failed, presented with its project name, final mark when available, and outcome. Repeated attempts remain separate results.
_Avoid_: Completed project, project history item

**Campus**:
The 42 campus associated with a student.
_Avoid_: Location

**Active Location**:
The workstation location currently associated with a student; it is unavailable when the student is offline.
_Avoid_: Campus, historical location

**Evaluation Count**:
The number of peer evaluations a student has performed.
_Avoid_: Evaluation points, correction points, evaluations received
