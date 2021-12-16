## Persona
To help us better understand the primary user for this app, we created a persona. \
\
Josh, an avid basketball fan. \
Josh has been following the NBA since he was a kid and enjoys keeping up with the regular season as a buildup to the playoffs. While watching the game on TV is not an issue, he finds it challenging to check the schedule and box scores on his laptop due to the websites not accommodating for his visual impairment. He would love to see an application that is easier to use and navigate for the visually impaired. 

The right tool for Josh allows him to navigate through keyboard shortcuts, ability to increase the font size (while keeping the app responsive), has contrasting colours and a text to speech feature. Game predictions and other insights would also be a plus.

## Accessibility research
Before designing our app, we did research on building accessible apps and found a list of accessibility considerations from https://fuzzymath.com/blog/improve-accessibility-for-visually-impaired-users/. 
1. Contrasting colours and large enough text
2. Limit colour palette (http://colorsafe.co/)
3. Ability to manually adjust the font size
4. Communication other than colour (underlines for the link, icons and bolding)
5. Keyboard shortcuts
6. Descriptive link labels
7. Use alt text for non-text content (images, videos)
8. Use headings to organize content (the main page could be a list of large headings that can be expanded)
9. Descriptive titles

In addition, we took considerations from the following sources: \
Angular accessibility: https://angular.io/guide/accessibility 
1. Aria labels
2. Tab index

Material design accessibility: https://material.angular.io/cdk/a11y/overview
1. Live announcer 
2. Focus elements

## Accessibility features
To see a list of implemented accessibility features and their rationale, visit the [Features page](https://github.com/WilliamBHuynh/CSI4900-Project/wiki/Features#accessibility).

## Colours
Picking the correct colour palette is key to building accessible apps as there needs to be enough contrast between the background and content so it's legible for anyone with low vision or who has colour deficiencies. The Web Content Accessibility Guidelines recommends a colour contrast ratio of at least 4.5:1 (https://www.w3.org/TR/WCAG20-TECHS/G18.html). Our colour palette passes these recommendations of a ratio of 17:1 and 9.58:1. \
\
Constract checker (https://webaim.org/resources/contrastchecker/): \
[Focus colour ratio](https://drive.google.com/file/d/1CvipaW9HNwKpLsUuSV1WmtNt0DYFk79v/view?usp=sharing)  
[Title colour ratio](https://drive.google.com/file/d/1SpBDXcV4whZcGwsdbLRf8mq2j5vx01yk/view?usp=sharing)
