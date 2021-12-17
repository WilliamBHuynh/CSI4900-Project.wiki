## Designing and implementing an accessibility-focused app
There were some difficulties encountered during the development of the app as we needed to constantly check if the app was accessible. At times, the design of the app missed created accessibility concerns a new implementation was required. For example, when a button is hovered/focused on, it is highlighted in a fluorescent yellow which contrasts poorly over white text and icons. A new implementation was required to change the text and icon colour to black was it hovered/focused on to improve the colour contrast. 

## Creating REST calls in the Django server
Since this was the first time we worked with Django, there was a learning curve early on and we had issues with the REST API calls we created and testing them in Postman. In particular, the API calls we created resulted in a DataFrame type being returned but the expected result was a JSON type. This caused some confusion as the API worked when tested in a Jupyter notebook but failed in Postman. Eventually, we realized that we needed to parse the request so it was a JSON type being returned.

## Deploying to a production environment 
