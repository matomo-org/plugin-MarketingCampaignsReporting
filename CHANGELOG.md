## Changelog

#### 6.1.5 - 2026-12-28
- Updated translations

#### 6.1.4 - 2026-12-21
- Updated translations

#### 6.1.3 - 2026-12-14
- Updated translations

#### 6.1.2 - 2026-12-07
- Reduced memory use when archiving campaign reports for days with a very large number of distinct campaigns, fixed unique visitors being over-counted in daily campaign reports, and campaign values that differ only in accents, or in case when case is kept, are now reported as separate rows

#### 6.1.1 - 2026-11-24
- Fixed the campaign recorded against a visit that a visitor's consent completes on the page they arrived on

#### 6.1.0 - 2026-11-24
- Campaign dimensions are kept for visitors who give their consent, on sites that measure consent-aware analytics

#### 6.0.3 - 2026-11-23
- Fixed an error when tracking a page URL with malformed campaign parameters

#### 6.0.2 - 2026-11-16
- Fixed PHP deprecation notices on PHP 8.4 and newer

#### 6.0.1 - 2026-10-05
- Fixed AI Assistant visits being split into multiple visits when campaign value masking is enabled

#### 6.0.0 - 2026-08-09
- Compatibility with Matomo 6

#### 5.2.2 - 2026-06-11
- Added code to fix other campaign parameters being missed due to _rcn / _rck check.
- Adds migration to repopulate the data from released date of v5.2.1

#### 5.2.1 - 2026-05-26
- Added code to fallback to _rcn / _rck when no campaign_* values are found on the visit or current URL

#### 5.2.0 - 2026-05-11
- added support for campaign masking via CNIL policy

#### 5.1.7 - 2026-04-27
- Updated API documentation

#### 5.1.6 - 2026-03-02
- Updated API documentation

#### 5.1.5 - 2025-11-11
- Fixed fatal error due to new code to track AI referrer visit

#### 5.1.4 - 2025-11-10
- Fixed incorrectly forcing a new visit for visits referred by AI referrers

#### 5.1.3 - 2025-10-13
- Fix for handling AI referrers correctly, providing utm_source parameter

#### 5.1.2 - 2025-07-21
- README.md updated

#### 5.1.1 - 2025-01-15
- Changed to logic to lower the campaign values in database query instead of serverside 

#### 5.1.0
- Added an option to retain the case of campaign parameter values via SystemSetting

#### 5.0.4
- Added plugin category for Marketplace

#### 5.0.3 
- Fixed flat report not working for campaign_name and campaign_source-medium report

#### 5.0.2
- Archiving: Ensure parameter is provided in correct type

#### 5.0.1 
- Compatability with Matomo 5

#### 5.0.0-b1
- Compatability with Matomo 5

#### 4.1.3
- Translation changes

#### 4.1.2
- Allowed creating new visit when campaign changes to be different per site if necessary

#### 4.1.1
- Fixed deprecation warnings for PHP 8.1

#### 4.1.0
- Additional dimensions for campaign group and placement

#### 4.0.0
- Compatibility with Matomo 4 and translation updates

#### 3.1.1
- Rebrand and translation updates

#### 3.1.0
- Show campaign information in visitor log and profile

#### 3.0.1
- Enables segmented visitorlog for campaign reports

#### 3.0.0
- Plugin forked by Piwik team + Renamed + Compatibility with Piwik 3

#### 1.4.0 
- Added possibility to configure custom campaign parameters names

#### 1.3.1 
- Better support for campaign parameters behind hash tag (#)

#### 1.3.0 
- Compatibility with Piwik 2.16.0

#### 1.2.0
- Plugin comaptibility with Piwik 2.15.0

#### 1.1.1
- Campaign reports now display your campaign report data even for campaign data before you activated AdvancedCampaignReporting

#### 1.1.0

#### 1.0.8 
- Exclude Google Analytics campaign parameters from the Page URLs

#### 1.0.6 
- Documentation

#### 1.0.5 
- Detect new URL parameters: piwik_campaign, pk_cpn and for Keywords: pk_kwd, piwik_keyword

#### 1.0.4
- View Goals by Campaign Dimension in the Goals & Ecommerce reports

#### 1.0.3
- Released for free on the [Piwik Marketplace](http://plugins.piwik.org/)
