# Publishing checklist (maintainer notes)

## 1. Put it on GitHub
1. Create a public repo named `feed-analysis-linkedin` under your account.
2. From this folder: `git init`, `git add .`, `git commit -m "Initial release"`, then add the remote and push to `main`.
3. Tag the release: `claude plugin tag --push` (creates `feed-analysis-linkedin--v1.0.0`).
4. Turn on Issues so people can report layout breakages.

## 2. Test the install the way a stranger will
```
claude plugin validate --strict --profile directory .
claude plugin marketplace add ./
claude plugin install feed-analysis-linkedin@dalecook-linkedin-tools
```
Start a session and run it on a profile with a short feed. Then do it again from the GitHub address, in a clean setup, before announcing.

## 3. Versions
`plugin.json` sets `version`. Bump it on every change, or `claude plugin update` tells users they are already up to date. Never rename the plugin after release, because installs are recorded by `name@marketplace`.

## 4. Anthropic's directory (optional, after it has had some use)
- Submit from the developer portal at https://claude.ai/directory/manage. A paid claude.ai plan is required.
- The portal runs a safety scan and a policy review that the local validator does not. Expect the LinkedIn terms issue (automated scrolling of a logged-in session) to be a question. The README and the skill both state it plainly.
- The plugin icon in `.claude-plugin/icon.png` becomes the listing icon the first time it is saved or submitted, and changing it later does not change the listing.
- The icon is a plain abstract image and uses no LinkedIn logo or branding. Keep it that way, and keep "LinkedIn" in the listing as a description of the target, not as a brand claim.

## 5. Before you announce
- Add a sample output under `examples/` from a profile whose owner has agreed to it (your own is the obvious one). Do not publish analyses of other people without asking.
- Re-read the README caveats. They are the part most likely to be quoted back at you.
