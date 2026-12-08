# Wispsy Development Profile v1

The profile pairs Evok 0.7.0, Evok Build 0.1.1 and Peaches 0.6.0 with a repository's existing independent checks. The reusable job provisions a Linux interpreter and installs Evok and Evok Build as published wheels. The consumer pins Peaches in its committed, interpreter-specific lock snapshot.

Call `wispsy/.github/.github/workflows/development-profile-v1.yml` at a reviewed commit SHA, passing the Python minor version used by the Linux lock. Run the caller on pull requests and pushes to its default branch. The workflow needs read access to repository contents.

The consumer's `scripts/check_native.sh` receives the Evok executable and an output directory. Its qualification should cover these steps.

1. Install from a clean checkout, replay the committed lock and verify the environment. Keep index dependencies index-backed and use explicit sources for local or workspace dependencies.
2. Run Peaches syntax and Wispsy Core v1 lint. Compare test identities and outcomes to the independent runner and check applicable line coverage.
3. Build a wheel and sdist and verify fresh installations outside the checkout. Record the lock and JSON evidence in the supplied directory.
4. Retain reference checks for unqualified platforms, test plugins, branch coverage and subprocess coverage where required.

Keep a separate lock for every supported target that needs different wheels or marker outcomes. When migrating a uv project, inventory its groups, extras, indexes, workspace members and source overrides before resolving with Evok. Pilot from a clean checkout with the previous lock and verification workflow available. Qualify the declared build backend in a separate change by comparing installed package contents, metadata, standard frontend interoperability, editable imports and reproducibility.

To roll back the profile, revert the reusable workflow caller and continue using the existing independent checks. Keep backend and workflow changes independently revertible.
