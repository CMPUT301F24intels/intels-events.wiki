# Attendance
   - [x] Dhanshri
   - [x] Aayushi
   - [x] Janan
   - [x] Katrina (Online)
   - [x] Kanishka
   - [x] Het

# Summary
   - Did a practice demo with TA

# Sprint Planning: Tasks for everyone to complete between Project Part 3 and 4
   - Aayushi
      - [X] Complete User Story 01.01.02 (leave waitlist)
        - Only deleted locally make sure it deletes/updates from the Firebase as well
      - [X] Complete User Story 02.05.01 (organizer sends notification to selected entrants)
      - [X] Make sure notifications are sent based on deviceId, entrants should ONLY be able to 
           see notifications specific to them and not other entrants/organizers etc. 
      - [X] Entrant leaving waitlist button needs to change from trash can to minus sign, or 
           something more meaningful (TA feedback)
      - [X] Lottery list generated needs to have just names and remove the username (TA feedback)
      - [X] If user declines to sign up, require another chance to be selected in the redraw. (US 01.05.01)
      - [X] Opting out of receiving notifications based on preference set when creating profile, can edit
           in edit profile settings. (US 01.04.03)
      - [] Set notifications up in the android phone as well, basic notifications that direct back to 
           notifications activity in app. (Forums update)
      - [X] When entrant joins a waitlist for the first time, ask them to set up their profile and link
           to device ID and never ask them for their information again. Remove the join as guest functionality. 
      - [X] Ensure profile pictures are also updated when users are added to each list
      - [X] Entrant in waitlist, if you choose false in edit profile, it still sends notifications 
      - [] Lottery list needs a delete functionality for cancelling entrants that did not sign up for the event 
      - [] Check all code for notification sending (BASED ON DEVICE ID)


   - Janan
      - [X] Complete User Story 02.04.02 (update event poster)
            - Can replace event poster in UI, storage, and Firestore
      - [X] Complete User Story 03.03.01 (remove images as an admin)
            - The button to remove an image will only appear if there is an image to remove
      - [X] Complete User Story 01.08.01 (warn entrants before joining an event that requires geolocation) 
      - [X] Under edit event details, the current QR code can be replaced in the UI view, storage, and Firestore
      - [X] Implement the edit button in Manage Events > Select an Event
      - [X] Fix deleting associated images from storage when deleting event
      - [X] Add facility tab in "Manage App" where admin can view all facility and click on a facility to view its details
      - [X] Add confirmation dialogs to confirm delete where applicable
      - [X] Go through all xml files to ensure consistency in fonts, font sizes, button sizes, and placement of UI elements
      - [X] Fix event and facility deletion not working
      - [X] Move Create Facility page to when "Manage Events" is clicked for first time
      - [X] ⁠When you add an event, all fields must be mandatory
      - [X] Make all fields for facility mandatory except image 
      - [X] ⁠Remove toggle for notification pref from event creation 
      - [X] When facility is deleted by admin, the corresponding events for that facility need to also automatically be deleted 
      - [X] Profile deletion from admin does not work correctly due to profile document id saved as deviceID
      - [X] Profile deletion does not result in deleting profile picture from storage 
      - [X] Change all toggle switches background to transparent 
      - [X] Get the facility name automatically from the device ID and display it for the event details for the event created
      - [X] Event poster needs to be bigger for entrants to see
      - [X] Add progress bar at loading screens
      - [] Change trash can to i with waiting list count
           - Query took too much processing time so disabled implementation
      - [X] Make event name unchangeable when creating


   - Dhanshri
      - [x] Show admin profile details when they select an entrant
      - [x] Entrant can edit their following information:
          - Name
          - Email
          - Phone Number
      - [x] User can add/update profile picture for personalized experience
      - [x] All changes reflected on database
      - [x] Take a photo in create profile did not work
      - [x] Phone number should be optional when signing up/creating profile
      - [x] In edit profile, profile picture is too small 
      - [] Add back button to Create Facility and Create Profile (if needed)
      - [] Be consistent in camera gallery option everywhere


   - Katrina
      - [x] Complete User Story 02.06.04(cancel entrants that did not sign up for the event)
          - Put a Delete button on each profile in cancelled list when click it will delete the profile locally and firebase
      - [x] Complete User Story 02.07.03(organizer send a notification to all cancelled entrants)
          - Send view in notification tab but need to fix as entrant can see the other entrant notification also
      - [x] Fix the User Story 02.06.03 (final list of entrants who enrolled for the event)
          - In final list page entrant it will show the profile of entrant who accepted to join the specific event in notification tab
      - [x] Fix the User Story 02.06.02 (see a list of all the cancelled entrants)
          - In cancel list page it will show the profile of entrant who declined to join the specific event in notification tab
      - [x] Date/time for event creation needs to be chosen from calendar
      - [x] Remove the chair from lottery success screen to something more standard 


   - Het
      - Worked On storyboard and UI, Polished Completed User stories and started user story of removing hash data from firebase.
      - [] Search bar needs to work 
      - [] User story 02.03.01 (check project problem description, about optionally limiting number of entrants who can join waitlist)


   - Kanishka
      - Worked on Uml and started working on the user story "the admin can browse images(posters, profiles and all).
      - [] Geolocation should be per entrant and tie it to waitlisted_entrants maybe
      - [] Image browser for profile picture is cut off
      - [] When deleting images from image browser in Admin, the image is removed from storage, but the link to the image does not become NULL in event/profile/facility details in FireStore