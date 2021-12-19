# Views
## Games View
Description: Displays a list of all games scheduled for the given date. Also, the ability to iterate through dates back and forward. \
Rationale: A vital feature to NBA apps so users can view when their favourite teams play and the results. 

## Boxscores View
Description: Displays a table listing all the player stats of the teams that played on a given date. \
Rationale: Expanding the Games View functionality and user interaction, a user can view the boxscores of a specific game. 

## Standings View
Description: Displays a table listing all the team's stats of the current season. \
Rationale: Another vital feature to NBA apps so users can view the standings of their favourite teams. 

## Predictions View
Description: Displays a table showing the predicted winner out of two teams, also shows relevant stats needed to create the prediction\
Rationale: An important feature when trying to create a product that provides unique insights and differs our app from others. 

# Accessibility 

## Screen reader support
Description: Supports NVDA screen reader on every view of the app with the use of Accessible Rich Internet Applications (ARIA) techniques. \
Rationale: One of the most popular screen readers for visually impaired users and native support for ARIA techniques in Angular.

## Live Announcer 
Description: Announces messages for screen readers using ARIA's `aria-live` region \
Rationale: Aids users with visual impairments by announcing messages and native support in Angular. 

## Tabindex
Description: Ability to press tab to iterate through elements on the page and shift tab to go backwards. \
Rationale: Accessibility feature for users that prefer to use keyboard navigation than a mouse.

## Zoom in and out 
Description: Allows user to zoom in and out of elements on a page \
Rationale: Zooming in and out of elements allows users with a visual impairment to adjust the screen elements to a size that they can read well. Developing zooming ourselves, rather than relying on the built-in browser, allows us to make sure that no elements will overlap eachother and makes zoom consistent across any web environment. 

## Keyboard shortcuts
Description: Ability to use the app with just the keyboard, using different shortcuts \
Rationale: A very necessary feature to make the app more accessible to those with motor disabilities. Users with motor disabilities often are not be able to use the mouse, and rely on the keyboard to use a computer. Having keyboard shortcuts ensures that these users can user our app without any discomfort. 
