# CodeZero – QA Test Cases

**Product:** CodeZero AI IDE Extension  
**Version:** 2.3.5  
**Testing status:** Not executed – service connectivity limitation.

## Test Scenarios

| TC ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| TC01 | Install CodeZero extension | Extension installs successfully | Not Run |
| TC02 | Open CodeZero in VS Code | CodeZero interface loads | Not Run |
| TC03 | User authentication | User signs in successfully | Setup completed |
| TC04 | Sign out from CodeZero | User signs out successfully | Not Run |
| TC05 | Add a local Git repository | Repository is accepted | Not Run |
| TC06 | Index repository files | Repository files are indexed | Not Run |
| TC07 | Ask a general repository question | Relevant answer is returned | Not Run |
| TC08 | Ask about a specific file | Correct file information is returned | Not Run |
| TC09 | Ask about a function | Correct function explanation is returned | Not Run |
| TC10 | Ask about a class | Correct class information is returned | Not Run |
| TC11 | Ask a cross-file question | Information from relevant files is combined | Not Run |
| TC12 | Ask about dependencies | Relevant dependencies are identified | Not Run |
| TC13 | Ask about project structure | Folder structure is explained | Not Run |
| TC14 | Ask a follow-up question | Previous context is maintained | Not Run |
| TC15 | Repeat the same question | Consistent answer is returned | Not Run |
| TC16 | Ask an unrelated question | Appropriate response is returned | Not Run |
| TC17 | Ask about a missing file | System handles missing information appropriately | Not Run |
| TC18 | Ask about an undefined function | System avoids unsupported claims | Not Run |
| TC19 | Submit an empty question | Input is handled appropriately | Not Run |
| TC20 | Submit a long question | System handles the input appropriately | Not Run |
| TC21 | Test service connectivity failure | Clear error or recovery message is shown | Not Run |
| TC22 | Retry after a connection failure | Service reconnects when available | Not Run |
| TC23 | Test repository with no Git history | Appropriate repository handling | Not Run |
| TC24 | Change repository context | Answers reflect the selected repository | Not Run |
| TC25 | Close and reopen VS Code | Extension remains usable | Not Run |

## Testing Summary

- Total test cases designed: 25
- Executed: Not completed
- Passed: Not verified
- Failed: Not verified
- Blocker: CodeZero service connectivity issue

**Note:** These are planned test cases. They are not represented as executed test results.
