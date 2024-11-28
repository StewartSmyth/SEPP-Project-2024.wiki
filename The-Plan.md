# The Criteria
- Database (MySQL)
- Backend (Python flask, SQLAlchemy)
- Frontend (Java)
## Integration
- initial setup
## Software Engineering
- Version Control (done by using git)
- Build automation
- Testing
- Continuous integration (Github actions)
- Continuous deployment
- Containerisation
- Observability (hasn't gone through yet)
## Database
- recipe
- recipe_ingredient
- ingredient
- house_ingredient
- Querying database

## Backend
### "the backend job"
- collects:
- recipes that include at least one owned ingredient
- all ingredients which are in the fridge
- which ingredients are used by which recipes
- runs whenever the recipe suggestion page is opened or a button is clicked
### the other backend job
- function accessible to specific SSH Admins to add new recipes
- inputting: name, ingredients, link and cooking time
- via cmd interface

## Frontend
### Searching
- Text box
- Button for searching
- if the button is pressed it only shows the recipes which exactly contain the string in the text box
- only includes recipes which have up to the number of missing ingredients as are in the number input
### Filtering
- Number input for missing ingredients
- Drop down with a button for each ingredient 
### Table
- row for each recipe displaying the name, ingredients, time and a link
- ingredients in the fridge are green, red otherwise
### Sorting
- sorted by how many missing ingredients there are