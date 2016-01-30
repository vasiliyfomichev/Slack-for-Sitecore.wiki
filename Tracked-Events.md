
## Events Tapins
1. Publish started, succeeded, failed (audience: content authors, marketers, admins)
1. Login / logout (audience: admins)
1. Item creation, deletion, saving, moving(allowed templates setting) (audience: content authors, marketers)
1. User created, deleted (audience: admins)
1. Role created, deleted (audience: admins)
1. Package install started, ended (audience: admins)
1. Indexing start, end(audience: admins)
1. Social profile created, logged in, attached to user(audience: content authors, marketers)

## Pipelines
1. Sitecore app start and end (initialize, shutdown) (audience: admins)
1. Page test start (startPageTest) (audience: content authors, marketers)
1. Start, stop test (startTest, stoptest) (audience: content authors, marketers)
1. Contact list creation, deletion (listManagement.createList, listManagement.deleteList)(audience: content authors, marketers)
1. Campaign trigger (triggerCampaign) (audience: content authors, marketers)
1. Register page event (registerPageEvent) (audience: content authors, marketers)
1. Errors (mvc.exception) (audience: admins)