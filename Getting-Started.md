Welcome to the ophthalmic-ao-handbook wiki!

## Setting up your environment

1. Create a <a href="https://github.com/" target="_blank">GitHub account</a> if you don't already have one.
1. Download and install [git](https://git-scm.com/downloads). Ensure it has been installed by running in a command prompt, `git --version`
1. Install [GitHub Desktop](https://desktop.github.com/).
1. _Recommended_: Install [Visual Studio Code](https://code.visualstudio.com/) which will be used as a text editor.

### Contributing

1. Click the **Fork** button at the top of the page of the repository. A copy of the repo will be cloned into your github account.

1. Go to the forked repository in your account. 

1. Click **Settings** and at the bottom of the page, in the GitHub Pages section, enable github pages and choose the branch `gh-pages-development` as the source to be published.

1. You should now be able to view the project at https://[your-username].github.io/ophthalmic-ao-handbook/.

1. To work on the project, you will need to clone the repo to your computer. Go to the forked repo in your account then click **Code** then **Open with GitHub Desktop**. 

1. GitHub Desktop may ask how you are planning to use the fork. Select "To contribute to the parent project".

1. In GitHub Desktop, check out the `gh-pages-development` branch. 

1. Open Visual Studio Code and under the **Start** section, click **Open folder...**. Open the folder that contains the repo you just cloned. 

1. Modify the project files.

1. Save your changes.

1. Go to GitHub Desktop to see all the changes you've made.

1. In GitHub Desktop, commit your changes to the `gh-pages-development` branch by entering a summary title and description of the changes at the bottom left of the application window. Press the **Commit to gh-pages-development** button.

1. In GitHub Desktop, push your local commits to your github.com account by clicking **Push origin** at the top of the application window. 

1. Once the changes have been pushed to your github.com account you can view them at https://[your-username].github.io/ophthalmic-ao-handbook/.

1. When you're ready to merge the changes from your forked repository back to Alf's repository, click **Create Pull Request** in GitHub Desktop, or go to the repository in your account at github.com and navigate to Pull Requests.

1. Open a pull request that merges your repository into Alf's repository. Make sure the `gh-pages-development` branches are selected for comparison.

1. Once the pull request has been reviewed and approved, your changes will be published to the site.

### Syncing your fork

If your forked copy of the repository becomes outdated, you can sync your local copy with the current "upstream" version by using git in the command line.

1. Open a command prompt in the directory where the forked repository is saved.
1. Verify that you are connected to the "upstream" repository
```
$ git remote -v
origin  https://github.com/emilyrr-stanford/ophthalmic-ao-handbook-forked.git (fetch)
origin  https://github.com/emilyrr-stanford/ophthalmic-ao-handbook-forked.git (push)
upstream        https://github.com/adubra/handbook-ophthalmic-ao.git (fetch)
upstream        https://github.com/adubra/handbook-ophthalmic-ao.git (push)

$ git fetch upstream
# Grab the remotes upstream branches

$ git checkout gh-pages-development
Already on 'gh-pages-development'
Your branch is up to date with 'origin/gh-pages-development'

$ git merge upstream/gh-pages-development
Updating 9499551..a9d89a6
Fast-forward
 404.html                                           |   1 +
 CNAME                                              |   1 +
 Gemfile.lock                                       | 197 +++++++-
 README.md
```
3. Push the changes that were copied to your local repo to your forked repo on github.com. You can do this from GitHub Desktop or from the command line `git push origin`.

Your local copy of the repository should now match the current upstream version.

### Creating a Post

1. Each chapter of the handbook is saved as a markdown (.md) file in the **_posts** folder. To add a new chapter, create a markdown file in the **_posts** folder and name the file using the following format 
```
YEAR-MONTH-DAY-title.md
```
2. Every markdown file starts with a set of variables, called 'front matter', that define attributes about the post. Use the template front matter below to get started. The permalink identifies the post and must be unique throughout the entire site. 
```
---
layout: post
title: Introduction
author: Alfredo Dubra
permalink: /introduction
---
Write your content here.
```

3. To add your post to the table of contents, make note of the `permalink` in the markdown file and add it as an entry in the table of contents yaml file, found at **_data** -> **toc.yml**.

4. Ensure the author of the chapter is typed exactly to match the title field in the corresponding contributor markdown file, found in the **_contributors** folder.


### Testing Locally with Jekyll

To view your changes in real-time as they would appear on the website, you must install Jekyll on your local machine. Jekyll is a static site generator that takes Markdown and HTML files and creates a complete static website.

1. Install Ruby with development kit. https://www.ruby-lang.org/en/documentation/installation/. Just in case, run the executable file as an administrator. Follow the installation instructions with the default options. Open a command window and type `ruby -v` to make sure that the installation was successful.

1. Install Bundler by running `gem install bundler` in a command window. https://bundler.io/

1. In the root directory of the repository, open a cmd prompt and run `bundle update` in a command window

1. Build the site by running the command `bundle exec jekyll serve` from the repository root folder in your computer (e.g., D:\ophthalmic-ao-handbook)
```
C:\Users\cube\Documents\GitHub\ophthalmic-ao-handbook-forked>bundle exec jekyll serve
Configuration file: C:/Users/cube/Documents/GitHub/ophthalmic-ao-handbook-forked/_config.yml
            Source: C:/Users/cube/Documents/GitHub/ophthalmic-ao-handbook-forked
       Destination: C:/Users/cube/Documents/GitHub/ophthalmic-ao-handbook-forked/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
       Jekyll Feed: Generating feed for posts
                    done in 1.05 seconds.
 Auto-regeneration: enabled for 'C:/Users/cube/Documents/GitHub/ophthalmic-ao-handbook-forked'
    Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
```

1. To preview your site, navigate to the "server address", e.g. http://127.0.0.1:4000

1. To move your local changes to your live site, commit and push the changes.


### Script to run the local web server
If you've already set up bundler and ruby (see Testing Locally with Jekyll) then you can quickly run the web server by by double clicking the `start_web_server.bat` file in the root directory. This bat file simply runs the command `bundle update` then `bundle exec jekyll serve`. It then opens your default browser and navigates to http://127.0.0.1:4000. Refresh the page to load the web site.



### Notes to self about setup for editing and viewing in local computer
- Download and install git. Ensure it has been installed by running in a command prompt, `git --version`
- Create github account (free).
- See section on forking to create your own copy of the repository in your github account.
- When you want to publish your contributions to the handbook, you must create a pull request (in which YOU push the changes and the editors PULL your changes).
- Install Microsoft Visual Studio Code. Any text/code editor could be used. This one was chosen because it displays the folder structure and content in the same window, facilitating file access.
- Install the github desktop application. Creates a local copy of the repository so that you can edit locally before publishing.
- See testing locally with Jeckyll