## Defining the problem
### General context
Many Romanian websites lack accessibility features:
- Some websites contain digital accessibility issues that act as barriers to users with disabilities, making them unable to, for example, navigate the website or purchase tickets.
- Some websites don't provide information about accessible physical access, audio tours or braille alternatives.

With little help from national authorities, we want to take matters into our own hands by bringing more awareness to this issue and implementing solutions that benefit users with disabilities.

### Legal context
1. Web Accessibility Directive - [Directive (EU) 2016/2102](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016L2102) which has been transposed as <a lang="ro" href="https://legislatie.just.ro/Public/DetaliiDocumentAfis/209421">Ordonanța de urgență nr. 112 (page is in Romanian)</a>.
2. European Accessibility Act - [Directive (EU) 2019/882](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0882) which has been transposed as <a lang="ro" href="https://legislatie.just.ro/Public/DetaliiDocument/257778">Legea nr. 232 (page is in Romanian)</a>.


Additionally, the national authority responsible for monitoring accessibility compliance in Romania, the [Authority for Digitalization in Romania](https://www.adr.gov.ro/accesibilitate-site-uri-web) has done little to improve general accessibility awareness and training in the country.

### Improper solutions
Many Romanian websites, including museum websites, use accessibility overlays.

Overlays are technologies known to claim to fix all accessibility issues encountered, but evidence shows they fall short and can even introduce new issues. The [Overlay Fact Sheet](https://overlayfactsheet.com/en/) explains why overlays cannot fix all accessibility issues and cannot guarantee accessibility compliance.

### Area of application
This proposal will target museums for now, but the problems and solutions in this proposal also extend to digital content from various other domains such as government services, banking, e-commerce or travelling.

---

## Solutions

Most museum websites use a CMS (Content Management System), such as WordPress or Joomla. 
WordPress is widely used and is a stable, robust technology, with accessibility features readily available for editors. Even if the built-in accessible features are few, there are many plugins that can be used instead.

### Generic solutions
- Offer content accessibility training for website editors. 
  - Training courses and checklists must be created for website editors. Brief example: [Editorial checklist from Vox Accessibility Guidelines](https://accessibility.voxmedia.com/#editorial).
  - The training content should be in Romanian and explained in a simple language, with many practical examples. 
  - The training content should cover both automated tools/plugins and basic manual testing (e.g. keyboard interaction and visible focus states).
- For WordPress websites, encourage editors to understand and use accessibility plugins in order to remediate issues. The following plugins also have a Romanian translation.
  - Sa11y: [Sa11y Official Website](https://sa11y.netlify.app/), [Sa11y - WordPress Plugin](https://wordpress.org/plugins/sa11y/)
  - Equalize Digital Accessibility Checker: [Equalize Digital Accessibility Checker - WordPress Plugin](https://wordpress.org/plugins/accessibility-checker/)
- Add or update current website content to illustrate what accessibility features the museum offers on-site (wheelchair access, audio tours, braille, sign language etc.).
- Use accessible 3rd parties such as WooCommerce (e.g. for purchases).

### Solutions for particular scenarios
#### Scenario #1: The museum already has a website
Realistically speaking, if a museum already requested a website implementation from an agency in the past, then they're going to want to keep that website, to make it worth the financial investment. The solutions in this scenario will be focused on identifying and fixing existing accessibility issues.

##### Scenario #1 solutions
- Offer accessibility audits in order to identify the issues. For maximum accuracy, these audits must consider both automated testing (using tools such as [axe DevTools](https://chromewebstore.google.com/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd)) and manual testing using [assistive technology](https://www.w3.org/WAI/people-use-web/tools-techniques/#:~:text=the%20Web%20include%3A-,Assistive%20Technologies,-%E2%80%93%20software%20and%20hardware) and [adaptive strategies](https://www.w3.org/WAI/people-use-web/tools-techniques/#:~:text=keyboard%20or%20mouse.-,Adaptive%20Strategies,-%E2%80%93%20techniques%20that%20people).
- The [generic solution ideas](#generic-solutions) listed earlier apply as well.


#### Scenario #2: The museum would like to create a new website
##### Scenario #2 solutions
- Provide a list of accessible templates/themes to choose from, that offer accessibility from the get-go. Most themes tagged as "accessibility-ready" are OK.
  - **Important**: Inform developers and editors that not all [themes tagged as accessibility-ready](https://wordpress.org/themes/tags/accessibility-ready/) are actually accessible! Some apply outdated accessibility standards (such as WCAG 2.0 when the latest one is 2.2). Accessibility tools and plugins still need to be used to check if there are any issues. 
  - Custom WordPress site builders can also be used. Most accessible features are provided by Kandence. A more detailed report, analyzing various WordPress builders and their level of accessibility can be found here: [WordPress Page Builder Accessibility Comparison 2025](https://equalizedigital.com/wordpress-page-builder-accessibility/).
- The [generic solution ideas](#generic-solutions) listed earlier apply as well.
