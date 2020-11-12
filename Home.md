Welcome to the ophthalmic-ao-handbook wiki!

### Contributing

1. Click the **Fork** button at the top of the page of the repository. A copy of the repo will be cloned into your github account.

2. Go to the forked repository in your account. Click **Settings** and at the bottom of the page, in the GitHub Pages section, enable github pages and choose the branch `gh_pages_development` as the source to be published. 
You should now be able to view the project at https://[your-username].github.io/ophthalmic-ao-handbook/.

3. To work on the project, you will need to clone the repo to your computer. Go to the forked repo in your account then click **Code** then **Open with GitHub Desktop**.

4. GitHub Desktop may ask how you are planning to use the fork. Select "To contribute to the parent project".

5. In GitHub Desktop, check out the `gh_pages_development` branch. In your local file system, modify the project using your preferred code editor. 

6. Commit your changes to the `gh_pages_development` branch.

7. Push your local commits to your github.com account by clicking **Push origin** in GitHub Desktop. 

8. Once the changes have been pushed to your github.com account you can view them at https://[your-username].github.io/ophthalmic-ao-handbook/.

9. When you're ready to merge the changes from your forked repository back to Alf's repository, click **Create Pull Request** in GitHub Desktop, or go to adubra/ophthalmic-ao-handbook and navigate to Pull Requests.

10. Open a pull request that merges your repository into alf's repository. Make sure the `gh-pages-development` branches are selected for comparison.

11. Once the pull request has been reviewed and approved, your changes will be published to the site.


### Testing Locally with Jekyll

To view your changes in real-time as they would appear on the website, you must install Jekyll on your local machine. Jekyll is a static site generator that takes Markdown and HTML files and creates a complete static website. Jekyll supports Markdown and Liquid, a templating language that loads dynamic content on your site.

1. Install Ruby. https://www.ruby-lang.org/en/documentation/installation/

2. Install Bundler. https://bundler.io/

3. Open a cmd prompt and run `gem install jekyll -v 3.9.0`. Install version 3.9.0 of Jekyll which is the [version](https://pages.github.com/versions/) GitHub Pages depends upon.

3. Go to the root directory of the repository on your local machine. Open a cmd prompt and run `bundle exec jekyll new . ` to create a jekyll site in the current directory. Or, if you don't have Bundler installed, run `jekyll new .`

4. Open the Gemfile that was created and follow the instructions in the file to comment out the line `gem "jekyll"` at the start of the file. Uncomment the line `gem "github-pages", group: :jekyll_plugins`. 

5. Save and close the gemfile.

6. Build the site by running the command `bundle exec jekyll serve` in a cmd prompt at the root of your directory.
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
    Server address: http://127.0.0.1:4000/ophthalmic-ao-handbook/
  Server running... press ctrl-c to stop.
```

6. To preview your site, navigate to the server address, e.g. http://127.0.0.1:4000/ophthalmic-ao-handbook/.

7. To move your local changes to your live site, commit and push the changes.