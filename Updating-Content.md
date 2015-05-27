# How to Update Content in the Application

General notes:
* If a form field is followed by a *, such as prisoner name, then you have to enter a value in order to save the changes you've made. Otherwise, the field is optional.

## Login

1. Navigate to http://dev-prisoners.jumpstart.ge/en/users/sign_in
2. Login with your email and password (if you don't have an account, contact one of the site admins)

## Add a new prisoner

1. Navigate to http://dev-prisoners.jumpstart.ge/en/prisoners/new
2. Enter the name of the prisoner.
3. Click the button "Add New Incident".
4. Select a date of arrest. This and the name of the prisoner are the only required fields to create a prisoner; if you don't have any more info about the prisoner, skip to step #10.
5. Add a description of the arrest.
6. Select one or more tags. If you want to add a tag that isn't listed in the dropdown, click the "create it here" link below the dropdown and create the tag. When you return to the prisoner edit page, the new tag will be listed in the tag dropdown. (You will have to refresh the page).
7. Select charges under which the prisoner was arrested. If the charge isn't listed in the dropdown, click the "create it here" link below the dropdown to create it first.
8. Select the prison where the prisoner is being held. If the prisoner isn't listed in the dropdown, click the "create it here" link below the dropdown to create it first.
9. If the prisoner has been released, add a date of release and a description of the release.
10. Click the "Create Prisoner" button. You should see the message "Prisoner was successfully created.", and the prisoner should now be in the list of prisoners at http://dev-prisoners.jumpstart.ge/en/prisoners/

## Add a new prison

1. Navigate to http://dev-prisoners.jumpstart.ge/en/prisons/new
2. Add a name (required)
3. Add a description (optional)
4. Click "Create Prison"

## Add a new article

1. Navigate to http://dev-prisoners.jumpstart.ge/en/articles/new
2. Add a number (required)
3. Select the criminal code to which the article belongs (required)
4. Add a description (optional)
5. Click "Create Article"

## Add a new tag

1. Navigate to http://dev-prisoners.jumpstart.ge/en/tags/new
2. Add a name (required)
3. Add a description (optional)
4. Click "Create Tag"

## Editing something that already exists

1. Navigate to the corresponding list (of tags, prisoners, etc.). For example, if you want to edit a prisoner, go to   http://dev-prisoners.jumpstart.ge/en/prisoners
2. Find the record you want to edit and click the "Edit" button
3. Make changes
4. Click the Update button

