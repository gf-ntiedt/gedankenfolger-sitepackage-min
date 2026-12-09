# Changelog

All notable changes to this project will be documented in this file.

## [13.6.7] - 2026-12-09

### Fixed

- **tsconfig:** Name the two largest space-after steps mb-6 and mb-7 instead of mt-6 and mt-7 (c3eacd0)


## [13.6.6] - 2026-12-09

### Fixed

- **text:** Render the header link button only when a link URL is set (a6ce860)


## [13.6.5] - 2026-12-02

### Fixed

- **text-media:** Fall back to the 16/8 grid when no grid value is stored (7857b35)

- **text-media:** Render text and media for every image orientation (93a545c)


## [13.6.4] - 2026-10-13

### Fixed

- **license:** Replace outdated GPL v2 text with the current version from gnu.org (ce657f9)


## [13.6.3] - 2026-10-12

### Documentation

- **license:** Add LICENSE-ICONS covering the bundled logo and graphic assets (66b65dc)

- **readme:** Add notice on logo and trademark use with link to LICENSE-ICONS (9825808)


## [13.6.2] - 2026-10-12

### Fixed

- **address-list:** Use integer default for the search checkbox field (8a5fa0d)

- **license:** Replace GPLv3 text with GPLv2 to match composer.json (72c9f3d)


### Miscellaneous

- **css:** Update compiled bootstrap.css (0eec914)


## [13.6.1] - 2026-10-06

### Miscellaneous

- **composer:** Declare php ^8.2 as minimum version (5fe46df)


## [13.6.0] - 2026-10-06

### Added

- **form:** Add contact form with translations and form framework registration (a58bd7e)


## [13.5.0] - 2026-10-05

### Added

- **stylelint:** Add stylelint with SCSS standard config (6414eec)

- **command:** Add extension:createstructure command to scaffold a new extension (folders, composer.json, ext_emconf.php, README, optional SiteSet) (43972d7)


### Changed

- Apply TYPO3 coding standards (blank lines, indentation, trailing commas) to 5 PHP files (cde853d)


### Fixed

- **text:** Close unclosed f:if around the header link in text frontend template (be067b0)

- **emconf:** Remove $_EXTKEY definition from ext_emconf.php (pre-set by TYPO3 and TER) (d4cf74a)

- **emconf:** Sync ext_emconf.php version with composer.json (13.4.6) (6563a51)


## [13.4.6] - 2026-06-26

### Changed

- **templates:** Migrate gfv:link.urlscheme to gfv:link.tel (0bec594)


## [13.4.5] - 2026-05-29

### Documentation

- **readme:** Add proper readme structure with changelog and acknowledgements sections (497bdcf)


## [13.4.3] - 2026-05-22

### Fixed

- **address:** Use correct 'allowed' property for File fields in ContentBlocks config (9ba325e)

- **locallang:** Add extension.title to control new-record wizard group label (1bf578e)

- Define $_EXTKEY, fix PHPDoc array shape spaces, remove redundant null-coalesce (47b0a1a)


## [13.4.2] - 2026-05-21

### Added

- **powermail:** Add new HTML templates for form elements (d0ea040)

- **templates:** Add new content element templates (00787a3)

- **typoscript:** Add content element settings (7d21adb)

- **variables:** Add grid column variable in SCSS (b984c7f)

- **nav:** Enhance navigation with dropdown support (a04a58c)

- **powermail:** Add powermail configuration (bfa0fcc)

- **navigation:** Add breadcrumb navigation component (a1869d9)

- **SitePackage:** Add margin utility classes mt-6 and mt-7 (3e5ec25)

- **layout:** Add Header section to default layout (9b230b2)

- **scss:** Add spacing variables for layout (6d64b19)

- **text-media:** Add header link functionality (e9896b8)

- **text-media:** Add header link editing functionality (1df1647)


### Changed

- **footer:** Add border and padding to footer (496484e)

- **templates:** Folder structure (8799bb3)

- Improve structure for navigation partials (1c39977)

- **header:** Eliminate link wrapping in headers (0871394)

- **rte:** Update rich text editor configuration (5716e4d)

- Update ContentBlocks asset configuration (38cf909)


### Fixed

- **templates:** Folder structure (f8ed5b8)

- **tt_content:** Update TCA configuration and add missing typoscript and html (836e8af)

- Remove debug (ccdf478)

- **template:** Update header link condition check (02df50a)

- Remove inline gfv namespace declarations from templates (07f37fa)


### Miscellaneous

- Update to version 13.4.1 (8288bef)


## [13.4.0] - 2026-01-26

### Added

- **contentblocks:** Add Appearance basic and text-media grid field (545fbaa)

- Add backend preview for text and text-media (02f4ab7)

- Add container config (1c8490e)

- **typoscript:** Add multiple menu configurations (abe5da7)

- **settings:** Add menu and address settings categories (495d097)

- **language:** Add new translation entries for content layout (322311e)

- **language:** Add new translation units for navigation (3f3def5)

- **layout:** Add sticky navigation and address handling (48a012a)

- **footer:** Add dynamic address rendering in footer and ensure copyright year is current (7162523)

- **nav:** Implement sticky navigation bar (8cf5c22)

- **pages:** Add custom TCA fields for pages (8aa80a9)

- **config:** Add user configuration for TYPO3 (922c6ce)

- **address-list:** Add new address list component (e8b88c1)

- **address:** Add new address record component (7347eed)

- **page:** Add logo display partial for main addresses (4369a52)


### Changed

- **tsconfig:** Update labels for spacing options (2d6986c)

- Update field name in backend preview (00ef8d9)

- **header:** Replace image with logo partial (0267fa1)


### Miscellaneous

- Update to version 13.3.0 (9a4a57b)

- Update to version 13.4.0 (c340e32)


## [13.3.0] - 2026-01-19

### Added

- Add rootpage and normal page backend layouts (7a7fa5f)

- Add rootpage and normal page frontend layouts (fluid) (ee436f3)

- Default values for cli (1f48c0d)

- Content-block text (dff0bc6)

- Content-block text + media (5daa4d0)


### Fixed

- Remove false file (fd85ea3)


### Miscellaneous

- Update to version 13.2.0 (a30335f)


## [13.2.0] - 2026-01-16

### Added

- Content blocks dashboard (adfd326)


## [13.1.1] - 2025-12-17

### Added

- Add bootstrap assets and rendering (a224636)

- Add settings definitions e.g. basePath (d3c47f4)

- Add basic fluid templates (dcf9e01)


### Change

- Split of page and content-block specific typoscript (a7683f9)

- Basic fluid code for first output (4dd7619)

- Basic adjustments for dependencies (eef903e)


### Fixed

- Wrong dependency fluid-styled-content-css (cbfcb50)


### Miscellaneous

- Update extension icon (ec46f57)

- Update to version 13.1.0 (fb2468b)

- Remove unnecessary code (4582d55)

- Update to version 13.1.1 (3c52416)

- Update rules (09d8d0f)

- Restructure header and add basic footer (8df2e49)



