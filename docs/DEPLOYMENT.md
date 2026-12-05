# RPN 112C — publication checklist (maintainer)

Reviewed 2026-12-05 against official Apple and GitHub documentation. The website is static, with no external assets, scripts, cookies, or forms. All site copy is English. Icon and two screenshots come from the supplied project. No direct email is included.

## GitHub Pages

1. Copy the entire `docs` folder into the root of `RPN112C` (not `RPN112C-iOS`). The uploaded ZIP's git origin is `JonasHedberg/RPN112C-iOS`; the requested repository name is `RPN112C`. The assumed owner is JonasHedberg. Confirm it before publishing; change hard-coded repository links in HTML if different.
2. Make the repository public or otherwise ensure the Pages site is public, with Issues enabled and accessible to users. Monitor issues and respond. Check that the actual contact route is sufficient under applicable law and Apple's review. A public issue tracker is not a guaranteed substitute for legally required contact information or confidential handling of privacy requests. Establish a workable private follow-up channel without publishing a direct email if possible. Verify actual controller identity and add legally required identification/contact details to the privacy policy. Confirm that the proposed retention criteria and GDPR legal bases reflect actual practices; these were not supplied in the project.
3. Repository Settings → Pages → Build and deployment → Deploy from a branch → main → /docs → Save. Enable Enforce HTTPS when available. Open the published site in a signed-out browser and verify all URLs and the issue submission flow. The repository and Pages URLs could not be verified live during creation.

## App Store Connect

| Field | Value after publication |
|---|---|
| Support URL (English) | https://jonashedberg.github.io/RPN112C/support.html |
| Privacy Policy URL | https://jonashedberg.github.io/RPN112C/privacy.html |
| User Privacy Choices URL (optional) | https://jonashedberg.github.io/RPN112C/privacy.html#choices |
| Marketing URL (optional) | https://jonashedberg.github.io/RPN112C/ |
| App Privacy | Data Not Collected, provided the actual shipping binary and any SDKs match the reviewed source |
| License | Apple standard EULA unless you supply a custom one |

## Required changes/checks outside this folder

- App Review Guideline 5.1.1(i): add an easily accessible clickable privacy policy link in the Watch app, not only in metadata. Guideline 1.5: also add support/contact access in the app. No such external links were found in current PanelViews.swift. For example, in the HelpPanel VStack (or Settings) add SwiftUI links and a local privacy summary; verify on a physical Watch that the links can be opened:

```swift
Link("Privacy Policy", destination: URL(string: "https://jonashedberg.github.io/RPN112C/privacy.html")!)
Link("Support", destination: URL(string: "https://jonashedberg.github.io/RPN112C/support.html")!)
```

- The Watch target includes PrivacyInfo.xcprivacy (tracking false, collected types empty, UserDefaults CA92.1). Check the final Xcode archive includes it and validate all target/SDK privacy manifests; the website does not replace them.
- Provide real review contact name, email and phone privately in App Store Connect. The project OWNER-INPUT.json leaves these and copyright/publisher information unfilled. Fill other mandatory store fields, age rating, pricing, availability, copyright, compliance and review metadata separately. No account is needed for review.
- EU DSA: confirm trader status. If a trader, Apple must display verified contact address, telephone and email on the App Store product page; a GitHub URL alone does not waive this. Local law may also require contact details on the support site. No public email is embedded in this site, as requested, but this constraint may need revision depending on legal requirements.
- Fix discrepancy in original in-app FinancialHelp: loan example says −562.88, while README and FinancialCalculatorTests.swift expect −562.89. This website follows the explicit test expectation; no Swift file was modified.
- Test real devices, links, app archive, and submission. No claim of Apple approval or complete legal compliance is made.

## Official references

- https://developer.apple.com/app-store/review/guidelines/ (1.5, 2.1, 5.1.1)
- https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information
- https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy/
- https://developer.apple.com/app-store/app-privacy-details/
- https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api
- https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/
- https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
