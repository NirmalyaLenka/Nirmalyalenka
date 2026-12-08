# Profile feature report

Last reviewed: 2026-12-09  
Reference: [Inkesk-Dozing/Inkesk-Dozing](https://github.com/Inkesk-Dozing/Inkesk-Dozing)  
Target: [NirmalyaLenka/Nirmalyalenka](https://github.com/NirmalyaLenka/Nirmalyalenka)

This profile adapts useful presentation and automation patterns from the reference while keeping the identity, projects, wording, and visuals original to Nirmalya Lenka. It does not reuse the reference author's company branding, personal claims, quotations, or donation account.

## Feature inventory

| Feature | Status | Notes |
|---|---|---|
| Animated hero/banner | Kept | Uses `assets/profile-hero.svg`. |
| Personal introduction and tagline | Kept | Framed around engineering study, embedded systems, IoT, and robotics. |
| Portrait | Kept | Uses the existing `assets/nirmalya-portrait.jpg`. |
| Contact and social badges | Kept / extended | GitHub, email, profile views, and live public-repository count. |
| Engineering-lab diagram | Added | `assets/engineering-lab.svg` connects six engineering interests with animated SVG signal paths. |
| Skills and technology badges | Kept / extended | Groups languages, embedded hardware, and tools; Rust and FPGA are explicitly labelled as learning areas. |
| Featured project gallery | Kept / extended | Seven real repositories, with concepts/prototypes identified honestly. |
| GitHub statistics | Added | External stats and compact language cards. |
| Contribution streak | Added | External streak card; service availability and cache policy are outside this repository. |
| Trophies | Added | External trophy card. |
| Activity graph | Added | External activity-graph card. |
| Contribution snake | Combined workflow | Light and dark SVGs are generated to `output/assets/generated/`. |
| 3D isometric contribution calendar | Combined workflow | The daily workflow copies supported themes to `output/assets/generated/profile-3d-contrib/`. |
| Profile-view counter | Kept | Provided by an external service. |
| Public repository count | Added | Shields.io queries GitHub's public user API; no generated static count is stored. |
| Animated footer | Kept | Uses `assets/profile-footer.svg`. |
| Reference-only branding, donation account, and personal mythology | Excluded | They belong to the reference creator and do not represent this profile. |

## Automation

The workflow `.github/workflows/generate-metrics.yml` runs on pushes to `main`, daily at 00:23 UTC, and via manual dispatch. It generates the contribution snake and 3D calendar, then publishes the contents of `dist/` to the `output` branch.

Third-party actions are pinned to the verified commit SHAs for the referenced tags. The workflow requests only `contents: write` and uses GitHub's built-in `GITHUB_TOKEN`; no personal access token is required for public contribution data.

## First-run status and troubleshooting

The workflow configuration and README paths have been aligned, but the generated files are not considered verified until a run succeeds. After the new workflow appears under **Actions**, run **Generate profile metrics → Run workflow** once. If publishing fails with a permission error, check **Settings → Actions → General → Workflow permissions** and permit the workflow to write repository contents.

The README's snake and 3D-calendar images will remain unavailable until that first successful run publishes the `output` branch assets. External statistic cards are hosted by independent services; they can be cached, rate-limited, or temporarily unavailable.

## Project-claim policy

Project descriptions are intended to reflect their repository documentation. A prototype or concept is not described as a certified system or a measured result without supporting evidence. Check each project's README and tests for its current implementation and validation status.
