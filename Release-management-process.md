Need to release a version of Hyrax? Here is a checklist!

**Note:** These instructions use version 1.1.0 for illustrative purposes. Replace that with an appropriate version number.

1. Does the release require QA, usability testing, or an accessibility audit? Schedule that to happen before cutting the final release if needed. Work with the [Hyrax Product Owner](https://wiki.lyrasis.org/display/samvera/Hyrax+Maintenance+Working+Group) to set up quality assurance testing and accessibility audits.
1. If the release contains locale text changes, [update all available translations](https://github.com/samvera/hyrax/wiki/Translations-(internationalization)#update-translations) to ensure internationalization is consistent across languages.
1. Bump the version number in [version.rb](https://github.com/samvera/hyrax/blob/main/lib/hyrax/version.rb) to a [SemVer](http://semver.org/)-appropriate version; feel free to consult others (via Slack, samvera-tech, or a Samvera Tech call) if you're not sure what version to choose.
1. Modify these files to replace all instances of the past version with the new version: 
    1. [README](https://github.com/samvera/hyrax/blob/main/README.md)
    1. [install template](https://github.com/samvera/hyrax/blob/main/template.rb)
    1. [development guide](https://github.com/samvera/hyrax/blob/main/documentation/developing-your-hyrax-based-app.md) 
1. Change the tag for the installation template in the README from, e.g. (if bumping from 1.0.0 to 1.1.0), `rails new my_app -m https://raw.githubusercontent.com/samvera/hyrax/v1.0.0/template.rb` to `rails new my_app -m https://raw.githubusercontent.com/samvera/hyrax/v1.1.0/template.rb`.
1. Add, commit, and push the above changes directly to a branch (e.g. `prep-v1.1.0`) of the [upstream](https://github.com/samvera/hyrax) repository and create a "Prep v1.1.0" PR. 
1. While waiting for PR approval, create a [release in GitHub](https://github.com/samvera/hyrax/releases/new). 
    1. The release name and tag should be in the format `hyrax-vx.x.x` (e.g. `hyrax-v1.1.0`). (**Note:** The `hyrax-` prefix is needed to avoid conflicts with old sufia era tags.)
    1. The auto-generation tool will provide a list of the pull requests since the previous release organized according to any `notes-*` tags on the PRs. These can be edited as needed, or tags added to PRs in the "Other" section. Typically we remove the user specific @ mentions and the list of first time contributors to match the format of prior release notes.
1. Once the Prep PR is approved and merged, publish the release on GitHub.
1. Release the gem to rubygems.org via `rake release`. (See below if this doesn't work.)
1. Update the [Hyrax Feature Matrix](https://github.com/samvera/hyrax/wiki/Feature-matrix) to indicate features that have been added, removed, or moved to a different layer of the stack.
1. Send a release message to [samvera-tech](mailto:samvera-tech@googlegroups.com), [samvera-community](mailto:samvera-community@googlegroups.com), and [samvera-releases](mailto:samvera-releases@googlegroups.com) describing the changes (which you can copy from the GitHub release). (*This assumes you've already joined those three lists.* Do that first!) It may be helpful to base your message on [a prior example](https://groups.google.com/forum/#!topic/samvera-releases/SvQAhtIgpqA), which also contains some new text explicitly thanking contributors, which you can get from the changelog.
1. Send the release message to the #general channel on the Samvera Slack. Celebrate! 🎉

## Problems running the release task

If this is your first time pushing to [rubygems.org](https://rubygems.org/) for a Samvera gem:
1. Create an account at rubygems.org if you haven't already, or make note of your rubygems.org email address.
1. Make sure your rubygems.org account has [multi-factor authentication](https://guides.rubygems.org/setting-up-multifactor-authentication/) enabled.
1. Ask on Slack or samvera-tech about making you an owner of the gem on rubygems.org. (Your rubygems.org email address and GitHub username need to be added to [this script](https://github.com/samvera/hydra/blob/main/script/grant_revoke_gem_authority.rb#L19), and then someone who already has owner access needs to run that script.)
1. Ask on Slack or samvera-tech about adding you to the Admins team in the samvera GitHub organization.
1. If you have not yet, set up `~/.gem/credentials` according to [these instructions](https://rubygems.org/profile/edit).  

Then try again.

## Help

Ask the [Hyrax Tech Lead](https://samvera.atlassian.net/wiki/x/DQAQj) if you need help with, or have questions about, any of the steps in the release management process.
