.PHONY: build release

build:
	yarn build

# Opens a release pull request that bumps the version. Merging it stages the release on npm
# for a maintainer to approve, see .github/workflows/npm-release.yml.
# BUMP is patch, minor, major or prerelease.
BUMP ?= patch
release:
	gh workflow run prepare-npm-release.yml -f package=framer-plugin-tools -f bump=$(BUMP)
