This page, which formerly housed UX specifications, has been repurposed to instead contain a design checklist for the Canto site. Overall UX specifications can be gleaned from the extensive and highly legible test suites covering the app, including Jasmine tests as well as Cucumber features (written in Gherkin and Ruby). This page is now devoted primarily to CSS and basic jQuery concerns that would be impractical to test but are nevertheless critical components of the minimum viable product.

## Homepage
### General
* The header (ID `#top`) must fill the screen. All other content must be "below the fold"
* The top nav must be visible and in a fixed position
* The icons and blurbs in the `#features` section must be of uniform height and spacing

### Login View
* The login form and `#shade` element should appear when a user clicks the login link
* The login form and `#shade` element should be hidden when a user double-clicks the `#shade` element outside
  the login form
* The login form elements should be justified and properly centered
* The login form itself should be centered both vertically and horizontally within the `#shade` element
* The text and buttons in the header should be hidden when the login form is displayed

### Registration Form
* All elements of the registration form should be justified and of uniform width