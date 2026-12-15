# Contributing

Thank you for considering to help out with the source code! We welcome 
contributions from anyone on the internet, and are grateful for even the 
smallest of fixes!

If you'd like to contribute to go-ethereum, please fork, fix, commit and send a 
pull request for the maintainers to review and merge into the main code base. If
you wish to submit more complex changes though, please check up with the core 
devs first on [our gitter channel](https://gitter.im/ethereum/go-ethereum) to 
ensure those changes are in line with the general philosophy of the project 
and/or get some early feedback which can make both your efforts much lighter as
well as our review and merge procedures quick and simple.

## Coding guidelines

Please make sure your contributions adhere to our coding guidelines:

 * Code must adhere to the official Go 
[formatting](https://golang.org/doc/effective_go.html#formatting) guidelines 
(i.e. uses [gofmt](https://golang.org/cmd/gofmt/)).
 * Code must be documented adhering to the official Go 
[commentary](https://golang.org/doc/effective_go.html#commentary) guidelines.
 * Pull requests need to be based on and opened against the `dev` branch.
 * Every pull request must have a description explaining what the change does
and why it is needed.

## Pull request title

Pull requests are squash merged, so the pull request title becomes the commit
message on `dev`. It is checked automatically by the `pr-validation` workflow
and must follow the format below:

```
type(scope): description
type: description
```

 * `type` is one of `fix`, `hotfix`, `feat`, `chore`, `docs`, `refactor`, `test`,
`ci`, `release`. Use `hotfix` for an urgent fix to a running network, and `fix`
for everything else.
 * `scope` is optional and names the package or component that changed, e.g.
`wbft`, `govstaking`, `trie`, `p2p`. Several names may be listed, separated by
commas.
 * `description` starts in lower case, has no trailing period, and should stay
under 50 characters.
 * When porting an upstream go-ethereum change, do not keep the upstream title
as it is. Rewrite it in the format above and reference the upstream pull
request at the end, e.g. `fix: resolve data races in wbft consensus core
(ethereum#30000)`.
 * Do not mark the title with `WIP`, `R4R` or `DO NOT MERGE`. Open a draft pull
request instead.

Examples:

```
fix(wbft): prevent drop of valid next-sequence messages
feat: implement EIP-7951 precompile for secp256r1
chore: upgrade Go runtime to 1.23.12
```

## Sign your work

Every commit must carry a `Signed-off-by:` line. By adding it you certify the
[Developer Certificate of Origin](https://developercertificate.org/), that is,
that you wrote the contribution yourself or otherwise have the right to submit
it under this project's license. The `dco` workflow rejects pull requests that
contain unsigned commits.

Set your name and email once:

```
git config user.name "Your Name"
git config user.email "you@example.com"
```

Then sign off each commit with `-s`:

```
git commit -s -m "fix(wbft): prevent drop of valid next-sequence messages"
```

To add the sign-off to commits you already made:

```
git commit --amend -s          # the most recent commit
git rebase --signoff dev       # every commit in the branch
```

## Changes to CI configuration

Pull requests from forks must not change anything under `.github/workflows/`,
`.github/actions/`, `.github/CODEOWNERS` or `.github/dependabot.yml`. The
`workflow-guard` workflow rejects them. Documentation such as this file is not
restricted. If you believe a change to CI is needed, please open an issue
describing it.

No pull request, from a fork or not, may add a self-hosted runner or the
`pull_request_target` trigger. Both run code from a contributor branch with
write access to this repository and its secrets.

## Files you add

A file that a reviewer cannot read is a file a reviewer cannot approve. A newly
added file must therefore not be:

 * a compiled or executable file (`.exe`, `.dll`, `.so`, `.dylib`, `.wasm`,
`.jar`, `.bin`, `.pyc` and similar). Add the source and let CI build it.
 * an archive (`.zip`, `.tar`, `.gz` and similar). The exception is a fuzzing
corpus under `tests/fuzzers/`.
 * larger than 1 MiB. Generate large test fixtures from code where possible, and
otherwise add them in their own pull request.

The rule applies only to files a pull request adds. Files of these kinds that
are already in the repository can still be modified, renamed or removed.

## Can I have feature X

Before you submit a feature request, please check and make sure that it isn't 
possible through some other means. The JavaScript-enabled console is a powerful 
feature in the right hands. Please check our 
[Geth documentation page](https://geth.ethereum.org/docs/) for more info
and help.

## Configuration, dependencies, and tests

Please see the [Developers' Guide](https://geth.ethereum.org/docs/developers/geth-developer/dev-guide)
for more details on configuring your environment, managing project dependencies
and testing procedures.
