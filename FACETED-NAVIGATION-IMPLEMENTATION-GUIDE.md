TalentHub Careers — Faceted Navigation Implementation Guide

Core Rule

Allow users to filter jobs through URL parameters, but keep every filtered URL canonicalized to its corresponding clean category URL. Filter combinations must not become separate indexable landing pages under the current architecture.

1. How Filtering Works and Which URLs Are Crawlable

The job board provides four filters across five job categories:

- Location ("location")
- Job Type ("type")
- Experience Level ("level")
- Work Mode ("workmode")

The shared JavaScript file "/assets/js/filters.js" reads the selected values, filters matching job cards, updates the result count, and updates the browser URL using query parameters.

Example filtered URL:

"/categories/technology/?location=Remote"

Multiple filters can be combined:

"/categories/technology/?location=Remote&type=Contract"

The implementation supports:

- Filter persistence after refresh
- Reset functionality
- Browser Back and Forward navigation
- Query-parameter-based filter states

Each category includes eight selected filtered links for controlled crawl testing.

The five clean category URLs are the preferred indexable category pages. Filtered variations are accessible to users and may be crawled, but they should not be indexed as separate landing pages under the current strategy.

Filtered URLs are excluded from the XML sitemap.

The eight filtered links per category are deliberate test links used to expose representative query-string URLs to Screaming Frog during controlled crawl testing. They are temporary testing links, not permanent website navigation.

Scheduled cleanup: December 8–14, 2026.

After testing, remove these standalone test links from the five category pages, or retain filtering as user-facing navigation through the filter controls. Do not expand the test links into a large crawlable set of filter combinations.

2. Canonical Rule and Duplicate Content Prevention

Each category has one clean, self-referencing canonical URL. All filtered variations must retain that category's clean canonical target.

Example filtered URL:

"/categories/technology/?location=Remote"

Expected canonical:

"https://talenthub-careers-seo.netlify.app/categories/technology/"

The canonical tag is included directly in the static HTML "<head>" of each category page, not injected by JavaScript.

Canonical Targets

- Technology: "/categories/technology/"
- Design: "/categories/design/"
- Marketing: "/categories/marketing/"
- Customer Support: "/categories/customer-support/"
- Finance: "/categories/finance/"

Verification

Open a filtered category URL, for example:

"https://talenthub-careers-seo.netlify.app/categories/technology/?location=Remote"

View the page source and confirm that its canonical tag points to:

"https://talenthub-careers-seo.netlify.app/categories/technology/"

Important: Filter combinations must never receive their own canonical URLs. All filtered versions of a category point to that category's single clean URL.

This consolidates canonical signals toward the preferred category URL and reduces the risk of duplicate indexable URL variations.

Future Rule

Any new filter added to the category pages must follow the same canonical rule. It must not create its own canonical URL or a separate indexable URL under the current architecture.

All filtered combinations must remain canonicalized to the corresponding clean category URL unless a future architecture decision explicitly approves dedicated landing pages.

3. Screaming Frog Verification Results

The controlled crawl confirmed the original canonical implementation.

Original verification results:

- Total URLs containing canonical elements: 65
- Self-referencing canonical URLs: 25
- Canonicalised URLs: 40
- Incorrect filtered canonical targets: 0

All 40 filtered URLs were canonicalized to their respective clean category URLs. No incorrect filtered canonical targets were found.

Original crawl date: 20 November 2026.

These figures document the original implementation verification. A new post-migration crawl is required to reconfirm the canonical targets on the Netlify deployment.

4. Hosting Migration and Canonical Verification

The original implementation was developed and verified while the project was hosted on GitHub Pages.

During the final deployment phase, the website was migrated to Netlify.

Current live host: Netlify

"https://talenthub-careers-seo.netlify.app/"

The canonicalisation strategy has not changed. However, all absolute canonical URLs must now use the Netlify domain.

The XML sitemap and the sitemap reference in "robots.txt" must also use the Netlify domain.

After migration, verify:

1. Clean category pages have self-referencing Netlify canonical URLs.
2. Filtered category URLs canonicalize to their corresponding clean Netlify category URLs.
3. Filtered URLs remain excluded from the XML sitemap.
4. The live sitemap contains the intended Netlify URLs.
5. The live robots.txt references the Netlify sitemap.

A post-migration Screaming Frog crawl should be used to confirm these results.

5. Redirect Test Pages, Noindex and Netlify Configuration

Two test pages were created to demonstrate an intended redirect chain:

"/old-job/" → 301 → "/temporary-job/" → 301 → "/jobs/seo-executive/"

The intended redirect rules are documented in the repository's "_redirects" configuration.

The project was initially hosted on GitHub Pages, which does not natively process Netlify-style "_redirects" rules or "netlify.toml". Therefore, the intended redirect chain was not active during the GitHub Pages phase.

The project has since migrated to Netlify, which supports server-side redirects through "_redirects" or supported redirect configuration in "netlify.toml".

However, the presence of redirect rules or configuration files alone does not prove that the redirects are active.

Current Test-Page Protection

Both redirect test pages currently use "noindex, follow" directives and are excluded from the XML sitemap.

The noindex directives have been verified in their live HTML source.

These directives prevent the test pages from being intended as indexable search landing pages when search engines respect the directives. They do not create HTTP 301 redirects.

Redirect Verification Requirement

Before treating the intended redirect chain as implemented:

1. Configure the redirect rules on Netlify.
2. Deploy the updated configuration.
3. Test "/old-job/" and confirm an actual HTTP 301 response to "/temporary-job/".
4. Test "/temporary-job/" and confirm an actual HTTP 301 response to "/jobs/seo-executive/".
5. Confirm the final destination returns the expected successful response.
6. Confirm that the redirect chain does not create loops or unnecessary hops.

Until the actual HTTP 301 responses have been verified, retain the noindex directives on both test pages and document the redirect chain as planned rather than completed.

Once real redirects are verified, review whether the noindex directives are still needed on the redirecting URLs. Do not remove them merely because the hosting platform supports redirects.

6. Maintenance and Ownership

The SEO implementer and practice-site maintainer is responsible for:

- Maintaining the canonical rules across all five categories.
- Reviewing new filter parameters before implementation.
- Keeping filtered URLs out of the XML sitemap.
- Checking canonical targets after website or hosting changes.
- Completing the scheduled cleanup of temporary filtered test links.
- Verifying redirect responses before marking the redirect implementation complete.

7. Practice-Site Notice

TalentHub Careers is a fictional SEO practice website, not a real client production website.

The filter combinations, redirect test pages, and technical scenarios are included for learning, implementation, and controlled SEO verification.

Do not report practice-site findings as confirmed defects on a real client's production website.

8. Final Architecture Summary

The implementation retains user-facing filtering while directing search engines toward five clean category URLs through canonical tags.

The original Screaming Frog crawl verified 40 filtered canonical targets with zero incorrect targets.

The website is now hosted on Netlify. Post-migration canonical and redirect verification must be completed before the final implementation status is reported as fully verified.
