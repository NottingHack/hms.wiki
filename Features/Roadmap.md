HMS is currently in a pre 1.0 state.  Releases will be stable enough to use in a production environment, but will probably not be feature complete.

Our roadmap to version 1.0 is below.  Discussion takes place through the issues, and these will be linked to below as appropriate.

## To Version 1.0

### Version 0.2 - The Lifesaver
**Completed 04/12/2012**

Membership signup process complete

### Version 0.3 - Multiple Developers
**Completed 20/04/2013**

#### Main changes
Code refactor

#### Issues to fix:
* #24

### Version 0.4 - Bouncer

RFID card handling

* RFID card friendly name
* Show cards on member view page
* Add ability to reactivate registration PIN - up to 2 cards at any time
* Ability to deactivate card
* Change DB so members can only have one PIN

### Version 0.5 - The Money

* Upload CSV
* Tag and categorise transactions
* Keep permanent record of transactions across multiple accounts
* Allow manual entry of transactions (petty cash)
* Handle disabling of members due to non payment
* 'Cash' account
* Report generator that maps tags to account categories
* Monthly reports for members meetings
* Accounts reports

### Version 0.6 - It's all about the Members

* Full UI frontend overview
* Better backend seperation of presentation
* Sass for CSS?

### Version 0.7 - Pledge

## Version 2.0 - Hackspace Agnostic

Decide what functionality is *Core* and what will be *Modules*.  Move modules out of main code base into plugins and build hooks and a framework for plugins to inject functionality into core pages/

<div class="interstate-embed" data-type="roadmap" data-id="53cd0b8b831b90ef220012ef" data-theme="lima" data-expanded="true"></div>
<script src="//api.interstateapp.com/v2/api.js" type="text/javascript"></script>