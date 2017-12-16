**Attention this article is deprecated.**

***


# Interface
**Please note:** the following descriptions refer to version 1.1.2.5.

## Structure
**ClearURLs** is divided into three areas. The **[head](#head)** _(1)_, **[body](#body)** _(2)_ and **[footer](#footer)** _(3)_.

![Image of structure](https://github.com/KevinRoebert/ClearUrls/raw/c03304b6bafc065db8e1b38ac2a96e2760fdaaed/promotion/wiki_screens/interface_structure_v_1.1.2.5.png)[1]

### Head
The head is marked as "**1.**" in the image [_1_] above. The head consists of the logo (_orange trash_) and the addon name (_ClearURLs_). The addon name is a link that leads to the log page.

### Body
The body is marked as "**2.**" in the image [_1_] above. The body is divided into two areas (**[Configs](#configs)** and **[Statistics](#statistics)**). Both areas have headings. 

#### Configs
The first area is **configs**. In the **configs** area are three switch buttons (_Filters, Logging, Toolbar counter_).
If a switch is green, then this function is **active**. Else (the switch is orange) the function is **disabled**.

The **filters** switch activates the cleaning functionality of ClearURLs. If you disable this option, the whole addon is disabled.

The **logging** switch activate the logging functionality of ClearURLs. We advise **against activating** this feature, if you do not need it, because it reduces your privacy if anybody reach/steal your log. To see your log, you must click on the addon name in section "**1.**" (see [Head](#head)).

The **toolbar counter** switch activates the badge functionality ([See WebExtensions API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browserAction/setBadgeText)) of the addon. In the current version (**1.1.2.5**) the addon counts the blocked elements **per tab**, not per page or url. If you surf to another url in the same tab, the badge will **not** reset. _You must open a new tab, if you want to count per url_.

#### Statistics
The second area is **statistics**. In the **statistics** area are four small headings (**Total elements**, **Total blocked elements**, **Percentage of total traffic** and **Rule-&Hash-Status**).

Under the heading "**Total elements**" stands the total value of **all fields** in **all visited urls** since the last "**Counter-reset**".

Under the heading "**Total blocked elements**" stands the total value of fields in urls blocked by **ClearURLs** since the last "**Counter-reset**".

Under the heading "**Percentage of total traffic**" stands the percentage of blocked fields in relation to the total fields since the last "**Counter-reset**". `((Total elements/Total blocked elements)*100)` (fixed to three decimal places). 
The **progress bar** (_first element in section "**2.**" > **Statistics**_) use the same value and is only a visualization of "**Percentage of total traffic**"

Under the heading "**Rule-&Hash-Status**" stands the status of the rules file. **ClearURLs** know four different states:
1. "**unchanged**": No changes, the rules are up to date
2. "**authorized, changed**": **ClearURLs** has downloaded new rules and activate them
3. "**unauthorized, changed**": **ClearURLs** has downloaded new rules, but something goes wrong, so **ClearURLs** is using the old rules and tries to download the new rules by the next browser start
4. "**error**": Something unexpected happened. **ClearURLs** does not work correctly until browser reboot

Finally, the "**Reset counter**" button. The "**Reset counter**" button reset all statistic elements, in detail:
1. **Total elements**
2. **Total blocked elements**
3. **Percentage of total traffic**
4. **progress bar**

The "**Reset counter**" button **do not** delete the rules. The rules are **quenchless**.

### Footer
The footer contains only the number of the currently installed version.