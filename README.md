# ARIN121 Assignment 3 - Travel Planner

This is my AI travel planner for ARIN 121. The full system prompt is in system-prompt.md and it was tested in Google AI Studio Playground.

## What it can do

- Build a day by day itinerary with morning, afternoon and evening activities, an estimated total cost for the group, and indoor backups for outdoor activities. It asks for dates and group size if they are missing, checks which place you mean if a destination name is shared, and stays focused on travel.
- Helps change an existing plan. It asks one question at a time, suggests changes, asks if they work, and keeps updating the plan until you are happy.
- Includes a Menu which lets you choose between the two activities and switch between them without repeating your trip details.

## How to use it

1. Paste system-prompt.md into the system instructions in Google AI Studio.
2. Send a general message like "Hi" and the menu will appear.
3. Choose an activity by typing 1 or 2, the activity name, or what you want in your own words.
4. To switch activities, ask for the other one or type "menu." Your destination, dates, group size and budget will carry over.
