### Software to install

* [ruby](http://rubyinstaller.org/): this lets you install asciidoctor and asciidoctor-pdf
* [asciidoctor](http://asciidoctor.org/docs/install-toolchain/) : to generate the HTML with a ToC (see "Install Using gem")
* [asciidoctor-pdf](http://asciidoctor.org/docs/convert-asciidoc-to-pdf/) : to generate the PDF with a ToC
* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) : used by AsciiDocFX
* [AsciiDocFX](http://asciidocfx.com/#truehow-to-install-asciidocfx) : for real-time rendering (optional if you just want to do this in a text editor, but the starting template is pretty handy)
* plain text editor of your choice for when AsciiDocFX is just too much; notepad++, [brackets](http://brackets.io/), vim, even notepad will do.
* [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) : this is so you can hook up to a repository on GitHub to collaborate and share code, or just to have a copy safely in the cloud. With versions. If you want or need to avoid the command-line, use Git for Desktop instead.
* [Git for Desktop](https://desktop.github.com/) : optional, if you don't like command-line git it's pretty handy
* an account on [GitHub](http://www.github.com/), and a repo on GitHub, for collaborating/backing up your work. Educational organization can get private repo's if you don't want the work to be public until you are ready.

### Next steps

* make a new, empty-except-for-a-README repo on github. private if you want. Invite your collaborators to join it.
* [clone that repo onto your local machine](https://help.github.com/articles/cloning-a-repository/) : do this with a git clone or GfD so that the remote repo is now known as "origin" on your machine.
* teach your local repo about file types you don't want in GitHub such as .xml, .pdf, and .html files (generated files) [using .gitignore](https://help.github.com/articles/ignoring-files/). You can modify this file as you find more files you don't want copied to the master. It makes add/commit/push cycles easier.
* start making your book, using the location that you cloned the repo to on your machine (AsciiDocFX doesn't know anything about Git, and vice-versa). The template book in AsciiDocFX is actually a very good example to start from, it does a bit of everything in each of its chapters. There's also a cheatsheet built into the menu choices, and google is pretty useful too for figuring out how to do XYZ in AsciiDoc.
* When you are ready to share your work, issue these command line commands in a git bash/git cmd window:

<pre>
    cd path-to-root-of-your-local-copy-of-your-repo
    # see what files are listed; you may choose to edit .gitignore to make some go away; 
    # repeat git status until you like what you see listed
    git status
    # add all the files listed (if you only want some, 
    # you can list them explicitly instead of using . for all)
    git add . 
    # now "commit" the change to the local repo, to stage it for github
    git commit -m "reason for the commit (changes since last commit, briefly)"
    # now push them to github
    git push origin master
    # if that failed due to someone else committing to github, then you need to do this:
    git pull origin master
    # and you may have merges to resolve should this happen. the git pull will tell you
    # and git status may also tell you
</pre>

* Note that in Git for Desktop, it would be ready to go, but it will commit all added files, so you may need to create the .gitignore directly in the directory to have Git for Desktop list only the files you want committed. They have good [user documentation](https://help.github.com/desktop/guides/) and you may find what you need in the on-screen menus and tools. You don't edit files from within GfD, you use GfD to coordinate with GitHub. AsciiDocFX or a plain text editor are used to edit your files.

* For help with merging two peoples' changes see [git-merge](https://git-scm.com/docs/git-merge) on what merge conflicts look like; typically you can find and edit the file to make the appropriate merge of overlapping changes.

If you want to read more about working with your central github repo, see [Working With Remotes @git.com](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)

