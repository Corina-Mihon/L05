**Release Notes - v1.0**

**Overview**  
This version includes several improvements and updates to the password, email validation, and vowel counting functionality.

**Changes Summary**

- **Password Validation**: Ensured passwords are at least 10 characters long.
- **Email Validation**: Added a check for both `@` and `.` in the email string.
- **Vowel Counting**: Counted both lowercase and uppercase vowels in the text.

**Details**

- **PR #1**: Updated the `check_password` function to enforce a minimum password length of 10 characters.
- **PR #2**: Enhanced the `is_valid_email` function to validate emails by checking for both `@` and `.`.
- **PR #3**: Improved the `count_vowels` function to count both lowercase and uppercase vowels.

**What's Left Out**  
No major features were added in this release. The changes focus on improving validation and counting logic rather than introducing new functionality.
