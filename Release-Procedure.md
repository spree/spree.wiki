This document intends to detail the full release procedure for Spree. Any missing steps or changes to the procedure should be updated here.

# Major/Minor Release:

1. All deprecations in the previous release (i.e. things marked with a deprecation warning) are now removable. Ensure that this has happened.
1. Check if TODOs can become TODONEs.
1. Anything that *should* be deprecated by the *next* release should be marked with a deprecation warning *now*. Nothing that people rely on should ever be removed in a patch or minor release *without* a deprecation warning.
1. ALL BUILDS ARE GREEN.
1. Update the Getting Started guide to specify correct version of Rails.
1. Update all CHANGELOG files.
1. Update README with correct branches + Rails versions.
1. Update version number in generation message in the following files:
   * `SPREE_VERSION`
   * `cmd/lib/spree_cmd/extension.rb`
   * `core/lib/spree/core/version.rb`
1. Ensure spree_auth_devise & spree_gateway references updated with new stable branch in:
   * `cmd/lib/spree_cmd/installer.rb`
   * `cmd/lib/spree_cmd/templates/extension/Gemfile` 
   * `lib/sandbox.sh`
1. Update `CONTRIBUTING.md` & `guides/content/developer/source/contributing.md` Release Policy section for latest stable branch.
1. git commit updates.
1. `bundle update; bundle exec rake gem:install`
1. `gem list spree` to verify all the components were built
1. Verify local build with new rails app: Run through a checkout and smoke test it. Click around.
  1. Generate a brand new Rails application, run `rails g spree:install` and vet that it's OK.
  1. Ditto, but run `spree install --auto-accept`.
1. Verify extensions can be generated (`spree extension <name>`)
1. Verify extensions can have dummy app's generated (`bundle exec rake test_app`)
1. Tag git repository
   * (for example: `git tag v2.0.1`)
1. Update version number in the following files for the next version.beta (2.0.2.beta):
   * `SPREE_VERSION`
   * `cmd/lib/spree_cmd/extension.rb`
   * `core/lib/spree/core/version.rb`
1. Ensure spree_auth_devise & spree_gateway references updated back to master branch in:
   * `cmd/lib/spree_cmd/installer.rb`
   * `cmd/lib/spree_cmd/templates/extension/Gemfile` 
   * `lib/sandbox.sh`
1. git commit updates -- DO NOT TAG.
1. Checkout the tag commit
   * `git checkout gitref`
1. `bundle exec rake gem:release`
1. Push tags to GitHub: `git push origin --tags`
1. Deploy new versions of the guides from latest relevant branches (i.e. 2-3-x, master, etc.)
1. Update #spree channel topic
1. Update extension registry
1. Add release to github https://github.com/spree/spree/releases

# Patch Release:

1. ALL BUILDS ARE GREEN.
1. Update README with correct branches + Rails versions.
1. Update version number in generation message in the following files:
   * `SPREE_VERSION`
   * `cmd/lib/spree_cmd/extension.rb`
   * `core/lib/spree/core/version.rb`
1. Git commit updates.
1. `bundle update; bundle exec rake gem:install`
1. `gem list spree` to verify all the components were built
1. Verify local build with new rails app: Run through a checkout and smoke test it. Click around.
  1. Generate a brand new Rails application, run `rails g spree:install` and vet that it's OK.
  1. Ditto, but run `spree install --auto-accept`.
1. Verify extensions can be generated (`spree extension <name>`)
1. Verify extensions can have dummy app's generated (`bundle exec rake test_app`)
1. Tag git repository
   * (for example: `git tag v2.0.1`)
1. Update version number in the following files for the next version.beta (2.0.2.beta):
   * `SPREE_VERSION`
   * `cmd/lib/spree_cmd/extension.rb`
   * `core/lib/spree/core/version.rb`
1. git commit updates -- DO NOT TAG.
1. Checkout the tag commit
   * `git checkout gitref`
1. `bundle exec rake gem:release`
1. Push tags to GitHub: `git push origin --tags`
1. Add release to github https://github.com/spree/spree/releases

## Smoke Testing Release

1. Add a product to the cart.
1. Run through the checkout with a check payment.
1. Repeat for a different product with a credit card payment.
1. Sign in to the admin backend and click through.