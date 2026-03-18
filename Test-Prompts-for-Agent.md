# Test Prompts for Power Flow Code Generator Agent

Use these prompts to validate the Copilot Agent's ability to generate Power Automate flow JSON.

---

## Basic Pattern Tests

### Test 1: SharePoint → Teams (Simple)
**Prompt:**
```
Create a flow that posts to Teams when a new item is created in SharePoint
```

**Expected Output:**
- Trigger: SharePoint "When an item is created"
- Action: Teams "Post message to channel"
- Valid JSON with all required keys
- Proper connection references (shared_sharepointonline, shared_teams)

---

### Test 2: Excel → SharePoint
**Prompt:**
```
When a row is added to an Excel table, create a SharePoint list item
```

**Expected Output:**
- Trigger: Excel "When a row is added"
- Action: SharePoint "Create item"
- Dynamic content mapping from Excel columns to SharePoint fields

---

### Test 3: Teams → SharePoint
**Prompt:**
```
Log Teams channel messages to a SharePoint list
```

**Expected Output:**
- Trigger: Teams "When a new channel message is added"
- Action: SharePoint "Create item"
- Fields: Sender, Message Content, Timestamp, Message ID

---

### Test 4: Excel → Teams
**Prompt:**
```
Send a Teams notification when an Excel row is updated
```

**Expected Output:**
- Trigger: Excel "When a row is added or modified"
- Action: Teams "Post message"
- Message includes updated row details

---

### Test 5: Scheduled Flow
**Prompt:**
```
Daily at 9am, get items from SharePoint and post count to Teams
```

**Expected Output:**
- Trigger: Recurrence (daily at 09:00)
- Action 1: SharePoint "Get items"
- Action 2: Teams "Post message" with item count

---

## Specific Scenario Tests

### Test 6: File Upload Notification
**Prompt:**
```
When a file is uploaded to SharePoint document library, notify Teams with file name and uploader
```

**Expected Output:**
- Trigger: SharePoint "When a file is created"
- Action: Teams "Post message"
- Message includes: File name, Uploader name, File size

---

### Test 7: Approval Workflow
**Prompt:**
```
When a new expense claim is submitted in SharePoint, post approval request to Teams
```

**Expected Output:**
- Trigger: SharePoint "When an item is created"
- Action: Teams "Post message" with approval details
- Message includes: Title, Amount, Requestor

---

### Test 8: Multi-Action Flow
**Prompt:**
```
When a project status is updated in SharePoint, post to Teams and update an Excel file
```

**Expected Output:**
- Trigger: SharePoint "When an item is created or modified"
- Action 1: Teams "Post message"
- Action 2: Excel "Update a row"
- Proper runAfter configuration

---

### Test 9: Filtered Items
**Prompt:**
```
Every Monday morning, get high priority items from SharePoint and post summary to Teams
```

**Expected Output:**
- Trigger: Recurrence (weekly on Monday)
- Action: SharePoint "Get items" with $filter for Priority eq 'High'
- Action: Teams "Post message" with filtered count

---

### Test 10: Excel Data Sync
**Prompt:**
```
Sync new rows from Excel sales data to SharePoint opportunities list
```

**Expected Output:**
- Trigger: Excel "When a row is added"
- Action: SharePoint "Create item"
- Column mapping: Customer → Title, Amount → Value, Stage → Status

---

## Edge Case Tests

### Test 11: Minimal Prompt
**Prompt:**
```
SharePoint to Teams
```

**Expected Behavior:**
- Agent should ask for clarification OR
- Generate a basic SharePoint item → Teams message flow with placeholders

---

### Test 12: Complex Expression Request
**Prompt:**
```
When SharePoint item created, post to Teams with formatted date and concatenated name
```

**Expected Output:**
- Expression: @formatDateTime(utcNow(), 'yyyy-MM-dd')
- Expression: @concat(triggerBody()?['FirstName'], ' ', triggerBody()?['LastName'])

---

### Test 13: Multiple Connectors
**Prompt:**
```
When Excel row added, create SharePoint item and post to Teams
```

**Expected Output:**
- Trigger: Excel
- Action 1: SharePoint "Create item"
- Action 2: Teams "Post message"
- Both actions have proper runAfter

---

### Test 14: Conditional Logic
**Prompt:**
```
When SharePoint item updated, only post to Teams if status equals Approved
```

**Expected Output:**
- Trigger: SharePoint "When an item is created or modified"
- Condition action checking @equals(triggerBody()?['Status'], 'Approved')
- Teams action inside "If yes" branch

---

### Test 15: Specific Connector Mention
**Prompt:**
```
Use the Excel Online connector to trigger when a row is added, then post to Microsoft Teams
```

**Expected Output:**
- Explicit use of shared_excelonlinebusiness
- Explicit use of shared_teams
- Correct operation IDs

---

## Validation Checklist

For each test, verify:

- [ ] JSON is valid (no syntax errors)
- [ ] $schema is correct
- [ ] contentVersion is "1.0.0.0"
- [ ] parameters.$connections exists
- [ ] At least one trigger defined
- [ ] At least one action defined
- [ ] All actions have runAfter specified
- [ ] Connection names follow shared_[name] pattern
- [ ] No trailing commas in JSON
- [ ] Expressions use @ prefix
- [ ] Dynamic content uses triggerBody() or outputs()

---

## Expected Response Format

Each response should follow this structure:

1. **Confirmation**: "I'll create a flow that..."
2. **JSON Block**: Complete flow definition in ```json```
3. **Import Instructions**: How to save, import, and configure

---

## Scoring Rubric

| Criteria | Points | Description |
|----------|--------|-------------|
| Valid JSON | 20 | No syntax errors, proper formatting |
| Correct Schema | 15 | Proper $schema and contentVersion |
| Correct Triggers | 15 | Right connector and operation ID |
| Correct Actions | 15 | Right connector and operation ID |
| Proper runAfter | 10 | All actions specify runAfter |
| Valid Expressions | 10 | Correct @ syntax and functions |
| Import Instructions | 10 | Clear setup guidance |
| Connection Names | 5 | shared_[name] format correct |

**Total: 100 points**

**Pass Threshold: 80 points**

---

## Quick Reference: Expected Connector Mapping

| User Says | Connector | Connection Name |
|-----------|-----------|-----------------|
| SharePoint | SharePoint Online | shared_sharepointonline |
| Teams | Microsoft Teams | shared_teams |
| Excel | Excel Online | shared_excelonlinebusiness |
| Outlook | Office 365 Outlook | shared_office365 |
| OneDrive | OneDrive | shared_onedrive |

---

## Quick Reference: Common Operation IDs

### SharePoint Triggers
- When item created: `GetOnNewItems`
- When item modified: `GetOnUpdatedItems`
- When file created: `OnNewFile`

### SharePoint Actions
- Create item: `CreateItem`
- Get items: `GetItems`
- Update item: `UpdateItem`

### Teams Triggers
- When message posted: `OnNewChannelMessage`
- When keywords mentioned: `WhenKeywordAdded`

### Teams Actions
- Post message: `PostMessageToChannel`
- Get message: `GetMessage`

### Excel Triggers
- When row added: `OnNewRow`
- When row modified: `OnUpdatedRow`

### Excel Actions
- Get rows: `GetRows`
- Create row: `CreateRow`
- Update row: `UpdateRow`

---

## End of Test Prompts
