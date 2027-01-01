# Day 1: Set Up GitHub

Today you will build your own homework repository on GitHub and turn in your first assignment, Homework 0. You will use the same repository and the same steps for every GitHub homework in this course.

**Time:** about 45 minutes

**You need:** a computer with a web browser and an email account. You do not need to install anything.

**See a finished one first:** [example submission](example-submission/). Every homework you turn in should look like this, with its own folder and a filled-out README.

GitHub changes its buttons from time to time. If your screen doesn't match a step, take a screenshot and ask an AI assistant where the button went, or ask your instructor.

## Four words to know

| Word | What it means |
| --- | --- |
| **Repository** (or "repo") | An online home for a project. Yours will hold all of your homework. |
| **Folder** | Works like a folder on your computer. Each homework gets its own. |
| **README.md** | The page GitHub shows when someone opens a folder. This is where you write up your work. |
| **Commit** | Saving a change to GitHub, with a short note about what you changed. |

## What makes a README useful

A README is the first thing people read, and often the only thing. Someone who has never heard of this class should be able to read yours and understand your work without opening another file. The name of the assignment or a single sentence is not enough.

A useful README answers four questions:

1. **What is this?** The purpose of the work, in plain words.
2. **What did you do?** The steps you took and the tools you used.
3. **What is in here?** Each file, and what it is for.
4. **What did you find or make?** Your results, with numbers or pictures.

| Not useful | Useful |
| --- | --- |
| "Homework 1" | "This homework compares how two AI chatbots write a SWOT analysis for the same company." |
| "I tested a spam filter." | "I sent 10 emails to a test account. The filter sorted 8 of them correctly." |
| "See the attached file." | "`results.csv` has one row per email and shows where each one landed." |

## Step 1: Create your account

1. Go to [github.com](https://github.com) and sign up. If you already have an account, sign in and go to Step 2.
2. Pick a username you would be comfortable showing an employer. Your homework will be public, so you don't have to use your full name.
3. Open the email GitHub sends you and verify your address.
4. Save your password somewhere safe. You need this account all semester.

**You should see:** your GitHub home page, with your profile picture in the upper-right corner.

## Step 2: Create your repository

You do this once. All of your homework goes in this one repository.

1. In the upper-right corner, click the **+** and choose **New repository**.

   ![The plus menu with New repository as the second choice](images/step2-plus-menu.png)

2. For **Repository name**, type exactly `ai-ml-homework`.
3. Set the visibility to **Public**. If it is private, your instructor can't open your work.
4. Turn **Add README** on.
5. Leave everything else alone. Your page should match this one, with your own username as the owner:

   ![The new repository form with the name ai-ml-homework, Public visibility and Add README turned on](images/step2-new-repository.png)

6. Click **Create repository**.

**You should see:** a page titled `ai-ml-homework` with one file in it, `README.md`. It has nothing in it yet but the name. You will write it in Step 7.

![A new ai-ml-homework repository with one README.md file](images/step2-result.png)

## Step 3: Create your Homework 0 folder

GitHub has no "new folder" button. You make a folder by typing its name and a slash in front of a file name.

1. On your repository page, click **Add file**, then **Create new file**.

   ![The Add file menu with Create new file circled](images/step3-add-file.png)

2. In the file name box, type exactly:

   ```text
   hw0-hello-github/README.md
   ```

   When you type the `/`, the first part turns into a folder.
3. Copy this into the large box below the file name:

   ```markdown
   # Homework 0: Hello GitHub

   **GitHub username:** your-username  
   **Course:** your course name  
   **Date:** today's date

   ## About this homework

   Explain what this homework is and what its goal was. Write it for someone who is not in this class.

   ## What I did

   1. List the steps you took, in order.
   2. Say what you made in each one.
   3. Add as many steps as you need.

   ## Files in this folder

   - `screenshot.png`: say what it shows

   ## Results

   Describe what you ended up with.

   Your screenshot will go here in Step 6.
   ```

4. Your page should look like this. Check the folder name, then click **Commit changes...**.

   ![The new file page with the folder name hw0-hello-github and the Commit changes button circled](images/step3-new-file.png)

5. Choose **Commit directly to the `main` branch**, then click **Commit changes**.

   ![The commit window with Commit directly to the main branch selected](images/step3-commit.png)

**You should see:** a folder named `hw0-hello-github` with `README.md` inside it.

![The hw0-hello-github folder with README.md inside it](images/step3-result.png)

## Step 4: Fill in your README

1. Open the `hw0-hello-github` folder. Your README shows below the list of files.
2. Click the **pencil** icon at the upper right of the README to edit it.

   ![The pencil icon circled at the upper right of the README](images/step4-pencil.png)

3. Replace the placeholder text with real information about your work. Check it against the four questions in [What makes a README useful](#what-makes-a-readme-useful). Keep the `#` signs, because they make the headings. Leave the Results section for Step 6.
4. Click **Preview** to see how the page will look.

   ![A filled-in README in the editor with the Preview tab circled](images/step4-edit.png)

5. Click **Commit changes...** and commit directly to `main`.

**You should see:** your writing on the page, with large headings and no `#` signs showing.

## Step 5: Upload a file

1. Take a screenshot of your repository page.
2. On your computer, rename it to `screenshot.png`. Use lowercase letters and no spaces.
3. On GitHub, open the `hw0-hello-github` folder. **Check that you are inside the folder before you continue.**
4. Click **Add file**, then **Upload files**.

   ![The hw0-hello-github folder with its name, Add file and Upload files circled](images/step5-add-file.png)

5. Drag `screenshot.png` onto the page and wait for it to finish uploading.
6. Choose **Commit directly to the `main` branch**, then click **Commit changes**.

   ![The upload page with screenshot.png listed and Commit changes circled](images/step5-upload.png)

7. GitHub takes you back to the main page of your repository. Open the `hw0-hello-github` folder again.

**You should see:** two files in your folder, `README.md` and `screenshot.png`.

## Step 6: Show the image in your README

1. In your `hw0-hello-github` folder, click the **pencil** icon on the README.
2. Under **Results**, replace the placeholder line with:

   ```markdown
   ![My repository page](screenshot.png)
   ```

   The name in parentheses must match your file name exactly, including capital letters. Keep a blank line above and below it.

   ![The image line under the Results heading, circled](images/step6-image-line.png)

3. Commit directly to `main`.

**You should see:** your screenshot on the page, not a broken image icon.

## Step 7: Write your repository's front page

The `README.md` at the top of your repository is its front page. Right now it only says `ai-ml-homework`, which tells a visitor nothing. Employers may look here first, so make it useful.

1. Click `ai-ml-homework` at the top of the page to go to the main page of your repository.
2. Click the **pencil** icon on the README.
3. Delete what is there, copy this in and replace the placeholder text:

   ```markdown
   # AI and Machine Learning Homework

   This repository holds my homework for (course name) at (school), (semester). Explain in two or three sentences what the course covers and what kind of work a visitor will find here.

   ## Homework

   | Homework | What it is about | Tools used |
   | --- | --- | --- |
   | [Homework 0: Hello GitHub](hw0-hello-github/) | Say what you did and what you made | GitHub |

   ## How this repository is organized

   - Each homework has its own folder, named with its number and topic.
   - Open a folder to read its README, which explains the work, lists the files and shows the results.
   ```

4. Click **Preview** to check the page, then commit directly to `main`.
5. Click the Homework 0 link in your table to make sure it opens your folder.

**You should see:** a front page that explains your repository and links to Homework 0.

![A finished front page that describes the repository and has a table linking to Homework 0](images/step7-front-page.png)

## Step 8: Test your link

1. Open your `hw0-hello-github` folder on GitHub.
2. Copy the address from the browser's address bar. It should look like this:

   ```text
   https://github.com/your-username/ai-ml-homework/tree/main/hw0-hello-github
   ```

3. Open a private or incognito window and paste the address. This shows you what your instructor will see.

**You should see:** your folder and your finished README, without signing in. If you see a 404 page, go to [If something goes wrong](#if-something-goes-wrong).

A finished folder looks like this. In a private window, the top of the page shows a **Sign in** button instead of a profile picture.

![A finished Homework 0 folder with README.md, screenshot.png and a README that explains the work](images/step8-folder.png)

## Step 9: Submit it

Paste the folder link from Step 8 into the Homework 0 assignment in your course site and submit it.

**You should see:** a confirmation from your course site that the link was submitted.

## For every homework after this

You already have a repository, so don't create another one. For each homework:

1. In `ai-ml-homework`, click **Add file**, then **Create new file**.
2. Type the folder name from the table below, then `/README.md`. Add the homework's headings and commit to `main`.
3. Open the new folder and upload your files into it.
4. Fill in the README, show your images and commit to `main`.
5. Add a row for the homework to the table on your repository's front page.
6. Test the folder link in a private window, then submit that link.

| Homework | Folder name |
| --- | --- |
| Homework 0: Hello GitHub | `hw0-hello-github` |
| [Homework 1: Prompt Engineering](../Homework%201%20Prompt%20Engineering/) | `hw1-prompt-engineering` |
| [Homework 2: Logistic Regression](../Homework%202%20Logistic%20Regression/) | `hw2-logistic-regression` |
| [Homework 3: Computer Vision](../Homework%203%20Computer%20Vision/) | `hw3-computer-vision` |
| [Homework 4: Voice Agents](../Homework%204%20Voice%20Agents/) | `hw4-voice-agents` |

By the end of the course, your repository will look like this:

```text
ai-ml-homework/
├── README.md                 (your front page)
├── hw0-hello-github/
│   ├── README.md
│   └── screenshot.png
├── hw1-prompt-engineering/
│   ├── README.md
│   └── (your files)
├── hw2-logistic-regression/
├── hw3-computer-vision/
└── hw4-voice-agents/
```

## Submission checklist

Check these every time, before you submit:

- [ ] My work is in the correct folder, spelled exactly as the homework says.
- [ ] The folder has a file named `README.md`, and every section is filled in.
- [ ] Someone outside this class could read my README and understand what I did and what I found.
- [ ] Every file the homework asks for is inside the folder.
- [ ] My images show up on the page.
- [ ] My repository's front page has a row for this homework, and its link works.
- [ ] The folder link opens in a private window.
- [ ] I submitted the link to the folder, not to my profile or the whole repository.

## If something goes wrong

| What you see | How to fix it |
| --- | --- |
| The link shows a 404 page in a private window | Your repository is probably private. Open the repository, click **Settings**, scroll to the **Danger Zone** and change the visibility to public. If it is already public, copy the link again from the folder page. |
| My file is outside the folder | Open the folder first, then upload the file again. Then open the misplaced copy and delete it from its menu. |
| My change disappeared | You may have saved it to a new branch. Use the branch menu above the file list to find it. Switch back to `main`, make the change again and choose to commit directly to `main`. |
| My image is broken | Check that the image is in the same folder as the README and that the names match exactly, including capital letters and `.png` or `.jpg`. |
| My README doesn't appear below the files | The file must be named `README.md`. A Word document or a file named `README.md.docx` won't work. |
| My headings show `#` signs | Put a space after the `#`, as in `## Results`, and leave a blank line above it. |
| My file won't upload | Files uploaded in the browser can be up to 25 MB each. Ask your instructor if yours is larger. |
| I uploaded a zip file | Unzip it on your computer, then upload the files inside it. GitHub won't unzip it for you. |

Still stuck? Email your instructor the link to your repository and a screenshot of what you see.
