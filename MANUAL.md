# Manual: working on this repository by hand

The whole site is one file, `index.html`. When a change reaches `main`, the live site updates in a few
minutes: <https://the-odyssey-21.github.io/Odah-portfolio/>.

**This repository is public.** Do not put a phone number, home address or client secrets here.

## The changes you will make most

Open `index.html`, click the pencil, and use Ctrl+F (Cmd+F on a Mac) to find the text. Change only the words
between the tags, such as the words in `<h3>these words</h3>`.

| To | Do this |
| --- | --- |
| Change any words | Search for the words you see on the site |
| Add a small project | Under `More work`, copy a whole line from `<li>` to `</li>` and change the words |
| Add a main project | Under `Selected work`, copy a whole line from `<article class="card">` to `</article>` |
| Add a job | Under `Experience`, copy a whole `<div class="job">` line and put the newest first |
| Add a skill | Under `From raw data to an answer`, copy one `<li>` inside the right step |

**Replace the CV:** export the new one as PDF, without your phone number, and name it exactly
`Mark_Odah_CV.pdf`. On the repository page click **Add file**, then **Upload files**, and drop it in. The same
name replaces the old one.

List only work you did and can explain. Dates and titles should match your CV and LinkedIn.

## Five words to know

- **Repository**: the project's folder on GitHub, with its full history.
- **Branch**: your own copy to work in. `main` is the real one.
- **Commit**: a saved step, with a message saying what changed.
- **Pull request**: asks to put your branch into `main`, and shows exactly what will change.
- **Merge**: puts it into `main`.

## Change one file on the website

Nothing to install. Good for text, lists and small fixes.

1. Open <https://github.com/the-odyssey-21/Odah-portfolio> and click the file.
2. Click the **pencil** (Edit this file) at the top right of the file.
3. Make your change.
4. Click **Commit changes...** and write what you changed, such as `Add hiddendeps to my projects`.
5. Choose **Create a new branch for this commit and start a pull request**. Name the branch
   something short, such as `add-hiddendeps`.
6. Click **Propose changes**. Write what you changed, why, and how you checked it. Click
   **Create pull request**.
7. Open the **Files changed** tab and read every line. Red was removed, green was added.
8. This repository has no automatic checks, so look at your change carefully yourself.
9. Click **Merge pull request**, then **Confirm merge**, then **Delete branch**.

To change more before merging, open the **Code** tab, pick your branch from the branch menu
(it says `main`), edit there and commit to that same branch. The pull request updates itself.

## See it before you merge

1. On the pull request, open **Files changed**, click **...** beside `index.html`, then **View file**.
2. Click the download button and open the downloaded file in your browser.
3. Make the window narrow, like a phone. Check that nothing is cut off, and try the buttons.

The CV button only works on the live site or when the PDF is in the same folder.

## When something goes wrong

**"This branch has conflicts".** The same lines changed in two places. Click **Resolve conflicts**.
Keep the text you want, delete the lines starting with `<<<<<<<`, `=======` and `>>>>>>>`, then click
**Mark as resolved** and **Commit merge**.

**I merged something bad.** Open the merged pull request (**Pull requests**, then **Closed**), click
**Revert**, then create and merge the new pull request. Nothing is lost.

**I made a mess before committing.** `git restore FILE` puts one file back as it was. This deletes your
unsaved edits to it.

**The live site did not change.** Wait five minutes, then reload with Ctrl+Shift+R (Cmd+Shift+R on a Mac).
If it is still old, open **Actions** and see whether "pages build and deployment" is red.

**The page looks broken.** A tag was probably deleted. Every `<li>`, `<div>` or `<article>` needs its
closing `</li>`, `</div>` or `</article>`. Compare with the line above it.

**I am stuck.** Try these in order:

1. Read the last lines of the error slowly. They usually name the file and line.
2. Search the repository for the words in the error or on the screen (search box at the top of GitHub).
3. Look at **Pull requests**, then **Closed**: past changes show how similar things were done, and why.
4. Copy the error, without private details, into a web search, or read the tool's official help.
5. Undo, and try a smaller change.

## Habits that keep it safe

- One small change in each pull request.
- Read every changed line before merging.
- Never put a password, key or token in a file.
- After merging, look at the real result on your phone too.
