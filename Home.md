Welcome to the CS690-FinalProject-PartyList wiki!

# Project Scenario
A Day in the Life of Olivia

Morning

Olivia sits down with a cup of tea and her notebook, ready to finalize the guest list for her upcoming party. She flips through her notes, realizing she’s written the names down in three different places. **“Who did I invite again?”** she wonders.

 

Late Morning

At work, Olivia texts her friend Sarah to confirm if she’s bringing a **plus-one**. Sarah replies, “Yes! My cousin is coming, too.” Olivia quickly jots that down in her notebook but worries she’ll lose track of it again.

 

Lunch

Over lunch, Olivia overhears a coworker talking about planning their wedding. “I kept track of **RSVPs, plus-ones, and dietary preferences** all in one place,” they say. Olivia nods, thinking that would be helpful for her party, too.

She tries to remember if her cousin is vegetarian or if it’s her coworker’s partner. “I’ll check my messages later,” she mutters, already feeling overwhelmed.

 

Afternoon

After work, Olivia heads to the store to start planning the menu. She realizes she still doesn’t know **how many people are coming**. “Do I need snacks for 10 or 20?” she wonders aloud.

 

Evening

Back home, Olivia looks at her scattered notes again. **Some guests confirmed, some didn’t, and others are still pending**. She sighs, thinking, “I wish I had a way to track all of this in one place.”

# Business Requirement

I will develop a software application that helps Olivia keep track of all of her party planning details. This application will integrate the names of the people she invited, those who have or have not RSVPed, those who said they were not attending, the names and head count of plus-ones, and any dietary preferences. These notes will be combined into one seamless application allowing Olivia to quickly and easily access all her party Guests' information and plan accordingly. 

# Use Cases

### UC1: View Complete Party List
* User selects the "View Party List" menu option 
* The program displays a table of all the guest's names and information

### UC2: Add a New Guest to the Party List
* User selects the "Add New Guest" menu option
* The program prompts the user to enter the guest's first and last name
* User hits enter and the new guest is integrated into the party guest list

### UC3: Check Guest RSVP Requests
* User selects the "Edit RSVP Status" menu option
* The program prompts the user to enter the name of the guest they would like to edit the RSVP information for
* The program then prompts the user to enter "Yes" or "No"

### UC4: Check Guest Dietary Preferences
* User selects the "Edit Dietary Preferences" menu option
* The program displays a new menu with the options "Display RSVP List," "Edit RSVP List," and "Return to Main Menu"
