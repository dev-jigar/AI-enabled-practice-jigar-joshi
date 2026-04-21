# implementation outline

I would divide this work into three parts

Part 1 - Frontend Work

- Add a check box in General settings of repository, file is located at the /src/components/GeneralSettings/PullRequests.tsx.
- Make sure that the section is added properly which could adapt should existing UI.
- Upon checking the box a new small section should appear with the required input. The first input is dropdown which is unit(day/month/year) and just beside an input for numeric value. 
- There should exist two button `cancel` and `save` below the small section and relevant actions should be performed. 
- View for User who have already configured should include the selected checkbox, unit | values saved.
- Visit file is located at /src/components/PullRequest.tsx add checkbox Automatically delete head branches. the flag `delete-head` should be passed true upon API call for merging Pull request.

Part 2 - Backend Work

- Create a Endpoint with Request Method POST https://github.com/{`user-name`}/{`repo-name`}/settings/update_merge_settings with form payload is received in settings controller located at /src/apps/setting-ms/controllers/general-settings.ts.
- Prepare a request/response DTO for incoming form payload. 
- Add a migration by command `yarn nx settings-ms:migrate` to store configuration of repo by updating relevant entities.
- Create a Endpoint with Request Method DELETE  https://github.com/{`user-name`}/{`repo-name`}/delete-branch with a short description at /src/apps/purge.ts having payload of branch Id's. implement the business logic to read all the branches and delete it and observe the affected modules. 


Part 3 - Integration work and verifying
- Wire up the backend api with the frontend component. 
- Prepare Jest test cases to verify this functionality end to end on the headed browser.
- Prepare unit test cases in both frontend and backend.