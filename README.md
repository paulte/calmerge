# calmerge

[![Lint](https://github.com/paulte/calmerge/actions/workflows/lint.yml/badge.svg)](https://github.com/paulte/calmerge/actions/workflows/lint.yml)
[![CI](https://github.com/paulte/calmerge/actions/workflows/test.yml/badge.svg)](https://github.com/paulte/calmerge/actions/workflows/test.yml)
[![Coverage](https://codecov.io/gh/paulte/calmerge/branch/main/graph/badge.svg)](https://codecov.io/gh/paulte/calmerge)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/paulte/calmerge/badge)](https://securityscorecards.dev/viewer/?uri=github.com/paulte/calmerge)
![Python](https://img.shields.io/badge/python-3.14-blue.svg)
[![License](https://img.shields.io/github/license/paulte/calmerge)](LICENSE)

`calmerge` downloads multiple iCalendar (ICS) feeds, optionally applies configurable exclusion rules, merges them into a single calendar, and writes the result as a new ICS file to be shared via a web server / CDN etc

When multiple source calendars contain the same event (matching UID), `calmerge` combines them into a single calendar entry rather than outputting duplicates. Calendar prefixes from all matching sources are combined into the event summary, for example:

PersonAlice/PersonBob: Shared event

This allows the merged calendar to show that an event applies to multiple people or groups without relying on calendar applications to handle duplicate events.

The project is structured as follows:

- **This repository** https://github.com/paulte/calmerge/ contains the reusable application. You will not need to reference or clone this repo
- **Your repository** cloned from https://github.com/paulte/calmerge.exampleprivaterepo. Your repo contains your private configuration of the calendars to merge along with the final merged ics output file.

The public example’s workflow is scheduled weekly, but it does not publish a live calendar. The build runs only after a clone supplies its own `calendars.yaml`. For your private configuration repository, set the rebuild schedule after cloning. A six-hour refresh is a good starting point; adjust it to how fresh you need the merged feed to be. Builds update `calendars/merged.ics` only when calendar events change, not when only retrieval timestamps change.

______________________________________________________________________

# Installation

This setup assumes you have already setup ssh key based auth for your github account.

- Create a private repo within your github account. For example, `calmerge.config`
- Set visibility Private and do not initialise the repo with any files.
- You will end up with a repo name such as `git@github.com:yourgithubaccount/calmerge.config.git`

Set your `GITHUBACCOUNT` variable, clone the example config and then push back to your private repo:

```bash
export GITHUBACCOUNT="yourgithubaccount"
git clone https://github.com/paulte/calmerge.exampleprivaterepo.git calmerge.config
cd calmerge.config
git remote set-url origin git@github.com:${GITHUBACCOUNT}/calmerge.config
git push
```

In your private clone, edit `on.schedule` in `.github/workflows/build.yaml`. For a six-hour refresh, use `cron: '0 */6 * * *'` (UTC). Stage that workflow change along with your calendar configuration below.

Copy the example calendar to the main configuration, update to include the ics URLs you wish to merge and then push back to github:

```bash
cp calendars.example.yaml calendars.yaml
# edit calendars.yaml to include the various calendars you wish to merge
git add calendars.yaml .github/workflows/build.yaml
pre-commit init
make check
git commit -m"initial configuration"
git push
```

Note, when doing the `git commit`, pre-commit will validate the config file before allowing a remote push

Once the changes have been pushed, a GitHub action will automatically trigger to download all calendars, merge and create a `calendars/merged.ics` file within your repo. Navigate to your calmerge.config repository on GitHub, click on Actions and you should see a recently executed green workflow.

Once your config repository is working, choose a mechanism to publicly present the calendar under an obfuscated name.

A Cloudflare example follows:

- Create a free Cloudflare account and login
- Under works and pages, select Create application
- Click on "Looking to deploy pages? Get Started"
- Import an existing Git repository
- Authenticate and select your GitHub account and repository
- Select your calmerge.config repository
- Enter the following under Build command, replacing with your own random GUID:
  `mkdir -p public/ac1f7e02-b0df-4596-9ebb-259c8c775412 && cp calendars/merged.ics public/ac1f7e02-b0df-4596-9ebb-259c8c775412/events.ics`
- Once the build has complete, there will be a "You can preview your project at...
- Click on this link and append the `public/ac1f7e02-b0df-4596-9ebb-259c8c775412/events.ics` path.
- Your browser should download the merged ics file.
- Copy this URL and subscribe in your calendar apps, for example `https://calmerge-config.pages.dev/public/ac1f7e02-b0df-4596-9ebb-259c8c775412/events.ics`

At this point, your configuration is complete. As one last check, perform a dummy repository change such as changing the prefix for a calendar within `calendar.yaml`.
- Check GitHub actions - you should notice a recently executed workflow running to green and notice an updated `calendars/merged.ics` file in the repo
- Check Cloudflare. You should notice the git commit being absorbed and the merged.ics calendar being published

## Ongoing calendar change.

Pushing a new config will generate a new `calendar/merged.ics` via github actions, as will any change detected in subscribed
calendars. As such, it will be common for the github repo to be ahead of your local copy so the local editing workflow for your config repo is likely to be

```bash
git pull --rebase
# edit calendars.yaml
git add calendars.yaml
make check
git commit -m"added another calendar for XX"
git push
```

# Developing code for calmerge

Use the repository's `Makefile` as the supported development workflow. Contributors should run the standard `make` targets locally, and the GitHub Actions workflow uses the same validation path so local and CI behavior stay aligned.

```bash
git clone https://github.com/paulte/calmerge.git
cd calmerge
python3 -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -r requirements-dev.txt
pip install -e .
pre-commit install
```

Optional development tooling:

```bash
brew install actionlint
```

Common commands:

```bash
make format
make lint
make test
make check
```

Suggested workflow:

1. Run `make format` to apply auto-formatting and safe lint fixes.
1. Run `make lint` to validate style, YAML, and GitHub workflow syntax.
1. Run `make test` for the standard developer pytest run.
1. Run `make check` before opening a pull request or committing changes. This performs formatting checks, lint checks, and then runs `make test`.

Optional local utilities:

```bash
make coverage
make pre-commit
make clean
make distclean
```

Use `make coverage` when you want the coverage report and fail-under threshold enforced. Use `make pre-commit`, `make clean`, and `make distclean` for repository hygiene and commit preparation.

A `git commit` will automatically run `pre-commit` to validate *changed* code before allowing a remote push, whereas `make pre-commit` runs the same checks against all files in the repository.

______________________________________________________________________

# Configuration

By default, `calmerge` reads its configuration from:

```text
calendars.yaml
```

You can specify a different file:

```bash
calmerge --config my-calendars.yaml
```

An example configuration is included within the example config repository: https://github.com/paulte/calmerge.exampleprivaterepo/blob/main/calendars.example.yaml

## Exclusions

Calendar events can optionally be excluded during the merge process using configurable rules.

Exclusion rules support regular expression matching against calendar and event attributes. Multiple conditions within a rule are combined using AND logic, and multiple rules are combined using OR logic.

See https://github.com/paulte/calmerge.exampleprivaterepo/blob/main/calendars.example.yaml for examples of how to exclude events

______________________________________________________________________

# Running

Generate the merged calendar:

```bash
calmerge
```

Or specify a configuration file:

```bash
calmerge --config calendars.yaml
```

The merged calendar is written to:

```text
calendars/merged.ics
```
