### Usage

TMGMT Zanata is a plugin for the Translation Management Tool (TMGMT), so most of the directions for creating and interacting with translation jobs can be taken directly from TMGMT's documentation. Let’s see translation of an article using TMGMT Zanata.

* In your website, navigate to article's page (you want to translate) and click on `Translate`. If `Translate` is not appearing please see configurations and complete the steps.

![Page](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/6_page.png)

* Clicking on `Translate` would take you to this page. Here, you can select language and request translation. Translation job would be created as soon as you request translation.

![Select Language](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/7_select_lang.png)

* Upon request, translation job would be added to cart. Here we can select translator for the added job and submit it. Job items and target language should be verified. As soon as we submit or checkout, page’s content would be pushed to server for translation.
	
![Submit Job](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/8_submit.png)

**Multiple Translation Jobs can be checked out for a set of languages at once, Please see [this](https://github.com/zanata/tmgmt_express_checkout/wiki/With-TMGMT-Zanata)**.

* After submission we receive confirmation which looks something like:
	
![Submit Confirmation](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/9_confirmation.png)

* In Zanata, we can navigate to the document uploaded.
  * As mentioned in Zanata Translator Plugin Settings, select Project and Version.
  * Select the language for which job is created.
  * Here, we can see list of documents uploaded for the given language.
  * Select the document which belongs to submitted job.
    * Please refer submission confirmation notes to identify document name, as it may differ than the article’s heading.
  * This would take you to Zanata translation page. Here, you can translate the article.
Upon translation of content, mark complete to make them available for pull.

![Zanata](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/10_zanata.png)

* If `Auto accept finished translations` and `Translation Periodic Check` are checked in translators settings, new translations delta are fetched every time cron runs and article will be published automatically once it reach 100% translated. We can fetch new translations and/or re-submit it to translator for active translation jobs.

![Manage Job](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/11_manage.png)

* Once translations are fetched from Zanata, it would be available for review. This step can be skipped by checking `Auto accept finished translations`. Accepted translations look like the screen below. Acceptance of translation makes a translation job finished.

![Fetch Translation](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/12_fetch.png)

* As soon as a translation job finishes, TMGMT publishes it and a navigation is added to the page which takes user to translated version of the article of intended language.

![Publish Translation](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/13_publish.png)
	
* Summary of translation jobs looks similar to below screen.

![Job Summary](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/14_summary.png)