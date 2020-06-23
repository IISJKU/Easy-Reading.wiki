# Process for adding new engines to the Easy Reader Framework
 Draft
## Introduction
This document describes the process of adding a third party engin to the Easy Reader Framework

Also see the partner mou and the developer guide 

The easy reading framework was developed by the easy reading consortium. Partners of the Easy Reading consortium  are:
* Johannes Kepler Universität Linz (JKU) Austria, Organization/Company  Number___________
* Kompetenznetzwerk (KI-I), Austria Organization/Company  Number ___________
* Technische Universität Dortmund (TUDO), Germany  Organization/Company  Number ___________
* In der Gemeinde Leben gGmbH (IGL), Germany Organization/Company  Number ___________
* FUNKA Nu AB (FUNKA), Sweden Organization/Company  Number ___________
* Texthelp Ltd (TEXTHELP), United Kingdom Organization/Company  Number ___________
* VÄSTRA GÖTALANDS LÄNS LANDSTING (DART), Sweden Organization/Company  Number ___________
* GEIE ERCIM (ERCIM), France Organization/Company  Number ___________
* ATHENA I.C.T. Ltd (ATH), Israel Organization/Company  Number ___________

Any one of the above organizations can be a service partner

JKU, TEXTHELP KI-I ATHENA I.C.T. and FUNKA are also Development Partners

Any party the is not one of The Parties may be known as an External Party


## ## Stage 1. Intent
An external party who is not a member of the  easy reading consortium requests to add an engine to the  easy reading framework to an initial consortium contact. This could be by emails a contact address, or by talking to a consortium partner. 

The  consortium contact informes the consortium of the contact. They agree on a consortium member to be a service partner. Typically the  development partners will take turns in being the service partner. It is also possible that the tasks are divided between more than one service partner.

The  external party ( owner of a third party engine) needs to agree to the assigned service partner who guides them though the process.  Rates by the hour may be charged for a for profit venture, and any expenses for the security review.

## Stage 2 Integration and materials (development environment)
JKU will provide the necessary permissions for three month for the external party to use a branch on the development server.

The  external party will perform the integration in the  branch on the development server as per the developer guide 

The  external party will provide rates for integrating their engin into the framework  tiers, (see appendix A) a brochure on their engine, and any additional terms and conditions
The  external party will complete the PING review and agree to inform the consortium of any changes
The external partner will test the engine 

## Stage 3 Tests for Quality Privacy accessibility and  Security

The service partner will test the engine for quality, that the pages work and are not less understandable, and wcag 2.1 conformance on 8 tasks and report any bugs. Tasks must include
* A map
* Shopping 
* A search
* A multi step form

The paths must include errors, recovery from errors, using the content with a keyboard with focus visible, having the correct reading order of each element, states roles properties should be announced correctly to an AT. Magnification, and zoom should work. Functions, access keys and gestures for AT should not be overridden. Errors that exist without the new engine should be noted and retested on an accessible page,

Tests should be done on chrome, firefox and talkback. 
	Results, versions and environment and tests should be documented.

The service partner will perform an automated or manual code review for security and privacy checks of the code. This should include:
* Authentication
* Authorization
* Setting for personalization and preferences
* Session management
* Data validation
* Error handling
* Logging
* Encryption
	
If the third party has performed these checks they may provide documentation for the results. Spot checks are still advised for a random two items and check validity of the documentation.

Results and tests should be documented. It should include:
Privacy concerns: Where any information that can be associated with a specific, identifiable user, is used, stored,  exposed to third parties, or used for any purpose. Where it is used to improve the user experience. 
* The checklist should be filled out  from https://www.easyreading.eu/wp-content/uploads/2019/12/Checklist-Data-Treatment-329-KB.pdf any “no” answers should be explained
* The checklist should be filled out  from https://www.easyreading.eu/wp-content/uploads/2019/12/Checklist-Data-Compliance-329-KB.pdf any “no” answers should be explained


Vulnerabilities: Where a third party can access user information unlawfully, or attach to or access a user system or user information.
* The baseline of acceptable risk is that of the framework and is of google and facebook hashed Id’s for the sole purpose of improving the user experience. Any privacy risk beyond the baseline should be brought to the consortium with:
* The informed consent mechanism for the user, so that we are sure they understand the risks
* The informed consent mechanism must go through the process described in WP 8
* All results and tests documentation should be sent to the consortium by the service partner. If there is any risks beyond the baseline, consent is required by 8 consortium partners to proceed. If any inconsistencies are found with the the security and privacy review submitted, the consortium may black list the external party
* If the security and testing is found to be acceptable then the service partner will:
* Integrate in the rate into the documentation for engines
* Integrate the appropriate marketing materials into the documentation for engines
* Perform the pull request 
* Move to the development server (if different)
* Retest on two sanity test pages including one form

# Appendix A

Pricing Tiers for engines 


Engine
(Included organization and contact person)

* Tier 1 

definition:

* Tier 2 

definition:





















 


