This document will eventually detail the full release procedure for Spree.

1. All deprecations in the previous release (i.e. things marked with a deprecation warning) are now removable. Ensure that this has happened.
1. Anything that *should* be deprecated by the *next* release should be marked with a deprecation warning *now*. Nothing that people rely on should ever be removed in a patch or minor release *without* a deprecation warning.
1. ALL BUILDS ARE GREEN.
1. Update the Getting Started guide to specify correct version of Rails.
1. Update version number in generation message in the following files:
   * `SPREE_VERSION`
   * `cmd/lib/spree_cmd/extension.rb`
   * `core/lib/spree/core/version.rb`
1. Ensure spree_auth_devise is updated with a new stable branch if releasing a new minor version.
1. Point places in Spree reference spree_auth_devise to new stable branch.
1. Tag and deploy new versions of the guides