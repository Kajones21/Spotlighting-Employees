# Spotlighting-Employees

## Project Background
Fostering a culture of appreciation is vital to maintaining high employee morale. People can often become very absorbed in meeting deadlines and completing projects, without acknowledging everyday contributions. Giving and receiving appreciation can have a significant effect on improving mental health and preventing burnout. 

## Project Requirements

* Users should be able to send notes of gratitude to each other
* Users can send notes as themselves or anonymously
* Identification fields (Unit) become optional if anonymous is selected
  * Unit is not pre-populated since Microsoft Profile might be outdated
* Anonymous notes must go through an approval chain
* Notes can be sent in individualized form as either a Teams message or an email
* Displaying the notes on the home page is optional

## SharePoint List
1. SenderPerson (people column)
2. Recipients (people column)
3. AwardType (Choice column)
4. MessageFormat (Choice column)
5. IncludeinShoutOutPage (Choice column; Yes/No)
6. Status (Choice column)
7. PostDate
8. Unit (Choice column) 

## Power Apps

### Appreciation Gallery Screen
![Appreciation Gallery Screen](https://github.com/Kajones21/Spotlighting-Employees/blob/main/AppreciationAppGallery.png)

Employees can submit six types of appreciation notes: Innovation, Team Work, Going Above & Beyond, Publications/Presentations, Becoming a Grant Recipient, and Leadership. Each type of appreciation note displays a specific SVG image. The gallery displays submissions for the current day and the past seven days.

### Appreciation Form Screen
![Appreciation Form Screen](https://github.com/Kajones21/Spotlighting-Employees/blob/main/AppreciationAppForm.png)

## Power Flow
**Variables:** 

Variable1: Approver's email

- A new record is created in the SharePoint List when a form is submitted in Power Apps.
- An email is sent to the submitter letting them know the submission was successfully added.
- Approval is sent to the executive secretary, and they approve or deny the item and leave a comment
  - Denied
    - Email is sent to the sender of the Executive Secretary's decision and comments. The user can resubmit the request using the comments provided.
    - Flow is terminated successfully.
  - Approved
    - The request is updated as approved in SharePoint.
    - Request is checked to see if the request was marked as 'Send Anonymous'
      - Anonymous
          - An adaptive card is sent by either Teams or Email based on the user's chosen communication method.
      - Not Anonymous
          - An adaptive card is sent by either Teams or Email based on the user's chosen communication method.
