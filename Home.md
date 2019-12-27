Welcome to MarkUs
=================

MarkUs is a web application for the submission and grading of student programming assignments. The primary purpose of MarkUs is to provide TAs with simple tools that will help them to give high quality feedback to students. MarkUs also provides a straight-forward interface for students to submit their work, form groups, and receive feedback. The administrative interface allows instructors to manage groups, organize the grading, and release grades to students.

Since 2008, more than 120 undergraduate students have participated in the development of MarkUs; some as full-time summer interns, but most working part time on MarkUs as a project course. The fact that we have have uncovered so few major bugs, and that MarkUs has been so well-received by instructors is a testament to the high quality work of these students. MarkUs is used in more than a dozen courses at the University of Toronto, in several courses at the University of Waterloo, and at École Centrale Nantes (in French).

MarkUs is written using Ruby on Rails, and supports both Git and Subversion to store the student submissions. 

## Resources for Users

This wiki hosts some (work in progress) user documentation for MarkUs; the [Instructor Guide](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Homepage) is most complete, but you can see individual pages in the sidebar or at the [Wiki Page Index](https://github.com/MarkUsProject/Markus/wiki/_pages).

Please feel free to report issues and suggest new features on our [GitHub issues page](../../issues).

## Resources for Developers

If you are interested in contributing to MarkUs, there is lots of information below to help you get set up. Please help us keep this documentation up to date!

### Getting started

Our new recommended developer setup for MarkUs uses Docker to run an image for Markus. Please visit [[Developers: Setting Up Your Environment with Docker]] for setup instructions.

Our previous alternative was to use Vagrant to run a virtual machine. Please visit [[Developers: Setting Up Your Environment with Vagrant]] for setup instructions.

It is also possible to run MarkUs locally on OSX and Linux, but you'll have to do it manually. You can check out our [installation script](../blob/master/script/install-markus.sh) to use as a guide.

### Helpful Resources

- [Rails Guides](https://guides.rubyonrails.org/)
- <https://apidock.com/rails>
- <https://api.rubyonrails.org/>
- [Debugging using `byebug`](https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-byebug-gem)
- [RDoc markup specification](https://docs.seattlerb.org/rdoc/RDoc/Markup.html#documentation) (**Please document your code using these specs**)
- [Basic Guidelines for MarkUs Development](DeveloperGuidelines) (**IMPORTANT!**)
- [MarkUs and Git](GitHowTo)
- [GitHub's Git Handbook](https://guides.github.com/introduction/git-handbook/)

### Maintainers: Issuing a Release

If you are a maintainer of this project, please consult [[Maintainers: Release Instructions]] when preparing a new release.

## Running MarkUs in production

For information about running MarkUs in production, please check out [Installation Instructions (Production) [WIP]](https://github.com/MarkUsProject/Markus/wiki/Installation-Instructions-(Production)-%5BWIP%5D).
