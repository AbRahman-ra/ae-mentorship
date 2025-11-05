# Vacation Tracking System

## Vision

A Vacation Tracking System (VTS) will provide individual employees with the capability to manage their own vacation time, sick leave, and personal time off, without having to be an expert in company policy or the local facility’s leave policies.

## What the customer says

- The system must be easy to use
- In the real world, HR clerks may or may not be employees; however, if they are employees, they use two separate login IDs to manage these two different roles

## Features

- Implements a flexible rules-based system for validating and verifying leave time requests
- Enables manager approval (optional)
- Provides access to requests for the previous calendar year, and allows requests to be made up to a year and a half in the future
- Uses e-mail notification to request manager approval and notify employees of request status changes
- Uses existing hardware and middleware
- Is implemented as an extension to the existing intranet portal system, and uses the portal’s single-sign-on mechanisms for all authentication
- Keeps activity logs for all transactions
- Enables the HR and system administration personnel to override all actions restricted by rules, with logging of those overrides
- Allows managers to directly award personal leave time (with system-set limits)
- Provides a Web service interface for other internal systems to query any given employee’s vacation request summary
- Interfaces with the HR department legacy systems to retrieve required employee information and changes

## Questions to ask (brainstorming)

- How can we make the system easier to use? Possible Answers:
    - Make the logic as simple as possible
    - Focus on the design for a maintainable system (loose coupling, no duplications, etc...)
    - The system should be intuitive and close to the current implemented application in terms of UX
- Since HR clerks can have 2 roles (if they are employees), would it be a good idea to support multiple roles per user instead of having 2 ids and 2 accounts? If the answer is yes, will the HR clerk need an approval or it will be automatically approved (like department managers)? If they will need an approval for their own leaves, who will do so (Another HR clerk? another Role, i.e Head of HR/CEO?)? If it is a good idea to support multiple roles per user, is it feasable in terms of time and effort?
- Would it be a good idea to have a regular notifiction alongside with the email one for the new leave requests? I am assuming the authors did not propose such a thing because the book was written in a time where web sockets was unfamiliar
- What are the SSO login credentials?

## Functional Requirements

- A GUI for actors that allows them to use the system
- Role-based system with different set of permissions per role
- Employees should be able to apply for leaves
- Some employees should have the ability to have leaves with no approval from HR clerks (e.g Department Managers)
- Majority of employees will have to wait for HR approval for their leaves
- Email notifictions for new leave requests
- Leave validations (limits, allowed days, etc...)

## Non-functional Requirements

- The system should be implemented as a plugin to the current internet portal and integrates with the current hardware
- The system should be easy to use

## Constraints

- Hardware and company infrastructure constraints
- Users (internal application for our company's employees)

## Assumptions

- The users base is small (i.e we do not need any load scaling)
- SSO credentials are username/id and password
    - Why not email and password? Because it will cost the HR clerk to have 2 emails to use the system, which is unlikely to happen

---

## Use Case

**Note: I have alreay read the use case in the book (I don't remember it now), but I am writing my own rephrase of it to test my understanding**

1. The employee logs in to the system using their sso credentials
2. The employee gets redirected to home page after a successful login
3. The employee clicks on "New Leave Request" button
4. The employee gts redirected to the leave request form
5. The employee selects the dates of start and end of their leaves (up to 18 months forward), and determine its type (annual leave, sick leave, etc...)
    5.1. [OPTIONAL] the employee will have a validation in the panel that will detecct if the balance is exceeded
6. The employee will see the remaining leave balance before confirmation
7. The employee confirms the leave request by submitting the form
    7.1. If the leave request is not valid (leave balance at leave start < number of leave days requested), the employee will get redirected to the form again but with an error message (as a flash/popup)
8. The employee will get redirected to the home page with a success message
9. An email containing the leave request details will be sent to the HR clerks

## Flow Chart

![test](./Mentorship%20-%20VTS%20Flow%20Chart.png)

## Sequence Diagram

![test](./Mentorship%20-%20VTS%20Sequence%20Diagram.png)

## Pseudocode

```
function handle(request) is:
    if !is_valid(request) then:
        error = "invalid leave request"
        return redirect.to(form).with(error)
    store_request(request)
    notify_hr(request)
    return success
```