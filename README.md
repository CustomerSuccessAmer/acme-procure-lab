# Acme Procure

A fictional purchase request and approval web app, used in a hands-on agentic testing lab. All data is synthetic. Static HTML and JavaScript, no server; state is kept in the browser.

## Sites

| Site | What it is |
| --- | --- |
| [Lab guide](https://customersuccessamer.github.io/acme-procure-lab/guide/) | The participants' step-by-step guide, from `main` |
| [Acme Procure](https://customersuccessamer.github.io/acme-procure-lab/acme-procure/) | The app participants test: always `release/2.3` |
| [Acme Procure, facilitator copy](https://customersuccessamer.github.io/acme-procure-lab/acme-procure-demo/) | The release picked when the workflow runs, for the finale; `none` leaves it unpublished |

## Branches

| Branch | What it is |
| --- | --- |
| `main` | This README, the landing page, the lab guide, the Pages workflow, the source kit and the final assets |
| `release/2.3` | The app, release 2.3 |
| `release/2.4` | Release 2.4: only the submit button changes (**Send for approval**, id `sendForApproval`, in the form header) and the release label. For the facilitator's finale |

## Source kit

The four documents participants work from, in [`source-kit/`](source-kit/). All fictional.

| File | What it is |
| --- | --- |
| [Acme-Procure-Source-Kit.zip](https://github.com/CustomerSuccessAmer/acme-procure-lab/raw/main/source-kit/Acme-Procure-Source-Kit.zip) | All four files in one download |
| [Acme_Procure_BRD_v1.2.pdf](source-kit/Acme_Procure_BRD_v1.2.pdf) | Business requirements document |
| [FIN-POL-007_Purchase_Approval_Policy.pdf](source-kit/FIN-POL-007_Purchase_Approval_Policy.pdf) | The signed purchase approval policy |
| [PROC_user_stories_export.csv](source-kit/PROC_user_stories_export.csv) | User stories PROC-101 to PROC-108 |
| [Vendor_master_list.csv](source-kit/Vendor_master_list.csv) | Vendors V-1001 to V-1025, three of them blocked |

## Final assets

The finished lab, for anyone who gets stuck or wants to try it or change it on their own, in [`final-assets/`](final-assets/).

| File | What it is |
| --- | --- |
| [Test Manager project (.tmh)](https://github.com/CustomerSuccessAmer/acme-procure-lab/raw/main/final-assets/MIGUELTESTUIPATH_miguel-test-uipath-Acme-Procure_2026_12_08_04_42_12_4264.tmh) | Test Manager project export: requirements, test cases and test sets. Import it into Test Manager |
| [Studio project (.zip)](https://github.com/CustomerSuccessAmer/acme-procure-lab/raw/main/final-assets/miguel-test-uipath-Procure-Tests-net8-2410.zip) | The Studio test automation project: Portable, net8.0, minimum Robot 24.10. Unzip and open it in Studio |

## Switching the facilitator's copy

Actions → **Deploy Pages** → **Run workflow** → `demo_release` = 2.3 or 2.4. From a terminal:

```
gh workflow run deploy-pages.yml -R CustomerSuccessAmer/acme-procure-lab -f demo_release=2.4
```

The app is generated from the lab's source kit; edit it there, not here.
