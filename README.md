# Power Flow Code Generator

A complete grounding package for Microsoft 365 Copilot Agent Builder that enables natural language generation of Power Automate flow JSON.

## Overview

This project provides SharePoint-grounded documents and Excel reference sheets to train a Copilot Agent to generate valid, importable Power Automate flow definitions from natural language chat.

## Target User

**Anand** - IT professional at Leonardo UK, rolling out Copilot Studio, who needs to quickly generate Power Automate flows for common M365 scenarios without clicking through the UI.

## Package Contents

### 1. System Instructions Document
**File:** `01-System-Instructions-for-Copilot-Agent.md`

A comprehensive ~6000 word document containing:
- Core identity definition for the agent
- Critical rules (schema version, connection references, expression syntax)
- Connector reference guide (SharePoint, Teams, Excel)
- 6 complete pattern templates with JSON
- Expression language reference
- Validation checklist
- Import process documentation

**Upload to:** SharePoint Flow-Patterns document library

### 2. Connector Reference Files

#### SharePoint-Connector.csv
Complete reference for SharePoint Online connector:
- Triggers (6 operations)
- Actions (10 operations)
- Parameters with examples
- Dynamic content reference
- Common filter queries

#### Teams-Connector.csv
Complete reference for Microsoft Teams connector:
- Triggers (4 operations)
- Actions (9 operations)
- Message formatting options
- Dynamic content reference
- Mention formatting syntax

#### Excel-Connector.csv
Complete reference for Excel Online connector:
- Triggers (2 operations)
- Actions (8 operations)
- File location values
- Data type mappings
- Filter examples

#### Common-Expressions.csv
Expression language quick reference:
- Date/Time functions
- String functions
- Logic functions
- Collection functions
- Math functions
- Data access patterns

**Upload to:** SharePoint Connector-Reference folder

### 3. Example Flows
**File:** `Power-Flow-Examples.json`

10 complete, working flow examples:
1. SharePoint Item → Teams Notification
2. Excel Row → SharePoint Item
3. Teams Message → SharePoint Log
4. Excel Update → Teams Alert
5. Daily SharePoint Report → Teams
6. SharePoint File Upload → Teams
7. Teams Approval → SharePoint Update
8. Weekly Excel Report → Teams
9. SharePoint Item Update → Teams
10. Multi-Step Approval Workflow

**Upload to:** SharePoint Flow-Patterns/Examples folder

### 4. Test Prompts
**File:** `Test-Prompts-for-Agent.md`

20 test prompts with expected outputs:
- 10 basic pattern tests
- 5 specific scenario tests
- 5 edge case tests
- Validation checklist
- Scoring rubric

## Supported Patterns

### Primary Integration Patterns
1. **SharePoint → Teams**
   - When item created, post to Teams
   - When file uploaded, notify Teams

2. **Excel → SharePoint**
   - When row added, create SharePoint item
   - Sync Excel data to SharePoint list

3. **Teams → SharePoint**
   - When message posted, log to SharePoint
   - Teams form response → SharePoint list

4. **Excel → Teams**
   - When row updated, send Teams message
   - Excel report → Teams post

5. **Scheduled Operations**
   - Daily check SharePoint, email/Teams report
   - Weekly Teams reminder from Excel data

## Technical Specifications

### JSON Schema
- **Version:** Logic Apps 2016-06-01
- **URL:** `https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#`

### Connection References
| Service | Connection Name |
|---------|----------------|
| SharePoint Online | `shared_sharepointonline` |
| Microsoft Teams | `shared_teams` |
| Excel Online | `shared_excelonlinebusiness` |
| Office 365 Outlook | `shared_office365` |

### Trigger Types
- **Automated:** `OpenApiConnection`
- **Scheduled:** `Recurrence`
- **Instant:** `Request` with `"kind": "Button"`

## Setup Instructions

### 1. Upload to SharePoint

Create document library structure:
```
Flow-Patterns/
├── 01-Introduction-and-Quick-Start.docx (convert from MD)
├── 02-JSON-Schema-Reference.docx
├── 03-Common-Patterns-Guide.docx
├── 04-Expression-Language-Guide.docx
├── 05-Error-Handling-Patterns.docx
├── 06-Advanced-Scenarios.docx
└── Examples/
    └── Power-Flow-Examples.json

Connector-Reference/
├── SharePoint-Connector.xlsx (convert from CSV)
├── Teams-Connector.xlsx
├── Excel-Connector.xlsx
└── Common-Expressions.xlsx
```

### 2. Configure Copilot Agent

1. Open Copilot Agent Builder (light)
2. Create new agent
3. Upload system instructions (first 8000 characters)
4. Add SharePoint grounding:
   - Connect to Flow-Patterns document library
   - Connect to Connector-Reference folder
5. Test with prompts from Test-Prompts-for-Agent.md

### 3. Convert Files (Optional)

The CSV files can be opened directly in Excel and saved as .xlsx:
1. Open Excel
2. Data → Get Data → From File → From Text/CSV
3. Select the CSV file
4. Save As → Excel Workbook (.xlsx)

The Markdown files can be converted to Word:
1. Open Word
2. Open the .md file (Word supports Markdown)
3. Save As → Word Document (.docx)

## Usage Examples

### Example 1: Simple Flow Request
**User:** "When SharePoint item created, post to Teams"

**Agent Response:**
```json
{
  "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {...},
  "triggers": {...},
  "actions": {...}
}
```

### Example 2: With Expressions
**User:** "Daily at 9am, get today's SharePoint items and post count to Teams"

**Agent Response:**
- Trigger: Recurrence daily at 09:00
- Action: Get items with `$filter: Created ge '@{startOfDay(utcNow())}'`
- Action: Post message with `@{length(body('Get_items')?['value'])}`

## Success Criteria

1. ✅ User can chat natural language → Agent outputs valid JSON
2. ✅ All 3 connector types supported (SharePoint, Teams, Excel)
3. ✅ Generated JSON passes validation:
   - Valid JSON syntax
   - Correct schema version
   - Proper connection references
   - Valid expressions
4. ✅ Import process documented
5. ✅ Agent stays within token limits

## File Summary

| File | Size | Purpose |
|------|------|---------|
| 01-System-Instructions-for-Copilot-Agent.md | ~22KB | Main system instructions |
| SharePoint-Connector.csv | ~3.5KB | SharePoint connector reference |
| Teams-Connector.csv | ~3.5KB | Teams connector reference |
| Excel-Connector.csv | ~3.8KB | Excel connector reference |
| Common-Expressions.csv | ~5.8KB | Expression language reference |
| Power-Flow-Examples.json | ~24KB | 10 example flows |
| Test-Prompts-for-Agent.md | ~7KB | Validation test suite |

## Notes

- Agent generates code only - does NOT execute flows
- User must configure connections after import
- Some parameters (site URLs, list IDs) need manual update
- Focus on M365 connectors only (SharePoint, Teams, Excel, Outlook)
- All files are text-based for easy version control and editing

## License

Internal use for Leonardo UK Copilot Studio rollout.
