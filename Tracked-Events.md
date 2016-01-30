
## Events Tapins
1. Publish started, succeeded, failed (audience: content authors, marketers, admins)
1. Login / logout (audience: admins)
1. Item creation, deletion, saving, moving(allowed templates setting) (audience: content authors, marketers)
1. User created, deleted (audience: admins)
1. Role created, deleted (audience: admins)
1. Package install started, ended (audience: admins)
1. Indexing start, end
1. Social profile created, logged in, attached to user

## Pipelines
1. Sitecore app start and end (initialize, shutdown)
1. Page test start (startPageTest)
1. Start, stop test (startTest, stoptest)
1. Contact list creation, deletion (listManagement.createList, listManagement.deleteList)
1. Campaign trigger (triggerCampaign)
1. Register page event (registerPageEvent)
1. Errors (mvc.exception)