## ASSIGNMENT COMPLETION PROCEDURES

Repeat the following steps for each exercise in this assignment.

1. **Follow the instructions to complete the exercise**

   - Open the exercise folder in the Explorer view on the left.
   - Open the exercise-specific README and carefully read the required prompts,
     messages, and behavior.
   - Write your code in the supplied Python script file.

2. **Run the script to test it yourself**

   Choose one of the following options to run your script. This should be your
   main debugging method. The automated tests are useful for checking behavior,
   but they are not a substitute for running the program yourself.

   **Option 1**

   From the terminal, navigate to the appropriate exercise subfolder. For this
   assignment:

   ```bash
   cd 01-tempify/
   python tempify.py
   ```

   **Option 2**

   Run the script from the assignment root using a relative path:

   ```bash
   python 01-tempify/tempify.py
   ```

3. **Run the automated tests**

   Run local tests before you submit your code. If a test passes, that behavior
   matches the expected result. If a test fails, read the failure message,
   compare it with the exercise README, and fix your code.

   If you need to install the testing dependency first, run:

   ```bash
   python -m pip install -r requirements.txt
   ```

   In VS Code:

   - Click the beaker icon on the left.
   - Locate the test you want to run.
   - Click the play arrow to run the test.
   - Green means the test passed.
   - Red means something is wrong. Check the failure details in the Test Results
     panel near the bottom of the window.

   From the terminal, you can also run:

   ```bash
   python -m pytest 01-tempify/tests/test_tempify.py -q
   ```

## General Tips

- Save your work often.
- Run your code after each significant change.
- After your script behaves correctly, run the automated tests.
- Commit and sync your code before you stop working so your Codespace and
  GitHub repository stay in sync.

## How to Submit

Most students will use the VS Code Source Control tab to submit the assignment,
though you can also use the terminal.

- Use the VS Code Source Control tab:
  - Click the `+` next to the list of changes to stage your work.
  - Write a commit message such as `Finished assignment 10`.
  - Click `Commit`.
  - Click `Sync`.
  - If you do not stage all changes before committing, use `Push` instead of
    `Sync`.

- Alternatively, use git in the terminal. Make sure you are in your
  `assign-10-yourusername` folder, then run:

  ```bash
  git add .
  git commit -m "YOUR MEANINGFUL MESSAGE"
  git push
  ```
