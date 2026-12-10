
# Windows User Account Management

## Scenario
Simulate common IT support responsibilities involving
employee onboarding, password resets, account access
management, and employee offboarding.

## Tools Used
- Windows Command Prompt (Administrator)
- Windows Local User Accounts
- net user command

## Procedures and Results

### 1. View Existing User Accounts
Command: `net user`

Successfully identified existing local Windows accounts.

### 2. Create an Employee Account
Command: `net user ITLabEmployee * /add`

Created a fictional employee account with password
protection and standard user privileges.

### 3. Verify Account Information
Command: `net user ITLabEmployee`

Verified that the account was active, required a
password, and belonged to the standard Users group.

### 4. Reset Employee Password
Command: `net user ITLabEmployee *`

Successfully reset the employee's password and
verified the updated password timestamp.

### 5. Disable Employee Account
Command: `net user ITLabEmployee /active:no`

Successfully disabled the account and verified
that its active status changed to No.

### 6. Re-enable Employee Account
Command: `net user ITLabEmployee /active:yes`

Successfully restored account access and verified
that its active status changed to Yes.

### 7. Delete Employee Account
Command: `net user ITLabEmployee /delete`

Successfully removed the test account and verified
that it no longer existed.

## Conclusion
Successfully completed the local Windows user account
lifecycle, from account creation to permanent removal.

## Skills Demonstrated
- Windows user administration
- Employee onboarding and offboarding
- Password management
- Account access management
- Principle of least privilege
- Command-line administration
- Technical documentation

## Screenshots

### Account Creation
![Account Creation](account-creation.png)

### Password Reset and Account Disabling
![Account Disabled](account-disabled.png)

### Account Reactivation
![Account Enabled](account-enabled.png)

### Account Deletion
![Account Deletion](account-deletion.png)
