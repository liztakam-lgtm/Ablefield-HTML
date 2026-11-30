# Ablefield website accessibility lab: clean reference

Clean source from Ablefield_Test_Website_2026-10-07.zip, build 2026.11.05.1 (November 5, 2026).

## Select in Ablefield

Repository: spAdmin-quantixa/Ablefield-HTML
Branch: lab/website-clean
Directory: website-lab/ (include subfolders)

The clean reference contains the same 56 source files and 39 scenario pages as the baseline, with all deliberate defects corrected. Configuration state is clean and all 39 defect flags are false. The three passing controls remain corrected. Clean means zero deliberate seeded defects; it is not an assertion of complete WCAG conformance or current Ablefield scanner performance.

For the failing reference, select branch lab/website-baseline and the same website-lab/ directory. Keep the references separate and make remediation changes on another branch.

## Run and deploy

Serve website-lab/ as the web root and open assessment.html for the scenario index. For a manual Amplify deployment, ZIP the contents of website-lab/ so index.html is at the archive root. For repository deployment, configure website-lab/ as the published directory. Adding this branch does not deploy to Amplify.

## Validation

All 56 clean files match the original source package. The supplied package checks validate state flags, scenario mappings, local links, unique IDs, sitemap coverage, deployment ZIP parity and checksums. All three clean JavaScript files passed Node syntax checks. Live Ablefield scanning and browser validation were not rerun for this import. Exercise each scenario's required interactions when comparing scanner results.
